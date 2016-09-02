## algorithm.*
`algorithm.zoops`: the probability that an alignment contains a binding site. If this value is set to -1 then JStacs will try to infer this value from training data.

`algorithm.emrestarts`: the number of restarts of the expectation maximization algorithm. Only the best run regarding the likelihood is used for further investigations.

`algorithm.emsteps`: The maximal number of expectation and maximization steps (iterations) one EM run is allowed to do.

`algorithm.pretrainonknownpositions`: This is an expert parameter. Set this parameter to true if you know the positions of the binding sites in the alignments. Each sequence must have an annotation of the form `MOTIF_POS=X`, where X is greater or equal than 0 and smaller than the length of the alignment.

`algorithm.enableshiftcorrection`: This is an expert parameter. Set this parameter to true if at the end of an EM run JStacs should try to find the optimal shift of the inferred motif.

## model.*
`model.fg.length`: The length of the expected binding sites to search for, e.g., 20. 

`model.fg.order`: The Markov order of the motif model, i.e., the number of preceding bases to take into account when calculating the probability of a base _a_ at position _w_ in a putative binding site. When taking into account evolution **PhyFoo** only supports order 0 and order 1.

`model.fg.newick`: The phylogenetic tree in Newick format the motif model relies on. If this parameter is not defined then **PhyFoo** uses `model.newick` as fallback. 

`model.strandmodel`: If true than **PhyFoo** uses JStacs' StrandModel to take into account both strands for de-novo motif discovery.

`model.bg.flanking.order`: The Markov order of the background model that is used to model the flanking regions of a binding site. I.e., the number of preceding bases to take into account when calculating the probability of a base _a_ at position _u_ in the non binding site of motif-bearing alignments. When taking into account evolution **PhyFoo** only supports order 0 and order 1.

`model.bg.order`: The Markov order of the background model that is used to model the negative data, i.e., the number of preceding bases to take into account when calculating the probability of a base _a_ at position _u_ in non-motif-bearing alignments. When taking into account evolution **PhyFoo** only supports order 0 and order 1.

`model.evolution`: Set to true if the topology and the branch lengths of the defined phylogenetic trees should be taken into account. Set to false **PhyFoo** should ignore branch lengths and complex topologies and instead should use an optimised model that only takes into account that binding sites occur at the same positions in sequences of one alignment. (The latter option is much faster and supports higher Markov orders larger than one.)

`model.bg.flanking.newick`: The phylogenetic tree in Newick format the background model relies on that is used to model  the non binding site regions in a motif-bearing alignment. If this parameter is not defined then **PhyFoo** uses `model.newick` as fallback. 

`model.bg.newick`: The phylogenetic tree in Newick format the background model relies on. If this parameter is not defined then **PhyFoo** uses `model.newick` as fallback. 


## input.*

## output.*