Qualitative assessment on the distance comparison:
* break down to different
* *     labs
* *     model organism
* *     cells
* *     microscopies
* *     staining (any meta data)
* *     image quality

Provide detailed analysis sheet and provide feedback to data contributors to improve their own data generation techniques


Assessment of underlying algorithms:
* get insight into why particular methods rank higher than others (per metric, organism, etc...)
* can we categorize methods (or eventually modularize them)?
* can we get ideas/pointers for future method development based on this?

New Metrics :
* topology
* L-measure
* Sholl analysis
* regional info is important for clustering: Landmarks (pia surface, soma location relative to pia)
* how fragmented ( # subtrees)
* dendrogram matching

Simulate images for testing:
* Synthesis neuron (Lida) 
* simulation => SWCs==> Imaging ( Erik) ==> reconstruction
* differences between real imaging data
* how the results vary according to:
         SNR/cell types/background noise ( extracted from real background)/imperfect staining/PSF/artifacts

Other ways to generate "ground truth" (in addition to manual annotation and computer simulation)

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




 
