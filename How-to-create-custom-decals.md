Open Horizon loads decals as zip files from the folder decals/

Zip file must contain file info.xml

Example:

    <!--Open Horizon example decal-->

    <decal plane="f22a" base="0">
        <image file="open_horizon.tga"/>
        <color2 r="98" g="222" b="253"/>
    </decal>

root node _decal_
    attribute _plane_: plane id, same as file names in uvmaps.zip
    attribute _base_: base decal index

node _image_, optional. Drawn on top of the base decal
    attribute _file_: filename of the texture inside zip, must be in tga format

nodes _color0_ - _color5_, optional. Override base decal colors
    attributes _r_, _g_, _b_: color in range 0-255. May be out of range to achieve stronger colors 

UVMaps reference: uvmaps.zip
