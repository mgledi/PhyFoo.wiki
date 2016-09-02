## algorithm.*
`algorithm.zoops`: the probability that an alignment contains a binding site. If this value is set to -1 then JStacs will try to infer this value from training data.

`algorithm.emrestarts`: the number of restarts of the expectation maximization algorithm. Only the best run regarding the likelihood is used for further investigations.

`algorithm.emsteps`: The maximal number of expectation and maximization steps (iterations) one EM run is allowed to do. 

`algorithm.pretrainonknownpositions`: This is an expert parameter. Set this parameter to true if you know the positions of the binding sites in the alignments. Each sequence must have an annotation of the form `MOTIF_POS=X`, where X is greater or equal than 0 and smaller than the length of the alignment.

`algorithm.enableshiftcorrection`: This is an expert parameter. Set this parameter to true if at the end of an EM run JStacs should try to find the optimal shift of the inferred motif.

## model.*

## input.*

## output.*