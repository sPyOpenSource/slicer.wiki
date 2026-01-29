# Chapter 8: GCode Reader and Writer

In the previous chapters, we traveled down the slicing pipeline:
*   The [Slicing Orchestrator (Producer)](05_slicing_orchestrator__producer__.md) planned the print.
*   The [Printer Interface (Printer)](06_printer_interface__printer__.md) (specifically the `GCodeRepRap` implementation) translated the plan into high-level GCode commands like "Move to X=10, Y=20."
*   The [Layer Context (LayerRules)](07_layer_context__layerrules__.md) tracked the necessary Z height and sequencing.

Now, we reach the final step: physically sending that GCode to the printer's tiny computer and ensuring the command arrives and is executed correctly. This is where the low-level communication handler, the `GCodeReaderAndWriter`, takes over.

## The Problem: Reliable Talk

The **GCode** is the standardized text language that 3D printers understand (e.g., `G1` for a controlled move, `M104` for setting temperature).

When the slicer sends thousands of commands over a physical connection (like USB or serial cable), two big problems arise:

1.  **Reliability:** The physical connection is often noisy. A command might be corrupted or lost entirely. We need the printer to tell us if it missed something.
2.  **Concurrency:** The slicer generates commands quickly, but the printer hardware is much slower. We need a buffer to queue commands so the slicer doesn't have to wait, but we can’t send *too* many commands at once, or the printer might run out of memory.

**Central Use Case:** We need a class that buffers GCode commands for smooth, reliable transmission to the printer and efficiently parses all incoming status reports (like temperature readings) from the machine.

The `GCodeReaderAndWriter` class (`src/org/reprap/comms/GCodeReaderAndWriter.java`) is the sophisticated traffic cop for all GCode input and output.

---

## Core Concept 1: The Dual Role (I/O Management)

The `GCodeReaderAndWriter` has two primary, independent jobs:

| Job | Description | Example |
| :--- | :--- | :--- |
| **Writer (Output)** | Accepts raw GCode strings from the `GCodeRepRap` and handles sending them out, either through the serial port to the physical printer or to a file (when saving a print job). | Sending: `G1 X50 Y50` |
| **Reader (Input)** | Listens constantly for responses from the printer, which typically contain an "ok" signal (confirmation) or machine status reports (like temperature or current coordinates). | Receiving: `ok T:200 B:60` |

### File Writing Mode

When you slice a model and choose to **Save the GCode** to a file (instead of printing immediately), the `GCodeReaderAndWriter` switches its output stream (`fileOutStream`) from the serial port to a file handle.

```java
// Simplified file output logic within queue(String cmd)
public void queue(String cmd) throws Exception
{
    // ... cleanup command string ...
    
    if(fileOutStream != null) // Are we in 'Save to File' mode?
    {
        fileOutStream.println(cmd);
        Debug.c("G-code: " + cmd + " written to file");
    } else {
        // If not saving to file, send to the serial buffer
        bufferQueue(cmd);
    }
}
```

This dual capability ensures that the high-level slicing code never needs to worry about *where* the commands are going—it just calls `queue(cmd)`.

---

## Core Concept 2: Reliable Transmission (The Ring Buffer)

Sending commands reliably requires a handshaking protocol, ensuring the printer confirms every command it receives. This protocol uses three elements:

1.  **Line Numbers (N):** Every command sent is prefixed with an increasing line number (e.g., `N100`, `N101`).
2.  **Checksums (*):** A simple mathematical check of the command's characters, ensuring the command wasn't corrupted during transmission.
3.  **The Ring Buffer:** A small, rotating memory cache in the `GCodeReaderAndWriter` that temporarily stores recent commands in case the printer needs them to be resent.

### How the Ring Buffer Works

The Ring Buffer (`ringBuffer`) holds the last 10-20 commands sent.

If the printer receives line `N100` but realizes it never got `N98`, it replies to the slicer saying: `rs 98` (Resend 98).

The `GCodeReaderAndWriter` intercepts this request, looks up line 98 in its Ring Buffer (`ringGet(98)`), and sends it again before continuing the main stream of commands.

```java
// Logic for computing the checksum before transmission
private String checkSum(String cmd)
{
    int cs = 0;
    // XOR every character in the string
    for(int i = 0; i < cmd.length(); i++)
        cs = cs ^ cmd.charAt(i);
    cs &= 0xff; // Keep it within 8 bits
    return "*" + cs;
}

// How a line is packaged before sending
private boolean sendLine(String cmd)
{
    // lineNumber is managed by the class (e.g., 100)
    ringAdd(lineNumber, cmd); 
    cmd = "N" + lineNumber + " " + cmd + " ";
    cmd += checkSum(cmd);
    serialOutStream.print(cmd + "\n"); // Send it physically
    // ...
    return true;
}
```

The system then waits for the critical confirmation response (`waitForResponse()`). If the response is the special code `allSentOK` (`-1`), the command was good, and the line number increments. If the response is a positive number (like `98`), the system jumps back to that line number and resends the buffered command.

### Workflow: Command Sent and Confirmed

This sequence ensures every critical command is acknowledged by the machine before the slicer proceeds.

```mermaid
sequenceDiagram
    participant Slicer: GCodeRepRap (Chapter 6)
    participant GCWriter: GCodeReaderAndWriter (Buffer)
    participant Machine: Printer Firmware

    Slicer->>GCWriter: queue(G1 X10 Y20)
    GCWriter->>GCWriter: Add N=100 & Checksum
    GCWriter->>Machine: Send: N100 G1 X10 Y20 *45
    Machine->>Machine: Process command
    Machine->>GCWriter: Response: ok
    GCWriter->>GCWriter: Increment line number to 101
    GCWriter-->>Slicer: Command sent successfully
```

