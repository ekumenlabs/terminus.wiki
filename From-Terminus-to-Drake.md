Once we have generated the files that describe the city, we can use them inside Drake. If you only want to visualize the road network, you can simply open the mesh file using Drake visualizer's "Open data" File menu. The expected result for the simple city example should be as depicted below:


[[images/drake_open_simple_city_mesh.png]]

If, on the other hand, you want to use the generated monolane file to navigate a car, you will need to code a small program to do that. In [this Drake branch](https://github.com/ekumenlabs/drake/tree/test/simple_city_monolane/drake/automotive) we have created a sample program that uses the simple city monolane and obj files to drive a car through a couple of points ([diff here](https://github.com/RobotLocomotion/drake/compare/master...ekumenlabs:test/simple_city_monolane)). Below is shown a linked video to the resulting demo:

[![IMAGE ALT TEXT](http://img.youtube.com/vi/OI3uxBQ46zQ/0.jpg)](http://www.youtube.com/watch?v=OI3uxBQ46zQ "Toyota Prius in SimpleCity with Drake simulator")

