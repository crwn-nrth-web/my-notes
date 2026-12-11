---
title: module-4-population-genetics
draft: false
tags:
  - biology
---
changes in populations are found by studying
- *allele frequency* = proportion of all copies of a gene in a population that are of a given allele type
- *genotype frequency* = proportion of individuals in a population that are of a particular genotype
- *phenotype frequency* = proportion of individuals in a population that are of a particular phenotype

## Hardy-Weinberg law

**Hardy-Weinberg law** = defines the relationship between genotype and allele frequencies within a generation from one generation the next

It depends on five assumptions:
1. population includes a very large number of individuals that all have equal access to mating
2. individuals mate at random in the sense that each individual's genotype at the locus of interest does not influence their choice of a mate
3. no new mutations appear in the gene pool
4. there is no migration into or out of the population
5. there are no genotype-dependent differences in the ability to survive to reproductive age and transmit genes to the next generation (natural selection is not occurring)

Populations that satisfy all 5 assumptions are said to be at *Hardy-Weinberg Equilibrium*

**Hardy Weinberg equation** $$p^2 + 2pq + q^2 = 1$$
- $p^2$ = frequency of homozygous dominant
- $2pq$ = frequency of heterozygous 
- $q^2$ = frequency of homozygous recessive

If the observed genotypic proportions are different than expected, then one of the HW assumptions has been violated and the population is not in genetic equilibrium, i.e. it is evolving for that gene

$$\text{computing genotype frequencies} =\frac{\text{individuals possessing the genotype}}{\text{total number of individuals in a sample}}$$
$$\text{computing phenotype frequencies} =\frac{\text{individuals possessing the phenotype}}{\text{total number of individuals in a sample}}$$
**computing allele frequencies**

For N diploid individuals:
$$p = \frac{2AA + Aa}{2N}$$
$$q = \frac{2aa + Aa}{2N}$$

> A population of 410 organisms contains the alleles P and p. In this population, 113 are homozygous dominant (PP), 217 are heterozygous (Pp), and 80 are homozygous recessive (pp). What is the allele frequency of P?

total number of alleles in the population = $410 \times 2 = 820$
Total number of P alleles =
- homozygous $113 \times 2 = 226$
- heterozygous $217$
total P alleles = $226 + 217 = 443$

Frequency of P = $\frac{443}{820} = 0.54$


![[Pasted image 20261208180323.png]]


**mechanisms that can change allele frequencies** =
- *natural selection* = organisms with traits better suited to their environment tend to survive and reproduce more than others, passing those helpful traits to their offspring
- *genetic drift* = mechanism of evolution where the frequency of an allele in a population changes over generations purely by random chance
	- smaller the population size, greater the effects of drift
- gene flow
- mutation

**fitness** = an individual's relative ability to survive and transmit its genes to the next generation. Two basic components:
- viability
- reproductive success

**Natural selection** = process that progressively eliminates individuals whose fitness is low and chooses individuals of high fitness to survive and become the parents of the next generation

Fitness (w) measured by number of offspring:
- 0 = no offspring (or dies)
- 1 = survives and has 1 offspring
- 2 = survives and has 2 offsprings
etc.

![[Pasted image 20261208180933.png|451]] %%iw-row align=center%%

**Relative fitness** (RF) ranges from 0 to 1
![[Pasted image 20261208181119.png|304]]
# Genes and Mutations

**Mutations** are heritable changes in base sequences that modify the information content in the brain
- spontaneous mutations occur at a very low rate
- in multicellular organisms, only mutations in germ cells will be passed along to offspring. Mutations in somatic cells are only passed onto the daughter cells in that individual

**Mutagen** is any physical or chemical agent that raises the frequency of mutation above the spontaneous rate

**Classes of DNA mutation**
1. *substitution*
	- *transition* = switching purine for purine ($A \leftrightarrow G$) or pyrimidine for pyrimidine ($U \leftrightarrow C$)
	- *transversion* = switching purine for pyrimidine, or pyrimidine for purine
