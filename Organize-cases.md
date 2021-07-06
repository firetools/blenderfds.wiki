This wiki page explains how to organize the namelists of your FDS case

 * [The Blender Object and its Material data-blocks](#the-blender-object-and-its-material-data-blocks)
 * [Setting the boundary condition of `OBST` and `VENT` namelists](#setting-the-boundary-condition-of-OBST-and-vent-namelists)
 * [Setting the boundary conditions of `GEOM` namelists](#setting-the-boundary-conditions-of-geom-namelists)

## Order of exported FDS namelist groups

A tipical FDS case consists of thousand of lines.
BlenderFDS generates a sorted list of FDS namelist groups from `Blender Scene`, `Object`, and `Material` entities.

The order of namelists in the exported FDS case file is the following:

| Order | Category | Example namelists | Exported From | Reference |
| :---: | :--- | :--- | :--- | :--- |
| 1 | General configuration | `HEAD`, `TIME`, `MISC`, `REAC`, ... | `Blender Scene` | See [link](Quickstart#blender-scene-tab) |
| 2 | Free text | Any namelist group | `Blender Text` | See [link](Quickstart#the-text-editor) |
| 3 | Boundary conditions | `SURF` | `Blender Material` | See [link](Quickstart#blender-material-tab) |
| 4 | Geometric entities  | `OBST`, `VENT`, `GEOM`, `SLCF`, `DEVC`, ... | See [link](Quickstart#blender-object-tab) |

Boundary conditions are sorted in alphabetic order by name, their FDS `ID` parameter.

The geometric entities are grouped by `Blender Collection` and sorted in alphabetic order by name, their FDS `ID` parameter.

## Blender Collections

There are always many `Blender Object` entities in a `Scene`, each of them representing one or more namelist groups.
In fact a typical FDS case consists of solid obstacles (eg. `OBST`, `GEOM`), their boundary condition patches (eg. `VENT`), many output quantities or control devices (eg. `SLCF`, `DEVC`, ...).

`Blender Collection` groups help you keep everything organized by allowing you to group like geometric entities together.
Collections are used to just logically organize your case, or to facilitate one-step appending or linking between several Blender files or across scenes.

All you need to do to create a new collection is to right-click in Blender `Outliner` panel and select that top left button. Then drag your geometric entities in and out of your collection.

![](images/organize-cases/create-new-collection.png)

You can reorder the collections by dragging and dropping each of them in the `Outliner` panel at the desired position. For example, if you want to have all your `MESH` lines, and relative `VENT` boundary conditions, first in the FDS case file:

 * create a collection suitably named (eg. `Domain`),
 * put all your `MESH` and related `VENT` entities into the collection,
 * drop the created collection to the first position in the `Outliner` panel.

![](images/organize-cases/domain-collection.png)

This example is exported as follows, first the `Domain` collection, then the rest:

```fortran
! --- Geometric namelists from Blender Collection <Domain>
&VENT ID='Domain bc VENTs_0' PBX=... SURF_ID='OPEN' /
&VENT ID='Domain bc VENTs_1' PBX=... SURF_ID='OPEN' /
&VENT ID='Domain bc VENTs_2' PBY=... SURF_ID='OPEN' /
&VENT ID='Domain bc VENTs_3' PBY=... SURF_ID='OPEN' /
&VENT ID='Domain bc VENTs_4' PBZ=... SURF_ID='OPEN' /
&MESH ID='First MESH' IJK=20,20,20 XB=... /
&MESH ID='Second MESH' IJK=20,20,20 XB=... /
! --- Geometric namelists from Blender Collection <Collection>
&VENT ID='Burner' SURF_ID='Burner bc' XB=... /
&OBST ID='Cube' SURF_ID='Material bc' XB=... /
&SLCF ID='Temp slice' QUANTITY='TEMPERATURE' PBX=... /
```

You can even disable an entire collection from being exported to the FDS case by clicking on the `Disable in Renders` button.

![](images/organize-cases/disable-collection.png)

See [this page](https://docs.blender.org/manual/en/latest/scene_layout/collections/collections.html) of the Blender Manual for a reference on collections. 

## Parenting Objects

Unlike collections, parenting groups objects together with a transformation relationship.



## Blender View Layers

## Blender Scenes

## Linked libraries



## The Blender Object and its Material data-blocks

`Blender Material` data-blocks controls the appearance of a `Blender Object`:
its color, texture, and how the light interacts with it.
The shape of each object can be decorated by one or more materials.
At the very top of the `Material` tab of the `Properties` panel, you find the material slots,
the list of all the materials that are referenced by the object
and can be used to set the appearance of the shape faces.
When looking at the list of material slots, the currently selected slot sets the *active* material.

As with all Blender data-blocks, even `Blender Material` data-blocks can be shared
between objects and `.blend` files.

BlenderFDS uses those same materials to define the boundary conditions,
both exporting/importing the related `SURF` namelists,
and appling them to certain objects with the `SURF_ID` parameter.

## Setting the boundary condition of `OBST` and `VENT` namelists

In BlenderFDS, the *active* material of the object with `OBST` and `VENT` namelists
is exported as its `SURF_ID` boundary condition.

![](images/boundary-conditions/VENT_properties_SURF_ID.png)

The `Material` tab of the `Properties` panel contains the parameters of the linked `SURF` namelists.

![](images/boundary-conditions/SURF_properties.png)

By default, the `SURF` namelist gets exported only when called by any of the exported objects.
Anyway, you can have all the `SURF` lines exported by selecting the `All SURFs` toggle
in the exporting panel opened by the `File > Export > NIST FDS` menu.

![](images/boundary-conditions/Export_all_SURFs.png)

Here is an example of the exported FDS namelists:

```fortran
&SURF ID='Burner bc' RGB=255,0,0 HRRPUA=500.0 /
&VENT ID='Burner' SURF_ID='Burner bc' XB=-1.,1.,-1.,1.,1.,1. /
```

Conversely, the `SURF_IDS` and `SURF_ID6` parameters of the `OBST` namelist are not supported.
If you need to define different boundary conditions on the faces of an `OBST` parallelepiped,
add one or more `VENTs` over the appropriate faces, or use the new `GEOM` namelist.

## Setting the boundary conditions of `GEOM` namelists

The `GEOM` geometric namelist extends the traditional `OBST` box-shaped obstacle
to a generic-shaped obstacle in the fluid domain, as shown in the [Geometries wiki page](Geometries).

A different boundary condition can be assigned to each face of the triangulated surface.
The available boundary conditions are linked into the `GEOM` line by the `SURF_ID` parameter.
Then they are assigned to each face by an index in the `FACES` parameter.
See the [FDS User's Guide](https://pages.nist.gov/fds-smv/manuals.html) for further details.

BlenderFDS can export/import the index pointing to the right `SURF` namelist for each face.

In the case of `GEOMs`, you can add as many boundary conditions as you like to the object
by adding `Blender Material` data-blocks to its materials slots,
and assign those boundary conditions to each of the faces of the object shape.

The following screencast shows how to assign different boundary conditions to the faces of the object shape. 

![](images/boundary-conditions/GEOM_assign_material.gif)

Here is an example of the exported FDS namelists:

```fortran
&SURF ID='Burner bc' RGB=255,0,0 HRRPUA=500.0 /
&GEOM ID='Example' SURF_ID='INERT','Burner bc' VERTS=... FACES=... /
```