---

## Core Concept 3: Parsing Responses

The printer doesn't just send "ok." It also provides diagnostic information, usually in response to specific commands like `M105` (Request Temperature) or `M114` (Request Coordinates).

The `waitForResponse()` method reads the raw stream of characters from the serial port and parses it to extract status data.

| Information Type | GCode Prefix | Internal Variable |
| :--- | :--- | :--- |
| Extruder Temp | `T:` | `eTemp` |
| Bed Temp | `B:` | `bTemp` |
| Current X Pos | `X:` | `x` |
| File List | `Files: {` | `sdFiles` |

The `GCodeReaderAndWriter` uses helper methods to quickly scan the incoming response string for these prefixes and extract the numerical value that follows.

```java
// Simplified example of parsing logic
private double parseReturnedValue(String s, String cue)
{
    int i = s.indexOf(cue); // Find the cue (e.g., " T:")
    if(i < 0) return Double.NEGATIVE_INFINITY;
    
    i += cue.length();
    String ss = s.substring(i);
    
    // Find where the number ends (before the next space)
    int j = ss.indexOf(" ");
    if(j < 0)
        return Double.parseDouble(ss);
    else
        return Double.parseDouble(ss.substring(0, j));
}
```

### Retrieving Status Data

Once the `M105` command is queued, the system waits for the response, and the temperature is stored internally. The `GCodeExtruder` (Chapter 4) then queries the `GCodeReaderAndWriter` for that value:

```java
// Example usage in the GCodeExtruder class (Chapter 4)
public double getTemperature() throws Exception
{
    // 1. Send the request command
    gcode.queue("M105 ; get temperature"); 
    
    // 2. The GCodeReaderAndWriter waits, receives the "ok T:200" response,
    // and stores 200 in its internal 'eTemp' variable.
    
    // 3. Return the newly parsed value
    return gcode.getETemp(); 
}
```

The key idea is that the high-level `GCodeExtruder` just asks for the temperature, and the `GCodeReaderAndWriter` handles the low-level serial communication and string parsing to deliver that number.

---

## Deep Dive: Layer File Management

As discussed in the [Layer Context (LayerRules)](07_layer_context__layerrules__.md) chapter, when slicing is done top-down, the resulting GCode must be saved into temporary files and then played back in reverse order (bottom-up).

The `GCodeReaderAndWriter` manages the creation and switching of these temporary files using `startingLayer` and `finishedLayer` methods, which are called by the `GCodeRepRap` class.

1.  **`startingLayer`:** When the slicer begins work on a new layer, this method closes the previous output file and opens a brand new file stream (`fileOutStream`) mapped to a unique file name (e.g., `tmp/reprap52.gcode`).
2.  **`finishedLayer`:** Closes the current file stream, saving the GCode generated for that layer.

```java
// Simplified snippet from GCodeReaderAndWriter.java
public void startingLayer(LayerRules lc)
{
    // Get unique file name based on machine layer index
    lc.setLayerFileName(layerFileNames + "reprap" + lc.getMachineLayer() + "...");
    
    if(!lc.getReversing()) // If we are in the initial writing phase...
    try
    {
        // Open a new PrintStream for the temporary file
        FileOutputStream fileStream = new FileOutputStream(fl);
        fileOutStream = new PrintStream(fileStream); 
    } catch (FileNotFoundException e) {
        // ... error handling ...
    }
}
```

By dynamically redirecting `fileOutStream` for every layer, the `GCodeReaderAndWriter` ensures that the slicing logic can write continuous commands, while those commands are automatically organized into discrete, manageable files necessary for the later reversal process.

## Conclusion

The `GCodeReaderAndWriter` is the unsung hero that ensures the complex calculations of the slicer are translated into physical motion reliably. It manages the low-level complexity of serial communication, implements a robust re-send protocol using a small Ring Buffer and Checksums, and efficiently parses real-time status updates from the machine.

With this chapter, we have covered all the major components, from loading the initial geometry to sending the final, buffered command to the physical machine.

[Back to the Introduction](01_stl_object__stlobject__.md)
[Chapter 1: STL Object (STLObject)](01_stl_object__stlobject__.md)
[Chapter 2: Configuration Management](02_configuration_management_.md)
[Chapter 3: CSG and Boolean Geometry](03_csg_and_boolean_geometry_.md)
[Chapter 4: Extruder and Material Attributes](04_extruder_and_material_attributes_.md)
[Chapter 5: Slicing Orchestrator (Producer)](05_slicing_orchestrator__producer__.md)
[Chapter 6: Printer Interface (Printer)](06_printer_interface__printer__.md)
[Chapter 7: Layer Context (LayerRules)](07_layer_context__layerrules__.md)

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/sPyOpenSource/slicer/blob/14916e76ade8bacef4c59ebafd196b6ca522d668/src/org/reprap/comms/GCodeReaderAndWriter.java), [[2]](https://github.com/sPyOpenSource/slicer/blob/14916e76ade8bacef4c59ebafd196b6ca522d668/src/org/reprap/devices/GCodeExtruder.java), [[3]](https://github.com/sPyOpenSource/slicer/blob/14916e76ade8bacef4c59ebafd196b6ca522d668/src/org/reprap/machines/GCodeRepRap.java)</sup></sub>