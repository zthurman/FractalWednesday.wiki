***
Welcome to the **FractalWednesday** wiki!
***

This is added as a basic guide for how to use the _FractalWednesday_ python framework for making fractal zooms into the Mandelbrot set. 

* **segmented-zoom-generator.py** does all of the heavy lifting, the following call uses the primary index parameters for the program: 
    
    **video.make_index_to(**ci_Real, ci_Imaginary, z_i, z_f**)**
    * the first two parameters are the Real and Imaginary components of the complex valued initial conditions   
    for the zoom; the third and fourth parameters are the initial z (zoom) value z_i and final z value    z_f   of    the dive

    * **Parameters of Interest for ci**
        * Real   + Imaginary     
        -0.74591 + 0.11254i
***

            -1.764 + 0.01i
***
            -1.772 + 0.013i
***
            -1.254024 + 0.046569i
***
            0.001643721971153 - 0.822467633298876i [here](https://www.dropbox.com/s/d7vqxqmp3jc90kb/RealZoom.mp4?dl=0), [modified color pallette](https://www.youtube.com/watch?v=TegAYwqiUSI&feature=youtu.be), [modified color palette, medium speed, 1100 max_i](https://www.youtube.com/watch?v=_ei0jTbldbc)
***
     * alternate c initial values for zoom coordinates when that becomes applicable

         * c = -0.74591 + 0.11254j

         * c = -1.764 + 0.01j

         * c = -1.772 + 0.013j

         * c = -1.254024 + 0.046569j

         * c = -0.95 + 0.24387j

         * c = -0.925 + 0.26785j

         * c = -0.1011 + 0.9563j

         * c = 0.001643721971153 - 0.822467633298876j

* **mandelbrot.py** contains the functions that the segmented-zoom-generator uses to create the zooms
    * **def gen_palette():** function which creates the color pallete for the complex plane, hsv to rgb

* **PerturbedMandelbrot.py** contains a rendered perturbation theory implementation of the Mandelbrot set

* **mandelbrot_vispy0.py** contains an attempt at rendering a perturbation theory implementation of the Mandelbrot set using OpenGL.