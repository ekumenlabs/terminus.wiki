## General description

The project is currently composed of two main parts: the city generation program and a set of visualization and simulation tools. 

The city generation program is used to build city models based on different sources (e.g. procedurally generating new cities or importing existing ones from OpenStreetMaps) and to produce a set of output files that describe that city (at the time of this writing we are generating SDF and RNDF files). The program can be executed from the command line and the detailed installation instructions can be found in https://github.com/ekumenlabs/terminus/blob/master/README.md

On the tools side we are working on stand-alone tools as well as plugins integrated with Gazebo to view road networks and simulate behavior. In particular we have:

- An RNDF checker / visualization tool that generates an SVG file depicting the road network and waypoint information. The tool and the installation instructions can be found in https://github.com/ekumenlabs/terminus/tree/master/tools/rndf_visualizer.

- A Gazebo plugin to render a street network based on an RNDF file. The plugin code can be found in https://bitbucket.org/JChoclin/rndf_gazebo_plugin. We also provide a docker image that builds on an edge Gazebo version together with our plugin that can be found in https://github.com/ekumenlabs/terminus/tree/master/docker (note: this is the recommended way to test the plugin).

- A Gazebo plugin to move an object along a road network. This can be used to simulate other moving objects along the roads. For the time being the code of this plugin is also in https://bitbucket.org/JChoclin/rndf_gazebo_plugin, but we may split it in the future.

## Getting started

### Simple city generation and RNDF visualization

- Follow the instructions in https://github.com/ekumenlabs/terminus#install-with-virtualenv. If the installation went ok you should be able to successfully run the tests
```
$ ./run_tests.sh
```
- Create a minimal city by using the simple city builder:
```
$ python terminus/run_generator.py --builder=SimpleCityBuilder
```
- The previous step should have created a `city.rndf` file in the `generated_worlds` directory.
- Follow the instructions in https://github.com/ekumenlabs/terminus/tree/master/tools/rndf_visualizer#how-to-compile-it to compile the RNDF visualization tool.
- From the terminus root, run
```
$ tools/rndf_visualizer/build/rndf_visualizer -g generated_worlds/city.rndf
```
- The previous step should have generated an SVG file for that RNDF in `tools/rndf_visualizer/build/`. You can open it by doing 
```
$ eog sample.svg.
```

### Procedural city generation and RNDF visualization

- We are now going to build the RNDF file for a pre-processed procedurally generated city. Assuming that the steps in the previous section went ok you can do:
```
$ python terminus/run_generator.py --builder=ProceduralCityBuilder --parameters verticesFilename=samples/sample_city_10km_squared/mycity polygonsFilename=samples/sample_city_10km_squared/mycity_polygons.txt
```
- This should have created a new `generated_worlds/city.rndf`. To visualize it run 
```
$ tools/rndf_visualizer/build/rndf_visualizer -g generated_worlds/city.rndf 
```
and then 
```
$ eog sample.svg
```

### Open Street Map city generation and RNDF visualization

**TODO**

## Opening RNDF files in Gazebo

**TODO**

## Opening SDF files that mix models and an RNDF file in Gazebo

**TODO**