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

Even though the previous command generated two files to describe the road network of the city (one for the RNDF format and another for monolane) we still need to post-process those files to get a visual representation of them.



