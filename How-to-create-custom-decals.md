Open Horizon loads decals as zip files from the folder decals/

Zip file must contain file `info.xml`

Example:

    <!--Open Horizon example decal-->

    <decal plane="f22a" base="0">
        <image file="open_horizon.tga"/>
        <color2 r="98" g="222" b="253"/>
    </decal>

root node `decal`
    attribute `plane`: plane id, same as file names in uvmaps.zip
    attribute `base`: base decal index

node `image`, optional. Drawn on top of the base decal
    attribute `file`: filename of the texture inside zip, must be in tga format

nodes `color0` - `color5`, optional. Override base decal colors
    attributes `r`, `g`, `b`: color in range 0-255. May be out of range to achieve stronger colors 

UVMaps reference: [uvmaps.zip](http://rgho.st/download/6dWZ6XBMF/1f26b90aa39d8d2775bb31bfd787179ec292ac34/uvmaps.zip)