2. *deletion*
3. *insertion*
4. *inversion* = when a segment breaks off and reattaches in reverse order
	- half circle (180') rotation of a chromosomal region that can occur following two double strand breaks
	- paracentric inversion = exclude the centromere
	- pericentric inversion = includes the centromere
5. *reciprocal translocation* = part of one chromosome has been replaced with a region from another chromosome

![[Pasted image 20261210234613.png|855]]![[Pasted image 20261210234622.png]]

Deletions or insertions that are not in groups of threes can change the reading frame

**Process of DNA mutation**
1. *Depurination* = removal of a purine base, allowing substitution of another base during replication
2. *Deamination* = (by nitrous oxide) causes transition substitution during replication
	- half of the daughter cells will have this mutation
3. *ionizing radiation* (x-rays and gamma rays) break the DNA backbone, leading to deletions
4. *UV radiation* = creates thymine dimmers, causing a kink in the DNA strand and preventing replication of that strand by DNA polymerase
	- thymine dimers are abnormal bond formation of two adjacent T's within the same strand

**DNA repair mechanism**
- *base excision repair* = repairs altered base pair
	- glycosylase recognizes and removes damaged base
	- AP endonuclease + phosphodiesterase cuts the backbone near the site
	- DNA polymerase replaces the missing nucleotide + ligase seals the nick
- *nucleotide excision repair* = repairs thymine dimers replacing a short stretch of nucleotides, using similar process to base excision repair
- *DNA polymerase proof reading* = repairs nucleotide added during replication, where polymerase detects improper base pairing
- *methyl-directed mismatch repair* = repairs replication errors missed by proof-reading by identifying mismatch and distinguishes newly synthesized strand
### Chromosomal rearrangements

**chromosomal rearrangements** are mutations occurring on a larger scale

**Gene dosage** = the number of times a given gene is present in the genome
- a deletion of an entire gene or even a segment of a gene results in a single does of that gene product in an otherwise diploid individual (who normally would have two doses)

**Duplications** increase the copy number of a particular chromosomal region
- *tandem duplications* lie adjacent to each other, either in the same order or in reverse order
- *non tandem duplications* two or more copies are not adjacent to each other, and may lie far apart on the same chromosome or different chromosomes

![[Pasted image 20261210234236.png|382]] %%iw-row align=center%%

Unequal crossing over between duplication increases or decreases gene copy nmber 

# Cancer Genetics

A few common controls for cell division =
- division only induced by growth factors (*autocrine stimulation*)
- division stopping when cells come into contact with other cells (*contact inhibition*)
- division being controlled by gap junctions
- *apoptosis* (programmed cell death) which is activated by the expression of genes in a cell starved of growth factor or a cell with heavily damaged DNA

**Types of cancer**
- carcinoma = epithelial origin (e.g. skin)
- sarcoma = connective tissue (e.g. bone, cartilage)
- leukemia = blood-forming tissue (e.g. marrow)
- lymphoma = cells of the immune tissue (e.g. B-cells)

**oncogenesis** = formation of a cancer involves normal cells being transformed into cancer cells
- generally speaking, multiple mutations must occur in a cell to make it cancerous
- environmental mutagens can increase the risk of cancer
- since cancer is usually caused by multiple mutation accumulated over time, cancer rates also increase with age

**carcinogenesis** = process by which normal cells transform into cancer cells
- *metastasis* = disruption of local tissue and invasion into distant tissue
- *angiogenesis* = tumors trigger angiogenesis to stimulate growth of blood capillaries in order to support tumor growth and spread

**Tumor suppressor genes** implement a G1-S checkpoint to prevent cells from going into S phase with damaged DNA
- cells become cancerous when both copies of a tumor-suppressor gene are mutated and fail to function
- normally CDK regulated by cyclin D binds to the start checkpoint and commits the cell to proceed to S phase

**p53**
- in mammals, p53 regulates G1 to S checkpoint
- detecting DNA damage, p53 induces the expression of p21 which inactivated CDK and stops movement into S phase
- if the damage cannot be repaired, then p53 concentration increases to a level that will initiate apoptosis
- approximately 50% of all cancers are associated with mutations in p53

**Retinoblastoma (RB)**
- regulates G1 to S checkpoint
- in absence of functional RB, S phase cannot be stopped resulting in uncontrolled cell growth

*Two hit hypothesis* = for a cell to become cancerous, both functional copies of a tumor-suppressed gene must be inactivated in a cell (homozygous recessive)

![[Pasted image 20261211091924.png|455]] %%iw-row align=center%%

