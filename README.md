# VYAREY's Water

VYAREY's Water adds moving water to containers in Unreal Engine. It supports adjustable fill levels, sloshing, rim overflow, and leaks through individual holes.


<img width="426" height="240" alt="Video Project 3" src="https://github.com/user-attachments/assets/f39ee5d8-9704-4aa4-ae2f-bc4b14f9fc3b" />
<img width="426" height="240" alt="Video Project 3 (2)" src="https://github.com/user-attachments/assets/edb76f67-0cf8-43e1-8cdb-37a156ad18af" />
<img width="426" height="240" alt="Video Project 3 (1)" src="https://github.com/user-attachments/assets/9dcf72dc-0d4e-42b3-90bd-870058cb5660" />

## Install

1. Close Unreal Editor.
2. Extract the `VYAREYsWater` folder into your project's `Plugins` folder. The descriptor should be at `<Project>/Plugins/VYAREYsWater/VYAREYsWater.uplugin`.
3. Open your project, go to **Edit → Plugins**, and enable **VYAREY's Water**. Restart Unreal Editor if prompted.

This package includes a Windows 64-bit editor module for Unreal Engine 5.9 and the plugin's C++ source. Build the plugin from source as part of your project when packaging a game.

## Add water to a container

1. Search for **Liquid Water Object** in **Place Actors**.
2. Drag it into the container or just above its center. Leave **Water → Cavity → Shape** on **Auto**.
3. Set **Water → Fill Amount** between `0` and `1`. A value of `0.5` fills half the cavity by volume.
4. If automatic fitting picks the wrong actor, use the **Water → Cavity → Container Actor** eyedropper to select the container. For a standalone mesh, you can assign it to **VesselMesh → Static Mesh** on the water actor.

Auto fitting supports regular meshes, Blueprint containers made from multiple mesh components, and level-built boxes with four axis-aligned walls and a bottom. Water follows the root component of a linked Blueprint. The plugin traces the inner walls of a single mesh when possible and falls back to its bounds and **Wall Inset**.

## Set the cavity manually

Disable **Fit Mesh Bounds** to enter cylinder or box dimensions yourself. Measurements are in centimeters.

| Shape | Settings |
| --- | --- |
| **Cylinder** | Use **Cavity Half Extent X** for the inner radius and **Z** for half the inner height. |
| **Box** | Use **Cavity Half Extent X**, **Y**, and **Z** for the three inner half extents. |
| **Convex Mesh** | Assign a separate interior proxy to **Cavity Mesh**. Give it one simple convex collision hull with at most 128 input vertices. |

Use **Cavity Offset** to move the cavity relative to the container pivot. For a custom shell, the interior proxy defines the space occupied by water.

## Set up physics and appearance

- If the water actor owns the shell, enable physics on **VesselMesh**. If the shell belongs to a separate Blueprint, use a physical mesh or collider as that Blueprint's root so the water follows it.
- Set the physical component to **Movable**, give its mesh simple collision, enable **Query and Physics**, and turn on **Simulate Physics**. Use separate simple collision shapes for the walls and bottom when objects need to enter through the opening.
- Change the water materials under **Water → Appearance**. You can apply the included **M_VesselGlass** material to the shell.
- Adjust **Wave Strength** on **Liquid Waves** to change how strongly the water responds to movement.

## Enable rim overflow

**Water → Cavity → Sealed** is on by default. Turn it off for an open container. Boxes, cylinders, and convex cavities with a flat top can use their top boundary as the opening. When the water covers the lowest part of that opening, it drains through the rim. A box draws a broad sheet along the wet edge. If two edges are wet, the visible sheet uses the edge with the stronger flow.

For a custom opening, enter the vertices in order in **Rim Outline**. Use one simple, planar loop in cavity-local coordinates and enter each vertex once. The outline can be concave. The cavity setting still determines the interior water volume.

## Test leaks

1. On the water actor, open **Water → Debug** and set **Debug Button** to a key such as **H**.
2. Set **Hole Diameter** in centimeters.
3. Start **Play**, aim at the container wall, and press the selected button. The wall must block the **Visibility** trace channel. A hole can produce a stream while it is below the waterline.

In a Blueprint, pass the wall's hit result and your leak settings to **Add Leak From Hit** on the **Liquid Waves** component. Use the returned leak ID with **Set Leak Settings** or **Remove Leak**.

## Known limitation

Rim overflow may behave incorrectly on large containers.

## License

Licensed under [Apache 2.0](LICENSE). See [NOTICE](NOTICE) for attribution. Both files are included in the plugin ZIP.
