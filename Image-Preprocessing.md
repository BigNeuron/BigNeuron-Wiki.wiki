# Preprocessing steps to prepare image data for neuron tracing.

Due to the varying properties of different image datasets contributed worldwide, it is challenging to use a single way to handle image data for reconstruction. BigNeuron provides the following options, and in most cases, we have tested the performance of the reconstruction methods using one or more of them. Some subsets of reconstruction results were randomly sampled and checked by human annotators to ensure the image preprocessing is appropriate given a limited bandwidth of bench-testers in the context of handling a vast amount of image data.

* Raw image. In this case, the image should have 8-bit grayscale intensity and single channel. The higher the pixel intensity, the stronger the signal should be. 
* 

Reconstruction visualization will be supported by Vaa3D. The sorted SWC format reconstruction may also be loaded and visualized in Matlab, CVAPP, neuTube, and many other tools.
● Vaa3D includes a neuron tiling plugin to display many neurons side by side, or on top of each other, thus facilitating comparison of multiple morphologies.
● Vaa3D includes a neuron global feature tool to calculate L-Measure morphological metrics for any reconstruction(s), as well as a “neuron distance” to compute the spatial divergence of two or more neurons.
● The choice of image visualization tools for bench-test datasets will be up to the participating group and include any multi-dimensional data visualizer such as Vaa3D, ImageJ/Fiji, Imaris, etc. Visualization of raw image datasets is not a primary goal of this project and should not be a limiting factor or concern.