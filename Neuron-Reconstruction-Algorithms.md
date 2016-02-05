# tracing algorithms

Right now 52 implementations/variants of 30 methods (tracing algorithms) have been ported to BigNeuron. Excluding 8 variants that use machine learning to improve the performance of several algorithms, there are 44 implementations (called "algorithms" hereafter) used in bench testing for most of the BigNeuron image data. 

All of the neuron tracing software can be downloaded from the latest binary release of [Vaa3D](http://vaa3d.org). Please check the [Vaa3D Github project page](https://github.com/vaa3d) for more information (the source code locations are documented below as well). Once you launch the software, the tracing methods are available in  from the "main menu -> Plugins -> Neuron Tracing menu". These methods can be executed from either GUI or command line. Due to the limitation of such dependency libraries for various tracing algorithms, the most complete set of tracing methods are available for Linux at this moment.

## list of ported tracing algorithms and their metadata

### (1) APP2

Source code location: /vaa3d_tools/released_plugins/v3d_plugins/neurontracing_vn2

Output reconstruction suffix: *_app2.swc

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s): Xiao, H. and Peng, H. (2013) APP2: automatic tracing of 3D neuron morphology based on hierarchical pruning of a gray-weighted image distance-tree, Bioinformatics, 29, 1448-1454.

### (2) APP1

Source code location: /vaa3d_tools/released_plugins/v3d_plugins/neurontracing_vn2

Output reconstruction suffix: *_app1.swc

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s): Peng, H., Long, F. and Myers, G. (2011) Automatic 3D neuron tracing using all-path pruning, Bioinformatics, 27, i239-i247.

### (3) Advantra

Source code location: /vaa3d_tools/bigneuron_ported/miroslav_r/Advantra

Output reconstruction suffix: *_Advantra.swc

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s): NA

### (4) Axis Analyzer

Source code location: /vaa3d_tools/bigneuron_ported/jiezhou/recon_3d_thin_v1

Output reconstruction suffix: *_axis_analyzer.swc

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s): NA

### (5) BJUT Fast Marching Spanning Tree

Source code location: /vaa3d_tools/bigneuron_ported/zhijiang_zn_bjut/fastmarching_spanningtree_vaa3d

Output reconstruction suffix: *_fastmarching_spanningtree.swc

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s): NA

### (6) BJUT MST: Mean-shift seeds

Source code location: /vaa3d_tools/bigneuron_ported/zhijiang_zn_bjut/MeanshiftSpanningtree

Output reconstruction suffix: *_meanshift.swc

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s): NA

### (7) ENT

Source code location: /vaa3d_tools/bigneuron_ported/chingwei/ENT

Output reconstruction suffix: *_ENT.swc

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s): NA

### (8) EPFL center line + Allen MST

Source code location: /vaa3d_tools/bigneuron_ported/AmosSironi_PrzemyslawGlowacki/RegMST_tracing_plugin

Output reconstruction suffix: *_tubularity_model_S.v3draw_MST_Tracing_Ws_21_th_170.swc

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s): NA

### (9) FarSight Snake

Source code location: /vaa3d_tools/hackathon/zhi/snake_tracing

Output reconstruction suffix: *_snake.swc

Special library dependency: ITK static library

Available for platforms: Mac, and Linux

Comments: Follow the instruction in the README file

Publication(s): DIADEM-Farsight paper (to be added)

### (10) LCMBoost (Multiscale Enhanced)

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (11) LCMBoost (Reg)

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (12) MOST ray tracer

Source code location: /vaa3d_tools/released_plugins/v3d_plugins/neurontracing_MOST

Output reconstruction suffix: *_MOST.swc

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s): Wu, J., et al. (2014) 3D BrainCV: Simultaneous visualization and analysis of cells and capillaries in a whole mouse brain with one-micron voxel resolution, NeuroImage, 87, 199-208.

### (13) MST: simple

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (14) nctuTW

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (15) nctuTW_GD

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (16) NeuronChaser

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (17) NeuronGPS

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (18) NeuroStalker

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (19) NeuTu

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (20) neuTube

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (21) NTUST Ensemble Basic

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (22) NTUST Ensemble V1

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (23) NTUST Ensemble V2N

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (24) NTUST Ensemble V2S

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (25) PSF

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (26) PYZH (Matlab)

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (27) Rivulet

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (28) SimpleTracing: DFS

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (29) SimpleTracing: DT fields

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):

### (30) SimpleTracing: ray tracer

Source code location:

Output reconstruction suffix:

Special library dependency: NO

Available for platforms: Windows, Mac, and Linux

Publication(s):
