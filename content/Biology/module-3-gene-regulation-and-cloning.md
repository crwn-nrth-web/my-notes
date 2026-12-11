---
title: module-3-gene-regulation-and-cloning
draft: false
tags:
  - biology
---
> [[Genetics]] 
 
# Recombinant DNA and cloning

 **molecular cloning** = the process of using living cells to make many exact replicas of a fragment of foreign DNA
 1. take a DNA fragment and insert it into a specialized chromosome-like carrier called a *vector*
 2. transfer the vector with its insert into cells. Copies will be made through replication. These copies are known as *DNA clones*

*Recombinant proteins* are formed when DNA from one species is transplanted into another species
- The first therapeutic product to be synthesized using recombinant DNA was *insulin* (first in E.coli, now done in yeast)

### how to form a DNA fragment

**Restriction enzymes** (REN) = endonucleases that exist naturally in prokaryotes
- in the natural host, their function is to recognize foreign DNA sequences and cut it into pieces for further degradation by host exonucleases
- this restricts what type of DNA can exist in the host

Restriction enzymes can be used in gene cloning to cut DNA at specific target sequences so scientists can splice DNA fragments from different sources to form recombinant DNA

**Type II REN** = specific type of restriction enzyme that recognizes inverted palindromic sequences in DNA. When they cut within these sequences, they leave either cohesive (sticky) ends or blunt ends

*cohesive ends* = has a overhang

![[Pasted image 20261119173857.png|450]] %%iw-row align=center%%


*recognition site* is always read 5' to 3'

Separation of DNA fragments can be done through the process of electrophoresis

**Electrophoresis** = the movement of charged molecules in an electric field
- DNA in solution is weakly acidic (negatively charged)
- gel electrophoresis distinguishes DNA fragments by size. The larger fragments move more slowly through the gel matrix than smaller fragments

**Restriction maps** = shows the order of different size fragments within a clone
- it shows where the cut sites are for a certain restriction enzyme
- consists of linear (or circular) diagrams of the sites along a DNA segment 

### Cloning using restriction enzymes

**Plasmids** = circular double-stranded DNA
- each has an origin of replication, several unique sites for restriction enzymes (multiple cloning sites), and a gene referred to as a selectable marker 

**YAC vectors** = yeast artificial chromosomes (YAC) are linear vectors built to mimic a yeast chromosome
- advantage of these is that they can hold huge segments of DNA

**Process**
1. use restriction enzyme (EcoRI) to cut upon the plasmid at one of the multiple cloning sites and insert a linear fragment of DNA with compatible ends
2. treat the digested plasmid with a phosphate to stop the vector from cloning on itself without an insert 
3. DNA ligase then covalently binds the plasmid to the new fragment generating a *construct* (plasmid + DNA fragment)
4. *transformation* =  introduce the ligated mixture into the bacterial strain of choice (e.g. E.coli)
5. *screening* = most of the surviving cells do not take up any DNA at all while a tiny fraction takes up either an empty (self-ligated) vector or the desired recombinant plasmid. 
	- eliminate all the surviving cells that failed to take up a plasmid. Spread the cells onto a nutrient agar with the antibiotic ampicillin. The cloning vector carries a selectable marker (in this case ampicillin resistance gene), so the cells without a plasmid die while cells containing any plasmids survive
	- to separate cells carrying empty plasmids from the ones carrying the insert, add X-gal to the agar plates 
		- For pBluescript II, the multiple cloning site is inside the gene *lacZ*. If the vector is empty, lacZ stays intact and X-gal is converted to a blue pigment. X-gal remains colourless for the recombinant plasmid 

![[Pasted image 20261120202047.png|549]] ![[Pasted image 20261120210242.png|230]]


**Retrieving the clone from the plasmid** = 
- digest with the restriction enzyme and separate by gel electrophoresis
- cut out the region of the gel corresponding to the molecular weight of the insert and purify the cloned fragment

**DNA libraries** = a genomic library is a collection of DNA clones that theoretically contains copies of every DNA fragment in the whole genome inserted into a suitable vector and placed into storage

**Complimentary DNA (cDNA) library** = stores DNA sequences that have been copied from mRNA transcripts 

# Gene regulation in prokaryotes

![[Pasted image 20261129190400.png]]

