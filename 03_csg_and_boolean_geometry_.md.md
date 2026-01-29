# Chapter 3: CSG and Boolean Geometry

In [Chapter 1: STL Object (`STLObject`)](01_stl_object__stlobject__.md), we learned how to load a single piece of geometry. In [Chapter 2: Configuration Management](02_configuration_management_.md), we established the rules for printing it. But what if you want to modify that object? What if you want to cut a perfect hole, combine two separate parts, or automatically generate highly specialized support structures that only exist in the empty space *under* your model?

We need a flexible way to mathematically combine and manipulate shapes without permanently altering the original geometry.

## The Problem: Dynamic Geometry Manipulation

Imagine you have designed a cube and a cylinder separately, and you want to ensure they merge perfectly where they overlap to form a single, strong printed piece. Simply loading both STL files doesn't solve this; the slicer still sees two separate, interpenetrating objects.

**Central Use Case:** We need a system to define complex shapes by combining simple geometric definitions (like cubes, spheres, or planes) using mathematical logic—a technique known as Constructive Solid Geometry (CSG).

CSG allows the slicer to define the final geometry through a *recipe* rather than a fixed list of triangles.

## Core Concept 1: Constructive Solid Geometry (CSG)

CSG defines a shape as a combination of primitive objects (like half-spaces, boxes, or cylinders) linked together by Boolean operators. Think of it as a set of instructions for a high-tech cookie cutter.

In the `slicer` project, this concept is handled by two main classes:

1.  **`CSG3D`:** Defines the full 3D object geometry.
2.  **`CSG2D`:** Defines the 2D cross-section of that object at a specific layer height (used during the actual slicing process).

### The Three Boolean Operations

The core of CSG relies on three simple set operations defined in the `CSGOp` enumeration (`src/org/reprap/CSGOp.java`). These define how two shapes (A and B) interact:

| Operator | Action | Resulting Shape (Intuition) |
| :--- | :--- | :--- |
| **`UNION`** | A + B | Everything contained in A *or* B. (Merging two parts) |
| **`INTERSECTION`** | A & B | Only the space shared by A *and* B. (Finding the overlap) |
| **`DIFFERENCE`** | A - B | Everything contained in A that is *not* in B. (Cutting a hole) |

For example, to cut a cylinder-shaped hole out of a cube, the CSG recipe would be: `DIFFERENCE(Cube, Cylinder)`.

### Defining Geometry in 3D (`CSG3D`)

Primitives like cubes are not defined by thousands of triangles, but by a handful of **Half-Spaces** (`src/org/reprap/geometry/polyhedra/HalfSpace.java`). A Half-Space is simply a 3D plane that divides the universe into two regions (one "inside," one "outside").

A cube is mathematically defined as the **intersection** of six of these Half-Spaces (front, back, left, right, top, bottom).

```java
// Simplified snippet showing CSG definition logic
public static CSG3D intersection(CSG3D a, CSG3D b)
{
    // Handle trivial cases (A & UNIVERSE = A)
    if (a.operator() == CSGOp.UNIVERSE) return b;
    if (b.operator() == CSGOp.NULL) return nothing();

    // Create a new CSG node linking A and B
    CSG3D result = new CSG3D(a, b);
    result.op = CSGOp.INTERSECTION;
    
    // Calculate new complexity for optimization
    result.complexity = a.complexity() + b.complexity(); 
    return result;
}
```

This tree-like structure, combining simple definitions, is what `CSG3D` stores. This representation is powerful because transformations (moving, rotating) are done by transforming the coordinate system of the simple Half-Spaces, rather than re-calculating thousands of triangles.

## Core Concept 2: The Slicing Step (`CSG2D`)

When the slicer needs to determine the shape of a layer, it doesn't need the full `CSG3D` definition. It only needs the 2D cross-section at the current Z height.

The `CSG2D` class handles this conversion, ensuring that the complex 3D shape is accurately reduced to a 2D mathematical boundary at the layer plane.

The `CSG2D.slice()` method takes the 3D model and the current Z height and generates a new 2D CSG expression (built from 2D Half-Planes).

```java
// Simplified overview of the slicing process
public static CSG2D slice(CSG3D t, double z)
{
    // Check the operator of the 3D node (t)
    switch(t.operator())
    {
        case LEAF:
            // Convert the 3D HalfSpace to a 2D HalfPlane at height Z
            return new CSG2D(t.hSpace(), z);
        
        case UNION:  
            // Apply the operation to the children recursively
            return CSG2D.union(slice(t.c_1(), z), slice(t.c_2(), z));
            
        // ... cases for INTERSECTION, etc.
    }
    return CSG2D.nothing();
}
```

## The Conversion to Pixels: `BooleanGrid`

We now have a perfect, continuous mathematical definition of the layer's boundary using `CSG2D`. However, computer processors and 3D printers rely on discrete (pixelated) data.

