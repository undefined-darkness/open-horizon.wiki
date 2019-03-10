#Getting sources:

    git clone --recursive https://github.com/undefined-darkness/open-horizon/

#Sources update:

    git pull && git submodule init && git submodule update

#Linux requirements:

- cmake
- freeglut3-dev
- xorg-dev
- build-essential
- libopenal-dev
- lua5.1
- lua5.1-dev
- glfw3

on debian-based:

    sudo apt-get update && sudo apt-get install freeglut3-dev xorg-dev build-essential libopenal-dev lua5.1 lua5.1-dev libglfw3-dev cmake git
    git clone --recursive https://github.com/undefined-darkness/open-horizon/
    mkdir open-horizon-cmake && cd open-horizon-cmake && cmake ../open-horizon && make open_horizon

locations convert:

    mkdir convert-locations-cmake && cd convert-locations-cmake && cmake ../open-horizon/convert_locations && make convert_locations