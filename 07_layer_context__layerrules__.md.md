# Chapter 7: Layer Context (LayerRules)

In the last chapter, [Printer Interface (Printer)](06_printer_interface__printer__.md), we established the universal dashboard that sends commands to the physical printer. Before that, the [Slicing Orchestrator (Producer)](05_slicing_orchestrator__producer__.md) outlined the full plan.

Now, we need a dedicated manager to track where the print head is in the Z-direction and ensure the rules (like speeds, infill patterns, and line widths) are adjusted perfectly for that specific height.

## The Problem: Managing Vertical State and Rules

Imagine an architect building a skyscraper. They need a system to ensure:

1.  They know the absolute height of the current floor (Z position).
2.  They know if the current floor is a "support layer" (needs thick, loose infill) or a "surface layer" (needs thin, solid infill).
3.  They record where they started and ended the concrete pour on that floor, so they can correctly resume work later.

**Central Use Case:** We need a robust abstraction that holds all the dynamic context for a single layer, including its height, index, and the printing rules specific to that vertical position. The `LayerRules` class (`src/org/reprap/geometry/LayerRules.java`) is this centralized context manager.

---

## Core Concept 1: Tracking Vertical Position (Z Heights)

The most critical job of `LayerRules` is keeping track of the Z-axis position. Since the physical printer might start its life at an offset (perhaps we added extra "foundation" layers beneath the model), the slicer needs to track two Z heights simultaneously:

| Variable | Description | Example |
| :--- | :--- | :--- |
| `modelZ` | The height relative to the bottom of the actual 3D model. | 10.0 mm |
| `machineZ` | The absolute height relative to the printer's build plate (Z=0). | 10.4 mm (if 0.4 mm of foundations exist) |
| `modelLayer` | The layer index (count) relative to the model. | Layer 50 |
| `machineLayer` | The layer index (count) relative to the start of the entire build (including foundations). | Layer 52 |

The `LayerRules` object is initialized by the [Slicing Orchestrator (Producer)](05_slicing_orchestrator__producer__.md) and calculates the total number of layers needed based on the model's maximum height (`modelZMax`) and the thinnest layer height (`zStep`) defined by the configured extruders.

```java
// Simplified constructor setup for LayerRules.java
public LayerRules(Printer p, AllSTLsToBuild astls, boolean found)
{
    printer = p;
    // Model maximum height (e.g., 50 mm)
    modelZMax = astls.maxZ(); 
    // Smallest layer height defined (e.g., 0.2 mm)
    zStep = es[0].getExtrusionHeight(); 
    
    // In Top-Down slicing (which is standard):
    if(printer.getTopDown())
    {
        // Start at the maximum index and Z height
        modelLayer = (int)(modelZMax/zStep) + 1;
        modelZ = modelZMax;                      
        // machineZ includes foundation layers/offsets
        machineZ = modelZMax + foundationLayers*zStep; 
    } 
    // ... setup for internal storage arrays ...
}
```
In this example, the slicing process starts at the very top layer and works its way down, which is a common strategy to ensure all geometry calculations for lower layers benefit from knowledge of the geometry above them.

## Core Concept 2: The Stepping Mechanism

The heart of the layer progression is the `step()` method. The [Slicing Orchestrator (Producer)](05_slicing_orchestrator__producer__.md) calls this method once all paths for the current layer have been calculated and sent to the [Printer Interface (Printer)](06_printer_interface__printer__.md).

The `step()` method's only job is to recalculate all four key Z-axis variables (`modelLayer`, `modelZ`, `machineLayer`, `machineZ`) to be ready for the next iteration of the slicing loop.

```java
// Simplified LayerRules.step() for top-down slicing
public void step()
{		
    // 1. Decrement layer count
    modelLayer--; 
    
    // 2. Calculate new model height based on new index
    // Note: addToStep handles tiny rounding errors accumulated over many layers
    modelZ = modelLayer * zStep + addToStep; 
    addToStep = 0;
    
    // 3. Update machine height and layer index
    stepMachine();
    
    // After step(), the Producer knows it's time to slice the next layer down.
}

// Simplified LayerRules.stepMachine()
public void stepMachine()
{
    if(topDown)
    {
        machineLayer--;
        // Calculate the physical machine Z height
        machineZ = zStep * machineLayer;
    } 
    // ...
}
```

This method ensures a predictable, reliable progression through the print job.

---

## Deep Dive: Dynamic Layer-Specific Rules

Not all layers are created equal. The slicer must dynamically adjust its infill calculations based on the current layer index (`machineLayer`).

