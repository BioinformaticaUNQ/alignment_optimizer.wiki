# Alignment Optimizer

The Alignment Optimizer is a program that, based on sequence alignment, seeks to improve alignment by means of different methods.
The purpose of each method(filter) is to find the sequence in the alignment, that makes the general score goes down. When the sequence is found,is removed from the alignment and re-score. This procedure is repeated until the best score is achieved.

The criteria used to select the worst sequence in the alignment is the following:
* Sequence that provides more gaps to the alignment.
* Sequence that own more gaps in the alignment.

As the main objective is to improve the alignment, is developed the feature to inject homologous sequences in the general alignment. This feature is optional. The homologous sequences can be provided by a local file or a external database (Entrez).


The results are delivered in a Newick tree and a final alignment as output files. A phylogenetic tree is shown in the console.
In the following sections are described how to change defaults values and run the program.