This page describes the input format of the files used by **PhyFoo**. 

The input for **PhyFoo** are typically files in [FASTA-format](https://de.wikipedia.org/wiki/FASTA-Format). **PhyFoo** reconstructs alignments according to the sequence annotations in the headers of the sequences. Each header must contain a gene identifier and a species identifier. 

Example of an FASTA-file that contains two alignments of human and dog.

    >gene=gene1; species=human;
    >AAAACGTCCAGCT-AACG--AA
    >gene=gene1; species=dog;
    >AATAGGTCGAGCTA----CCAA
    >gene=gene2; species=human;
    >TTTCGCGTATCGGGC
    >gene=gene2; species=dog;
    >---------------

Each alignment must be complete. That means that missing sequences in an alignment must be filled with the gap-symbol.
