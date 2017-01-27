## General description

The project is currently composed of two main parts: the city generation program and a set of visualization and simulation tools. 

The city generation program is used to build city models based on different sources (e.g. procedurally generating new cities or importing existing ones from OpenStreetMaps) and to produce a set of output files that describe that city (at the time of this writing we are generating SDF and RNDF files). The program can be executed from the command line and the detailed installation instructions can be found in https://github.com/ekumenlabs/terminus/blob/master/README.md

On the tools side we are working on stand-alone tools as well as plugins integrated with Gazebo to view road networks and simulate behavior. In particular we have:

- A RNDF checker / visualization tool that generates an SVG file depicting the road network and waypoint information. The tool and the installation instructions can be found in https://github.com/ekumenlabs/terminus/tree/master/tools/rndf_visualizer.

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

- We are now going to build the RNDF file for a pre-processed procedurally generated city. Assuming that the steps in the previous section went OK you can do:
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

- We are now going to build the RNDF file using an Open Street Map file. Firs, you'll need to got to [OSM's web ](http://www.openstreetmap.org/) and export a map area using the "Export" button on the top, save the .osm file to your home directory and the run the following command:
```
$ python terminus/run_generator.py --builder=OsmCityBuilder --parameters osm_map=/home/user/map.osm
```
- This should have created a new `generated_worlds/city.rndf`. To visualize it run 
```
$ tools/rndf_visualizer/build/rndf_visualizer -g generated_worlds/city.rndf 
```
and then 
```
$ eog sample.svg
```

## Opening SDF files that mix models and an RNDF file in Gazebo

### Docker container

First you need to download the [rndf_gazebo_plugin](https://bitbucket.org/JChoclin/rndf_gazebo_plugin) repository into the same directory you have cloned the terminus respository. Next, you need docker installed into your computer, so follow the [respective installation guide](https://www.docker.com/products/overview) if you don't have it yet.

Once you have docker on you machine, change directory:

`cd terminus/docker/`

And then compile your docker container. Detailed instructions can be found [here](https://github.com/ekumenlabs/terminus/blob/master/docker/README.md). We will continue this guide as if you have an Intel driver, but it's the same for NVidia driver. The next step is to compile and run your image:

`make gazebo-terminus-intel`

If you don't have administrative privileges you might need to use sudo. Your container should be compiled and ready for execution.

### Compiling Gazebo Plugin

Create a build directory into the plugin folder:

`cd rndf_gazebo_plugin`

`mkdir build`

Now, you can run the docker image built before to compile the plugin. Go to the docker directory:

`cd terminus/docker`

And run the script (here with Intel graphics driver):

`./run_simulator gazebo-terminus-intel gazebo-terminus-intel`

This will open the container and mount terminus and rndf_gazebo_plugin folder into your current directory. You can change directory to the build folder and follow the instructions from the [README](https://bitbucket.org/JChoclin/rndf_gazebo_plugin). The following steps are explained in detail in the previous link, so from the docker container:

`cd rndf_gazebo_plugin/build`

The following might be done with sudo:

`cmake -DCMAKE_PREFIX_PATH=/tmp/manifold/build/ ..`

`make -j4`

### Configuring environment inside docker:

Add some GAZEBO environmental variables:

`source /usr/share/gazebo-8/setup.sh`

`export GAZEBO_PLUGIN_PATH=${GAZEBO_PLUGIN_PATH}:~/ws/rndf_gazebo_plugin/build/src/rndf_gazebo_plugin/`

`export GAZEBO_PLUGIN_PATH=${GAZEBO_PLUGIN_PATH}:~/ws/rndf_gazebo_plugin/build/src/rndf_driver_plugin/`

`export GAZEBO_RESOURCE_PATH=${GAZEBO_RESOURCE_PATH}:~/ws/rndf_gazebo_plugin/example/`
 
### Run the plugin

Finally, run Gazebo with our plugin (this must not be done with sudo):

`gazebo --verbose <world_file>`

You can use the sample world in the example folder (`~/ws/rndf_gazebo_plugin/example/darpa.world`) which  loads a [sample Darpa file](https://bitbucket.org/JChoclin/rndf_gazebo_plugin/src/b587625d672a483342f9c59cab8260130cccecf4/example/darpa.rndf?at=master&fileviewer=file-view-default) from a Darpa Challenge and it also adds some houses and other models.