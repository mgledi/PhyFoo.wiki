This page describes the tools and their configuration used to perform de-novo motif discovery in the publication "Unrealistic phylogenetic trees may improve phylogenetic footprinting".


# Train a phylogenetic footprinting model
    gamma=1.0
    TREE="(SPECIES_0:${gamma},SPECIES_1:${gamma},SPECIES_2:${gamma},SPECIES_3:${gamma},SPECIES_4:${gamma})";
    
    # define parameters for the algorithm
    algorithm="
          --algorithm.emrestarts=20
          --algorithm.emsteps=100
          --algorithm.training.prob_thresh_for_weights=0.5
          --algorithm.training.motif_qualitiy_threshold=0.0"

    java -cp PhyFoo.jar training.Train

# Classification

# Print