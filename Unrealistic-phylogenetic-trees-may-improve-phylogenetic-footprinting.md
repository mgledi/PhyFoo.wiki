This page describes the tools and their configuration used to perform de-novo motif discovery in the publication "Unrealistic phylogenetic trees may improve phylogenetic footprinting".

# Table of Contents
1. [Train a phylogenetic footprinting model ignoring topology and branch lengthsexample](#section1)
2. [Train a phylogenetic footprinting model using a star topology with unified branch lengths](#section2)
3. [Print a motif](#section3)

<a name="section1"></a>
## Train a phylogenetic footprinting model ignoring topology and branch lengths
Please see the TrainModel page for a more comprehensive overview of the available parameters for model training. The following configuration can be used to train a model without evolution. 
    
    # the phylogenetic tree to use in newick format. In this configuration branch lengths will be ignored
    TREE="(SPECIES_0:1.0,SPECIES_1:1.0,SPECIES_2:1.0,SPECIES_3:1.0,SPECIES_4:1.0)";
    # the seed for the random number generator used to split the datasets into training and test
    SEED=0
    # define the classpath with PhyFoo.jar and dependencies
    CLASSPATH="PATH_TO_PhyFoo.jar;PATH_TO_LIBS"
    java -cp $CLASSPATH training.Train
    # define parameters for the algorithm
    --algorithm.emrestarts=20
    --algorithm.emsteps=100
    --input.dataset.fg=YOUR_POSITIVE_DATA_SET
    --input.dataset.bg=YOUR_NEGATIVE_DATA_SET
    --input.splitseed=$SEED
    --input.dataset.fg.train=SIZE_OF_THE_POSITIVE_TRAINING_DATASET
    --input.dataset.bg.train=SIZE_OF_THE_NEGATIVE_TRAINING_DATASET
    --input.dataset.fg.test=SIZE_OF_THE_POSITIVE_TEST_DATASET
    --input.dataset.bg.test=SIZE_OF_THE_NEGATIVE_TEST_DATASET
    --model.newick=$TREE
    --model.fg.length=THE_LENGTH_OF_THE_EXEPECTED_MOTIF
    --model.strandmodel=true
    --model.evolution=false
    --output.results=YOUR_OUTPUT_DIRECTORY/results.dat
    --output.model.shm=YOUR_OUTPUT_DIRECTORY/learnedSHM.dat
    --output.model.background=YOUR_OUTPUT_DIRECTORY/learnedBG.dat

<a name="section2"></a>
## Train a phylogenetic footprinting model using a star topology with unified branch lengths
    
    # the phylogenetic tree to use in newick format. In this configuration branch lengths will be ignored
    GAMMA=0.3 # set to your prefered value
    TREE="(SPECIES_0:${GAMMA},SPECIES_1:${GAMMA},SPECIES_2:${GAMMA},SPECIES_3:${GAMMA},SPECIES_4:${GAMMA})";
    # define the classpath with PhyFoo.jar and dependencies
    CLASSPATH="PATH_TO_PhyFoo.jar;PATH_TO_LIBS"
    java -cp $CLASSPATH training.Train
    # define parameters for the algorithm
    --algorithm.emrestarts=20
    --algorithm.emsteps=100
    --input.dataset.fg=YOUR_POSITIVE_DATA_SET
    --input.dataset.bg=YOUR_NEGATIVE_DATA_SET
    --input.splitseed=$SEED
    --input.dataset.fg.train=SIZE_OF_THE_POSITIVE_TRAINING_DATASET
    --input.dataset.bg.train=SIZE_OF_THE_NEGATIVE_TRAINING_DATASET
    --input.dataset.fg.test=SIZE_OF_THE_POSITIVE_TEST_DATASET
    --input.dataset.bg.test=SIZE_OF_THE_NEGATIVE_TEST_DATASET
    --model.newick=$TREE
    --model.fg.length=THE_LENGTH_OF_THE_EXEPECTED_MOTIF
    --model.strandmodel=true
    --model.evolution=true
    --output.results=YOUR_OUTPUT_DIRECTORY/results.dat
    --output.model.shm=YOUR_OUTPUT_DIRECTORY/learnedSHM.dat
    --output.model.background=YOUR_OUTPUT_DIRECTORY/learnedBG.dat

<a name="section3"></a>
## Print motif