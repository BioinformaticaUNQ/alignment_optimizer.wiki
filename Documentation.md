# Alignment Optimizer

The alignment optimizer program is divided into three parts.
The first part is to configure the parameters and upload the files. In the second case, alignment improvement algorithms come into play. And finally, the phylogenetic tree is generated and the output files are returned.
Each section is explained in detail below.

***

## 1) Parameter settings and file upload

//////////////////////////////////////////////////////////////////

- CONFIGURACION DE PARAMETROS
- ARGUMENTOS VALIDOS
- CARGA DEL FASTA
- GENERACION DE LAS SECUENCIAS HOMOLOGAS
- ¿?

//////////////////////////////////////////////////////////////////

***

## 2) Filters and alignment improvements

In this stage, three algorithms are carried out seeking to improve the initial alignment provided by the user.
To determine if one alignment is better than another, a score calculation is performed using the CLUSTALW tool. 
(This can be parameterized by the values ​​loaded in the first stage for the fields "MATCH", "MISMATCH" and "GAP_PENALTY")

### Algorithm 1: 
Filters the sequence that contributes the most gap to the “query” sequence.
### Algorithm 2: 
Filters the sequence with the most gaps in the alignment.
### Algorithm 3: 
Adds a homologous sequence to the alignment.

<br>
In the event that one of the three algorithms improves the alignment, it tries again to improve from the first one.
When the situation occurs that does not improve with any of the three algorithms, this stage is finished, keeping the alignment with the highest score obtained up to that moment.
Below is an example of alignment improvements:
(((FOTO)))

***

## 3) Generation of the phylogenetic tree and the output files

//////////////////////////////////////////////////////////////////

- ÁRBOL FILOGENÉTICO
- ARCHIVOS DE SALIDA: ALINEACIÓN, ÁRBOL, ALGO MAS?
- ¿?

//////////////////////////////////////////////////////////////////