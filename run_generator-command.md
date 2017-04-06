## `run_generator` ##

The `run_generator` command is the main entry point to the system. It allows to build a city model from a chosen source and generate a set of files to describe it. The only mandatory argument you need to provide to this command is the builder it should use to generate the city model. Below we tell the runner to use the `SimpleCityBuilder`:

```
$ python terminus/run_generator.py --builder=SimpleCityBuilder
Building city using SimpleCityBuilder
Generating RNDF file
Generating monolane file
```

Unless otherwise stated, the output files describing the city will be placed in the `generated_worlds/` directory, starting with the `city` prefix. For this particular case you should see:

```
$ ll ./generated_worlds/
total 64
drwxrwxr-x 2 andres andres  4096 abr  5 17:19 ./
drwxrwxr-x 9 andres andres  4096 abr  5 15:53 ../
-rw-rw-r-- 1 andres andres 30306 abr  5 17:19 city_monolane.yaml
-rw-rw-r-- 1 andres andres  5713 abr  5 17:19 city.rndf
```

### Using the `--debug` flag ###

Even though the previous command generated two files to describe the road network of the city (one for the RNDF format and another for monolane), we still need to post-process those files to get a visual representation of them. In order to avoid that repetitive process and provide extra debug information we added a `--debug` flag that can be passed to the `run_generator` command. By doing so you will get<sup>1</sup>:

- Statistics of the city being generated.
- If the RNDF visualizer in this repo has been compiled (see [here](https://github.com/ekumenlabs/terminus/tree/master/tools/rndf_visualizer)), it will generate an SVG file depicting the road network, showing the waypoints and the exit-entry connections.
- If [Drake](https://github.com/RobotLocomotion/drake) has been compiled in your machine and you set up the `DRAKE_DISTRO` environment variable to point to its root path, the generator will run the `yaml_to_obj` tool to create an `obj` file representing the monolane road.

[1] Please note that current `yaml_to_obj` tool has a restriction on the length of the segments that are valid and will fail for most of the generated files. See [this issue](https://github.com/RobotLocomotion/drake/issues/5745) for more information (as a workaround, you can temporarily comment [this line](https://github.com/RobotLocomotion/drake/blob/master/drake/automotive/maliput/utility/generate_obj.cc#L413))

To test this out run:

```
$ python terminus/run_generator.py --builder=SimpleCityBuilder --debug
Building city using SimpleCityBuilder
====================================
Statistics for city_1
====================================
Roads: 12
Intersections: 25
Lanes: 12
Total lane waypoints: 124
Total lane intersections: 100
Average lane waypoints: 10.3333333333
Average lane intersections: 8.33333333333
Buildings: 120
Blocks: 24
====================================
Generating RNDF file
Generating SVG for RNDF
Generating monolane file
Generating OBJ for monolane
```
And check the contents of the output directory:

```
ll ./generated_worlds/
total 8424
drwxrwxr-x 2 andres andres    4096 abr  6 10:15 ./
drwxrwxr-x 9 andres andres    4096 abr  5 15:53 ../
-rw-rw-r-- 1 andres andres     351 abr  6 10:14 city_monolane.mtl
-rw-rw-r-- 1 andres andres 8490019 abr  6 10:14 city_monolane.obj
-rw-rw-r-- 1 andres andres   30306 abr  6 10:14 city_monolane.yaml
-rw-rw-r-- 1 andres andres    5713 abr  6 10:14 city.rndf
-rw-rw-r-- 1 andres andres   38246 abr  6 10:14 city.svg
```

#### city.rndf

[[images/SimpleCityRNDF.png]]

#### city_monolane.obj

[[images/SimpleCityMonolane.png]]
