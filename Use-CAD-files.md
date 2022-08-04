> :information_source: Updated to BlenderFDS 6.0.x

This wiki page shows how to use external CAD data as a reference
to build your FDS geometries.

## Importing CAD files?

Blender (thus BlenderFDS) can import many different file formats.
In general you can draw your building geometry in your preferred CAD tool
and then import it to Blender for further treatment towards FDS exporting.

There are many [natively supported formats](https://docs.blender.org/manual/en/latest/files/import_export.html).

[Other formats](https://docs.blender.org/manual/en/3.2/addons/import_export/index.html) are supported by official addons.

Even more formats are supported by unofficial addons, developed as external projects (as BlenderFDS), for example [BIM IFC format for 3D architecture](https://blenderbim.org/).

## Importing Autocad DWG files?

Although the DWG format is popular among designers, drafters, and architects, the file type is a proprietary format and not freely usable. The format is owned and managed by Autodesk, and a program can’t technically support it without Autodesk’s API or a license. As obtaining a license for the DWG format comes at a cost, free software like Blender generally doesn’t support the DWG format.

Luckily, there’s a way to work with DWG files in Blender, and, [this article](https://all3dp.com/2/dwg-blender-import-files/) explains how to do it.