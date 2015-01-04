Welcome to the FractalWednesday wiki!

This is added as a basic guide for how to use the FractalWednesday python framework for making fractal zooms into the Mandelbrot set. 

* segmented-zoom-generator.py does all of the heavy lifting, the following call determines the primary index parameters for the program: 
    
    video.make_index_to(ci_Real,ci_Imaginary, z_i, z_f) 
    * the first two parameters are the Real and Imaginary conponents of the complex valued initial conditions   
    for the zoom; the third and fourth parameters are the initial z (zoom) value z_i and final z value    z_f   of    the dive

    * **ci Parameters of Interest**