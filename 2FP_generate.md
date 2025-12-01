## install /setup 


On a linux ubuntu-like system

    wget https://github.com/FreeCAD/FreeCAD/releases/download/1.0.2/FreeCAD_1.0.2-conda-Linux-x86_64-py311.AppImage
    chmod +x FreeCAD_1.0.2-conda-Linux-x86_64-py311.AppImage
    ./FreeCAD_1.0.2-conda-Linux-x86_64-py311.AppImage

## Modifications

open version to change from `cuvette_holder/variants/3d_print/flanged/*.FCStd`

In spreadsheet, modify these measures:

    CuvetteLength = CuvetteWidth = 13.5 mm (or whatever tube you want to match)
    CuvetteCapDiameter = 24.5 mm
    BaseUpperMargin = 10 mm

    # this reduces the upper part of holder 10mm
    CuvetteHeight = 45 mm - 12.5 mm

save as `cuvette_holder_2FP[TUBENAME].FCStd`

## export stl

    1) open saved file if it is not still open
    2) mesh in menu selector
    3) select `Body`
    4) Go to 'Meshes' -> 'Create mesh from shape ...' 
    5) Select the 'Standard' meshing option set the 'surface deviation' to 0.001 mm and the 'Angular deviation' to 1 degree.
    6) OK
    7) right click on the mesh in the 'Model' tab of the combo view and select 'Export Mesh ...' 

save as `cuvette_holder_2FP[TUBENAME].stl`

Slice and print