For instance, FDM printers usually alternate the direction of the internal infill (hatch pattern) by 90 degrees on every layer (0°, then 90°, then 0°, etc.). This ensures better strength and bonding between layers.

The `LayerRules` provides methods like `getHatchDirection()` to calculate these dynamic settings based on which extruder is currently active and the current Z height.

### Calculating Infill Angle

The `getHatchDirection` method checks the layer index (`mylayer`) and applies the rules loaded from the [Extruder and Material Attributes](04_extruder_and_material_attributes_.md):

```java
// Simplified snippet from LayerRules.java: getHatchDirection()
public HalfPlane getHatchDirection(Extruder e, boolean support) 
{	
    // Determine the layer index relative to the extruder's height
    double myHeight = e.getExtrusionHeight();
    int mylayer = (int)Math.round(machineZ/myHeight);

    double angle;
    
    // Check if the layer index is even or odd
    if(mylayer % 2 == 0)
        angle = e.getEvenHatchDirection(); // Use 0 degrees
    else
        angle = e.getOddHatchDirection();  // Use 90 degrees

    // Convert the angle (e.g., 90) into a mathematical representation (HalfPlane)
    angle = angle * Math.PI / 180;
    // ... return HalfPlane definition ...
}
```

By querying `LayerRules` for the hatch direction, the infill calculation logic ([CSG and Boolean Geometry](03_csg_and_boolean_geometry_.md)) remains simple, while the complexity of determining the correct angle is contained entirely within the `LayerRules` context.

---

## Deep Dive: Reversing Print Paths

In many advanced slicing workflows, the `Producer` calculates and generates GCode layers in memory or writes them to temporary files *out of order*.

Since the slicing is performed top-down (Layer Max, Layer Max-1, Layer Max-2...), but the printing must be done bottom-up (Layer 1, Layer 2, Layer 3...), the files or commands must be reversed before execution.

The `LayerRules` object is responsible for recording the crucial metadata required to perform this reversal:

1.  **File Path:** Where the GCode for this specific layer was temporarily saved (`layerFileNames`).
2.  **Start/End Points:** The coordinates of the first point plotted (`firstPoint`) and the last point plotted (`lastPoint`) for that layer. This is vital so the printer can move quickly from the end of Layer N to the start of Layer N+1 without wasting time.

The `LayerRules` stores this metadata in arrays, indexed by `machineLayer`.

### The Reversal Workflow

Once the [Slicing Orchestrator (Producer)](05_slicing_orchestrator__producer__.md) finishes slicing the entire model (i.e., `modelLayer` hits 0), it calls the `reverseLayers()` method.

```mermaid
sequenceDiagram
    participant Producer: Orchestrator
    participant LayerRules: Layer Context (Metadata)
    participant Printer: GCode Output

    Producer->>LayerRules: reverseLayers()
    Note over LayerRules: Sets reversing = true
    LayerRules->>Printer: Start Run (Prologue)
    loop Layer = 1 to Layer Max
        LayerRules->>LayerRules: Get Z, FirstPoint, LastPoint
        LayerRules->>Printer: Move to FirstPoint (G0 X... Y...)
        LayerRules->>Printer: Copy GCode from Layer File
        LayerRules->>Printer: Move to LastPoint (G1 X... Y...)
        LayerRules->>Printer: finishedLayer()
    end
    LayerRules->>Printer: Terminate (Epilogue)
```

The `reverseLayers()` method iterates *up* the stored layer indices (from 1 to `machineLayerMax`), reads the saved GCode file for that layer, and inserts the necessary positioning and setup commands (`startingLayer`, `singleMove`, `finishedLayer`) before and after the layer's GCode block. This dynamically rebuilds the final, correctly ordered GCode file for printing.

## Conclusion

The `LayerRules` object is the definitive reference for the vertical progression and rules of the entire print job. It tracks the crucial distinction between the model's height (`modelZ`) and the machine's absolute height (`machineZ`), manages the layer-by-layer step function, and calculates dynamic parameters like infill angle. Crucially, it gathers and manages all the necessary metadata to reverse the slicing order (top-down) into the final printing order (bottom-up).

With the layer structure managed, the final pieces of the puzzle involve the actual reading, writing, and parsing of the machine language itself: GCode.

[Next Chapter: GCode Reader and Writer](08_gcode_reader_and_writer_.md)

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/sPyOpenSource/slicer/blob/14916e76ade8bacef4c59ebafd196b6ca522d668/src/org/reprap/geometry/LayerProducer.java), [[2]](https://github.com/sPyOpenSource/slicer/blob/14916e76ade8bacef4c59ebafd196b6ca522d668/src/org/reprap/geometry/LayerRules.java)</sup></sub>