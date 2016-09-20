This page describes the tools and their configuration used to perform de-novo motif discovery in the publication "Unrealistic phylogenetic trees may improve phylogenetic footprinting".

# Table of Contents
1. [Train a phylogenetic footprinting model taking into account base dependencies](#section1)
2. [Train a phylogenetic footprinting model and perform a classification test](#section1)
3. [Print a motif](#section3)

<a name="section1"></a>
## Train a phylogenetic footprinting model taking into account base dependencies
Please see the Parameter page for a more comprehensive overview of the available parameters. The following configuration can be used to train a model taking into account dependencies among neighbored bases. 
    
    # the phylogenetic tree to use in newick format. In this configuration branch lengths will be ignored
    TREE="(SPECIES_0:1.0,SPECIES_1:1.0,SPECIES_2:1.0,SPECIES_3:1.0,SPECIES_4:1.0)";
    # the seed for the random number generator used to split the datasets into training and test
    SEED=0
    # define the classpath with PhyFoo.jar and dependencies
    CLASSPATH="PATH_TO_PhyFoo.jar;PATH_TO_LIBS"
    java -cp $CLASSPATH training.TrainModel
    # define parameters for the algorithm
    --algorithm.emrestarts=20
    --algorithm.emsteps=100
    --input.dataset.fg=YOUR_POSITIVE_DATA_SET
    --input.splitseed=$SEED
    --input.dataset.fg.train=SIZE_OF_THE_POSITIVE_TRAINING_DATASET
    --model.newick=$TREE
    --model.fg.length=THE_LENGTH_OF_THE_EXEPECTED_MOTIF
    --model.strandmodel=true
    --model.evolution=false
    --model.fg.order=YOUR_PREFERED_MARKOV_ORDER_IN_THE_MOTIF
    --model.bg.order=YOUR_PREFERED_MARKOV_ORDER_IN_THE_FLANKING_REGIONS
    --output.model.shm=YOUR_OUTPUT_DIRECTORY/learnedSHM.dat

<a name="section2"></a>
## Train a phylogenetic footprinting model and perform a classification test
To train a model and subsequently perform a classification test use the following configuration:
    
    # the phylogenetic tree to use in newick format. In this configuration branch lengths will be ignored
    TREE="(SPECIES_0:1.0,SPECIES_1:1.0,SPECIES_2:1.0,SPECIES_3:1.0,SPECIES_4:1.0)";
    # the seed for the random number generator used to split the datasets into training and test
    SEED=0
    # define the classpath with PhyFoo.jar and dependencies
    CLASSPATH="PATH_TO_PhyFoo.jar;PATH_TO_LIBS"
    java -cp $CLASSPATH training.TrainModel
    # define parameters for the algorithm
    --algorithm.emrestarts=20
    --algorithm.emsteps=100
    --input.dataset.fg=YOUR_POSITIVE_DATA_SET
    --input.splitseed=$SEED
    --input.dataset.fg.train=SIZE_OF_THE_POSITIVE_TRAINING_DATASET
    --input.dataset.bg.train=SIZE_OF_THE_NEGATIVE_TRAINING_DATASET
    --input.dataset.fg.test=SIZE_OF_THE_POSITIVE_TEST_DATASET
    --input.dataset.bg.test=SIZE_OF_THE_NEGATIVE_TEST_DATASET
    --model.newick=$TREE
    --model.fg.length=THE_LENGTH_OF_THE_EXEPECTED_MOTIF
    --model.strandmodel=true
    --model.evolution=false
    --model.fg.order=YOUR_PREFERED_MARKOV_ORDER_IN_THE_MOTIF
    --model.bg.order=YOUR_PREFERED_MARKOV_ORDER_IN_THE_FLANKING_REGIONS
    --output.model.shm=YOUR_OUTPUT_DIRECTORY/learnedSHM.dat
    --output.model.background=YOUR_OUTPUT_DIRECTORY/learnedBG.dat
    --output.results=YOUR_OUTPUT_DIRECTORY/results.dat

<a name="section3"></a>
## Print motif