# Drake Wiki

## Load obj files with texture files into drake_visualizer

To load a textured mesh represented in obj/mtl files you should do the following from Drake's repository path

`./build/install/bin/directorPython assimp2vtk.py [/path/to/obj/file]`

You can find more information about it in https://bitbucket.org/ekumen/terminus-simulation/issues/98

## Link against a shared library installed in your system with Bazel

You have to add the following lines to the BUILD file (just an example if we want to link against ignition math 2):

```
    linkopts = [
        "-lignition-math2",  
    ],
    copts = [
        "-I/usr/include/ignition/math2", 
        "-std=c++11"  
    ],
```

This is the output of `pkgconfig --cflags --libs ignition-math2`