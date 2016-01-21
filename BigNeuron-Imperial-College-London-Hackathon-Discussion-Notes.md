Qualitative assessment on the distance comparison:
* break down to different labs, cells, microscopies 

New Metrics :
* topology
* L-measure 
* regional info is important for clustering: Landmarks (pia surface, soma location relative to pia)
* how fragmented ( # subtrees)
* dendrogram matching

Simulate images for testing:
* Synthesis neuron (Lida) 
* simulation => SWCs==> Imaging ( Erik) ==> reconstruction
* differences between real imaging data
* how the results vary according to:
         SNR/cell types/background noise ( extracted from real background)/imperfect staining/PSF/artifacts

SWC format :
*  document swc possibilities for this project:
*  allow multiple trees/soma/roots
*  sorted ( do sorting as a post-processing step )
*  no loops (detect loops? in sorting already?) 


Consensus skeleton:
* http://www.nature.com/neuro/journal/v14/n8/full/nn.2868.html
* hierarchical consensus (need filtering out fragmented entries)
* alg1: vote_map==> non-max suppression== > max spanning tree
* alg3: clustering point establish correspondences ==>Przemysław 's method ==> prunning




 
