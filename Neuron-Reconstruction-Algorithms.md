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

1. All-path-pruning 2 (top-down pruning)
Source code location:
Output reconstruction suffix:
Special library dependency:
Available for platforms:
Publication(s):

1. MOST ray tracing
1. NeuTube
1. FarSight-Snake
1. SimpleTracing-dt
1. Simple-RayCasting
1. Simple-RollingBall
1. TreMap
1. MST-Tracing
1. NeuronGPSTree(HUST)
1. fastmarching_spanningtree(BJUT)
1. MeanshiftSpanningtree(BJUT)
1. CWlab_method1_version1(NTUST)
1. LCM_boost (A-STAR)
1. NeuroStalker (Sydney)
1. nctuTW(NCTUTW)
1. GD_nctuTW (ALLEN + NCTUTW)
1. SimpleAxisAnalyzer (NIU)
1. NeuronChaser(Erasmus)
1. smartTrace (ALLEN)
1. neutu_autotrace (Janelia + PSU)
1. Advantra (Erasmus)
1. RegMST (EPFL)
1. EnsembleNeuronTracerBasic(NTUST)
1. EnsembleNeuronTracerV2n(NTUST)
1. EnsembleNeuronTracerV2s(NTUST)
1. 3DTraceSWC(Brandeis)
1. Rivulet(Sydney)
1. ENT(NTUST)
1. PSF (Erhan)