*+1* = transcription start site
*-10* and *-35* region = common in prokaryote promoters
- the -10 and -35 sequences is what the sigma factor is binding to in [[module-2-DNA-and-genetic code#Transcription|Transcription]] 

Not all genes are being transcribed at the same time. 
- the binding of regulatory proteins to DNA targets controls transcription, by either inhibiting or enhancing transcription

### Lactose utilization in E.coli - Lac Operan

Lactose induces expression of the genes required for lactose utilization. 

There are three lac genes =
- *Lac Z* = encodes B-galactosidase (lactose $\to$ glucose + galactose)
- *Lac Y* = encodes permease (transports lactose into the cell)
- *Lac A* = encodes a transacetylase that adds an acetyl (CH_3 CO) group to lactose 

When lac Z expression is repressed or reduced, the same effect is often observed for lac Y and lac A. This led to the proposal that the three genes are transcribed as part of the same **polycistronic mRNA** = one mRNA with 2 or more transcribed genes on it

**Operon** = a unit of DNA composed of specific genes, plus a promoter and operator, which act in unison to regulate the response of the structural genes to environmental changes

![[Pasted image 20261202160222.png|637]]![[Pasted image 20261202191729.png|0]]
Note that a mutation in the Z gene will only affect Z, and not Y and A

**Promoter** where RNA polymerase binds to start the transcription
**Operator** where the *lac* repressor binds to block transcription
**Regulatory gene** (*lac I*) =  produces the *lac* repressor protein

When lac repressor (I+) is active, it binds to the operator when there is no lactose to prevent transcription. Lactose complexes with the repressor, so it cannot bind to the operator, allowing transcription.

##### Operator mutants

Wild genes = I+ / P+ / O+ / Z+ / Y+ / A+

**constitutive mutants** = one that result in protein synthesis, irrespective of environmental conditions. It is always on

If the nucleotide sequence is changed in the operator (in mutant operator $O^C$), repressor cannot recognize and bind, and lac enzymes are synthesized constitutively. The gene is *not inducible*

Proteins (including repressors) act in *trans* = they can be transported around the cell
DNA sites (including promoters and operators) act in *cis* 

**Merodiploid** = putting plasmids into E.coli mutated cells
- promoter and operator can only act on the genes associated with it, i.e. the promoter and operator of the chromosome can only act on the genes in the chromosome
- the repressor can act from a distance, and can act on both the plasmid and chromosome

> Plasmid = I+ P+ O+ Z- Y- A-
> Chromosome = I- P+ O+ Z+ Y+ A+

The repressor from the plasmid acting in trans covers all operators. When lactose is absent, both operators are blocked, so no products (Z, Y, A) are made. When lactose is present, the only functional products are made from the chromosome. The cell can metabolize lactose, so the cell is *inducible*.

> Plasmid = I+ P+ O+ Z- Y- A+
> Chromosome = I- P+ O+ Z+ Y- A+

The repressor from the plasmid is acting on all operators. When lactose is absent, no products are made. When lactose is present, Z and A are produced, but there are no functional Y made. Lactose cannot be brought into the cell, so the cell is *not inducible*.

> Plasmid = I+ P+ O^C Z+ Y+ A+
> Chromosome = I+ P+ O+ Z- Y+ A+

The constitutive operator of the plasmid will cause Z, Y, A to be be expressed in the presence or absence of lactose. 

> Plasmid = I+ P- O^C Z+ Y+ A+
> Chromosome = I+ P+ O+ Z- Y+ A+

Nothing can be made from the plasmid, because of the promoter. When lactose is absent, no products are made. When lactose is present, only Y and A are made. Since B-galactosidase is not made, the cell is *not inducible*

# Gene regulation in eukaryotes

Eukaryotes generally do not organize their genes into operons because of the way they carry out translation.

### Control of transcription

1. cis acting elements = **Enhancer** influences transcription of a gene even when reversed or moved from it
2. trans acting elements = **transcription factors** produced by the transcription/translation of other genes bind to the enhancer and promoter controlling the gene

In eukaryotes, three RNA polymerase transcribe different sets of genes

**RNA polymerase II** = protein-encoding (structural) genes are transcribed by RNA polymerase II

**Promoter elements**
- *core promoter* is very close to the gene coding region and contains
	- initiation site where transcription begins (+1)
	- TATA box consisting of roughly seven nucleotides. It sits around -30 region in eukaryotes
- *enhancer* = regulatory site that can be located far away from the core promoter

**Basal factors** are required for binding to the promoter and to maintain a basal level of transcription
- TATA box binding proteins (*TBPs*) bind to the TATA box. They are essential to the initiation of transcription for all class II genes with a TATA box
- TATA box binding associated factors (*TAFs*) bind to the promoter sequentially
- RNA polymerase II then binds to the promoter and transcription begins

**Transcriptional activators** bind to the enhancer sequences and can increase transcription 100-fold or more above the basal level
- one part binds to the DNA and the other interacts with the transcriptional factors 
- *coactivators* integrate signals from activators, and basal factors in response, position RNA polymerase at the start of transcription

**Transcriptional repressors** diminish transcriptional activity
- *competition* = may bind to enhancer element blocking activators to prevent enhancement, or
-  *silencers* = may bind to other specific DNA-encoded sequences to diminish transcription
