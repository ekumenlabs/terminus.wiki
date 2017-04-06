Once we have generated the files that describe the city we can use them in Drake. If we only want to visualize the road network we can simply open the mesh file using Drake visualizer's "Open data" File menu. The expected result for the simple city example should be as depicted below:

[[images/drake_open_simple_city_mesh.png]]

If, on the other hand, we want to use the generated monolane file to navigate a car we need to set up a small program to do that. In [this branch](...) we have created a sample program that uses the simple city monolane and obj files to drive a car through a couple of points. Below is shown a linked video to the resulting demo:

