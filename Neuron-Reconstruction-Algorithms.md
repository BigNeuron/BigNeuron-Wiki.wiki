# tracing algorithms

Right now 52 implementations/variants of 30 methods (tracing algorithms) have been ported to BigNeuron. Excluding 8 variants that use machine learning to improve the performance of several algorithms, there are 44 implementations (called "algorithms" hereafter) used in bench testing for most of the BigNeuron image data. 

All of the neuron tracing software can be downloaded from the latest binary release of [Vaa3D](http://vaa3d.org). Please check the [Vaa3D Github project page](https://github.com/vaa3d) for more information. Once you launch the software, the tracing methods are available in  from the "main menu -> Plugins -> Neuron Tracing menu". These methods can be executed from either GUI or command line. Due to the limitation of such dependency libraries for various tracing algorithms, the most complete set of tracing methods are available for Linux at this moment.

## list of ported tracing algorithms and their metadata

### (1) All-path-pruning 1 (bottom-up pruning)

Source code location: /vaa3d_tools/released_plugins/v3d_plugins/neurontracing_vn2

Output reconstruction suffix: *_app1.swc

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s): Peng, H., Long, F. and Myers, G. (2011) Automatic 3D neuron tracing using all-path pruning, Bioinformatics, 27, i239-i247.

### (2) All-path-pruning 2 (top-down pruning)

Source code location: /vaa3d_tools/released_plugins/v3d_plugins/neurontracing_vn2

Output reconstruction suffix: *_app2.swc

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s): Xiao, H. and Peng, H. (2013) APP2: automatic tracing of 3D neuron morphology based on hierarchical pruning of a gray-weighted image distance-tree, Bioinformatics, 29, 1448-1454.

### (3) MOST ray tracing

Source code location: /vaa3d_tools/released_plugins/v3d_plugins/neurontracing_MOST

Output reconstruction suffix: *_MOST.swc

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s): Wu, J., et al. (2014) 3D BrainCV: Simultaneous visualization and analysis of cells and capillaries in a whole mouse brain with one-micron voxel resolution, NeuroImage, 87, 199-208.

### (4) NeuTube

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (4) FarSight-Snake

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (5) SimpleTracing-dt

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (6) Simple-RayCasting

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (7) Simple-RollingBall

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (8) TReMap

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (9) MST-Tracing

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (10) NeuronGPSTree(HUST)

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### fastmarching_spanningtree(BJUT)

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### MeanshiftSpanningtree(BJUT)

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### CWlab_method1_version1(NTUST)

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### LCM_boost (A-STAR)

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### NeuroStalker (Sydney)

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### nctuTW(NCTUTW)

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### GD_nctuTW (ALLEN + NCTUTW)

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### 1. SimpleAxisAnalyzer (NIU)
### 1. NeuronChaser(Erasmus)
### 1. smartTrace (ALLEN)
### 1. neutu_autotrace (Janelia + PSU)
### 1. Advantra (Erasmus)
### 1. RegMST (EPFL)
### 1. EnsembleNeuronTracerBasic(NTUST)
### 1. EnsembleNeuronTracerV2n(NTUST)
### 1. EnsembleNeuronTracerV2s(NTUST)
### 1. 3DTraceSWC(Brandeis)
### 1. Rivulet(Sydney)
### 1. ENT(NTUST)
### 1. PSF (Erhan)