The `BooleanGrid` (`src/org/reprap/geometry/polygons/BooleanGrid.java`) is the final step in turning the mathematical recipe into a usable map for infill and perimeter calculation. It converts the continuous 2D geometry into a high-resolution 2D pixel map, where each pixel is simply `true` (solid) or `false` (air).

This process is sometimes called **rasterization**.

### Walkthrough: From 3D Concept to 2D Pixel Map

When the slicing algorithm asks for a layer, here is the sequence of events involving CSG:

```mermaid
sequenceDiagram
    participant Slicer
    participant CSG3D: 3D Model Definition
    participant CSG2D: 2D Layer Formula
    participant BGrid: BooleanGrid (BitSet)

    Slicer->>CSG3D: Request Geometry at Z_1
    CSG3D->>CSG2D: slice(3D_Recipe, Z_1)
    Note over CSG2D: Creates 2D mathematical description (CSG2D)
    CSG2D->>BGrid: new BooleanGrid(CSG2D, Bounds)
    Note over BGrid: Uses QuadTree to evaluate the CSG2D formula for every pixel efficiently.
    BGrid-->>Slicer: Returns discrete solid/air map
    Slicer->>Slicer: Calculate toolpaths based on map.
```

### Efficient Conversion with Quad Trees

Since the `BooleanGrid` must operate at the machine's finest resolution (often 0.05 mm), it needs an efficient way to check millions of pixels. It uses a technique called a **Quad Tree** (as seen in the `generateQuadTree` method in `BooleanGrid.java`).

Instead of checking every pixel individually, the Quad Tree recursively divides the layer space into four quadrants:

1.  **Check a large square.**
2.  **Is the square 100% inside the shape?** Fill all pixels with `true` (solid).
3.  **Is the square 100% outside the shape?** Fill all pixels with `false` (air).
4.  **Is the square crossing the boundary?** Divide the square into four smaller quadrants and repeat the process.

This lazy evaluation drastically speeds up the rasterization, only calculating the full mathematical CSG formula near the boundary of the shape.

```java
// Simplified snippet from BooleanGrid.java constructor
public BooleanGrid(CSG2D csgExp, Rectangle rectangle, Attributes a)
{
    // ... setup and bounds calculation ...
    
    // Start the recursive Quad Tree evaluation
    generateQuadTree(
        new iPoint(0, 0), // Start SW corner
        new iPoint(rec.size.x - 1, rec.size.y - 1), // End NE corner
        csgExp
    );
}

// In essence, the generated grid is stored as a large Java BitSet:
// private BitSet bits;
```

Once the `BooleanGrid` is populated, the system can use specialized grid algorithms (like ray-tracing or marching squares, also present in `BooleanGrid.java`) to reliably find the exact perimeters, generate dense infill patterns (`hatch` method), and perform cleanup operations (like `deWhisker`) to remove single, isolated pixels left over from the rasterization process.

## Conclusion

CSG provides the slicer with the mathematical flexibility needed to represent and modify complex parts, supports, and internal structures through simple Boolean recipes. By using `CSG3D` for the overall object and `CSG2D` for slicing, the system efficiently defines the layer geometry. Finally, the `BooleanGrid` discretizes this continuous math into a precise pixel map, which is the foundational data used for generating all the printable paths.

Now that we understand how the geometry is defined and mapped to a layer, we must look at how the materials are tracked and managed throughout this process.

[Next Chapter: Extruder and Material Attributes](04_extruder_and_material_attributes_.md)

---

<sub><sup>Generated by [AI Codebase Knowledge Builder](https://github.com/The-Pocket/Tutorial-Codebase-Knowledge).</sup></sub> <sub><sup>**References**: [[1]](https://github.com/sPyOpenSource/slicer/blob/14916e76ade8bacef4c59ebafd196b6ca522d668/src/org/reprap/CSGOp.java), [[2]](https://github.com/sPyOpenSource/slicer/blob/14916e76ade8bacef4c59ebafd196b6ca522d668/src/org/reprap/geometry/polygons/BooleanGrid.java), [[3]](https://github.com/sPyOpenSource/slicer/blob/14916e76ade8bacef4c59ebafd196b6ca522d668/src/org/reprap/geometry/polygons/CSG2D.java), [[4]](https://github.com/sPyOpenSource/slicer/blob/14916e76ade8bacef4c59ebafd196b6ca522d668/src/org/reprap/geometry/polyhedra/CSG3D.java), [[5]](https://github.com/sPyOpenSource/slicer/blob/14916e76ade8bacef4c59ebafd196b6ca522d668/src/org/reprap/geometry/polyhedra/CSGReader.java), [[6]](https://github.com/sPyOpenSource/slicer/blob/14916e76ade8bacef4c59ebafd196b6ca522d668/src/org/reprap/geometry/polyhedra/HalfSpace.java)</sup></sub>