# Alignment Optimizer

The alignment optimizer program is divided into three parts.
The first part is to configure the parameters and upload the files. In the second case, alignment improvement algorithms come into play. And finally, the phylogenetic tree is generated and the output files are returned.
Each section is explained in detail below.

***

## 1) Parameter settings and file upload

###  COMMANDS AND ARGUMENT FOR PROGRAM
<br>
<br>
Program commands: <br>
1. align <br>
<br>
>  This command receives as an argument:<br>
>  -f / --file: Path to the align file.<br>
>  -qs: Query sequence header name.<br>
>  -hsp: Path to the homologous sequences .fasta file (requires ADMIT_HOMOLOGOUS parameter enabled).<br>
 
<br>
2. config <br>
This command receives as an argument:<br>
* -r: Reset the config.env file to default.<br>
* -k: Key from the config.env file.<br>
* -v: Value for the key.<br>
<br>
_Valid keys to change :['ADMIT_HOMOLOGOUS', 'MATCH', 'MISMATCH', 'GAP_PENALTY', 'FILE_FORMAT', 'MIN_SEQUENCES', 'DB_HOMOLOGOUS_SEQUENCES', 'N_HOMOLOGOUS_SEQUENCES', 'PURIFY_START', 'PURIFY_END', 'GAPOPEN', 'GAPEXT', 'MATRIX']_
<br>
<br>
###  CONFIGURATION FILE CONFIG.ENV <br>

The values that you can change for the execution are these (except PATH, QUERY_SEQUENCE_HEADER and HOMOLOGOUS_SEQUENCES_PATH that are taken from the arguments passed through the console): <br>
<IMG SRC="https://github.com/BioinformaticaUNQ/alignment_optimizer/blob/master/examples/constants_example_1.jpg">
<br>
<br>
###  GENERATION OF HOMOLOGOUS SEQUENCES
<br>
<br>
Generation of homologous sequences, the program has two ways to search:
<br>
* ENTREZ.
<br>
* File .fasta (passed by argument (-hsp) when executing).
<br>
<br>
By default, it is set to search for ENTREZ.<br>
The sequences will be searched if it is configured in such a way that ADMIT_HOMOLOGOUS is set to 1 (Yes)
***
<br>
<br>
//////////////////////////////////////////////////////////////////
<br>
<br>
## 2) Filters and alignment improvements

In this stage, two algorithms are carried out seeking to improve the initial alignment provided by the user. To determine if one alignment is better than another, a score calculation is performed using the CLUSTALW tool. This can be parameterized by the values loaded in the first stage.
The algorithms are as follows:
Algorithm 1: Filters the sequence that contributes the most gap to the “query” sequence.
Algorithm 2: Filters the sequence with the most gaps in the alignment.
The following is a step-by-step guide on how the algorithms work:
1. We start from an alignment and its calculated score.
2. We checked if the alignment is already in the minimum allowed sequences.
    * In the case that it is not at the minimum, we continue to step 3.
    * If it is at the minimum, we check if the introduction of homologous sequences to the alignment is allowed and if there are still to add. If both premises are true, we continue to step 3, otherwise the algorithm ends.
3. The corresponding sequence is eliminated from the alignment depending on the algorithm that is being executed.
4. We check once more if it is at the minimum allowed sequences.
    * In the case that it is at the minimum, we continue to step 5.
    * If it is not at the minimum, we check if homologous sequences are allowed and if there are still to add. If both premises are true, we continue to step 5, otherwise the algorithm ends.
5. The new alignment and the corresponding new score are calculated.
6. It is verified if the alignment imporves by comparing the scores.
    * If improve, that alignment is returned and the algorithm ends.
    * If it doesn't improve, we continue to step 7.
7. We check if homologous sequences are allowed and if there are still to add.
    * If either of the two premises is false, the algorithm ends.
    * If both are true, continue to step 8.
8. Add a homologous sequence to the alignment.
9. The new alignment and the new corresponding score are calculated.
10. It is verified if the alignment improves by comparing the scores.
    * If improve, that alignment is returned and the algorithm ends.
    * If it does not improve, it is notified and the algorithm ends.

If one of the two algorithms improves the alignment, it tries again to improve from the first one. When the situation occurs that does not improve with any of the two algorithms, this stage is finished, keeping the alignment with the highest score obtained up to that moment. 

Below is an example of alignment improvements:
<br>
<br>
<IMG SRC="https://github.com/BioinformaticaUNQ/alignment_optimizer/blob/master/examples/algorithm_example_1.jpg">

***

## 3) Generation of the phylogenetic tree and the output files

//////////////////////////////////////////////////////////////////

- In console you will see the phylogenetic tree in ascii format.
<br>
<br>
<IMG SRC="https://github.com/BioinformaticaUNQ/alignment_optimizer/blob/master/examples/tree_example_2.jpg">
<br>
<br>
- It will also show the directory where the phylogenetic tree is located in the newick format and the final alignment.
<br>
<br>
<IMG SRC="https://github.com/BioinformaticaUNQ/alignment_optimizer/blob/master/examples/tree_example_1.jpg">
<br>
<br>
//////////////////////////////////////////////////////////////////

