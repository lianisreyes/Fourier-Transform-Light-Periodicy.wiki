# Welcome to the Fourier-Transform-Light-Periodicy WIKI!

### **What was the intention?** 
This is documentation for ASTR5470 Final Project that focuses on locating periodic behaviors in light curves. This can be used for pulsar sources and any other source that produces periodic light behavior. The method that is utilized is Fast Fourier Transforms to find the periodicity of a light curve. The code also uses the shah function in order to create pulse train to test the main code. 

### **Inputs:**
This code uses artificial data to test out its efficiency and amount of noise it can tolerate, however a file with data can be used as well. You can use the artificial data file to create a pulse train or import your own .npz file.  

### **Outputs:**
Three plots should be able to be produced. The the pulse profile plot (should you use the artificial data module), General overview of you data plot, the final harmonics after fft plot. Also produces and .npz file for artificial data called TestData.npz. 

### **Acknowledgments:**
The author would like to acknowledge Reynier Squillace for providing help and references for this project to function correctly. 