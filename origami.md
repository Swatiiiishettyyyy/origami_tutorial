ORIGAMI: Complete A-to-Z Tutorial
From Biology Fundamentals to Technical Implementation
Version: 1.0
Date: 2024
Author: Comprehensive Tutorial
Table of Contents
Biology Fundamentals
Genetics and Inheritance
Meiosis and Recombination
Genetic Maps and Recombination Rates
Genetic Data Formats
Phased vs. Unphased Data
ORIGAMI's Biological Model
Mathematical Foundations
Technical Implementation - Step 1 (Extract)
Technical Implementation - Step 2 (Gamete)
Technical Implementation - Step 3 (Combine)
Alternative Algorithms
Edge Cases and Boundary Conditions
File Format Internals
Data Structures and Memory Management
Bash Script Deep Dive
Performance Analysis
Quality Control and Validation
Complete Workflow Examples
Troubleshooting Guide
1. Biology Fundamentals
1.1 The Cell and DNA Structure
What is DNA?
DNA (Deoxyribonucleic Acid) is the molecule that stores genetic information in all living organisms. Think of it as a biological instruction manual.
Structure:
Double Helix: Two strands twisted together like a spiral staircase
Nucleotides: Building blocks (A, T, G, C)
Base Pairing: A pairs with T, G pairs with C
Visual Representation:
DNA Double Helix:     A---T    /     \   G---C   A---T  /         \   \ T---A     G---C  \   \   /     /   C---G T---A    \     /     G---C
Chromosomes: DNA Packaging
Definition: Chromosomes are structures that package DNA into manageable units.
Human Chromosomes:
23 pairs (46 total chromosomes)
22 autosomes (pairs 1-22)
1 sex chromosome pair (XX for females, XY for males)
Visual:
Cell  └── Nucleus       └── 23 pairs of chromosomes            ├── Pair 1 (largest, ~249 million base pairs)            ├── Pair 2 (~242 million base pairs)            ├── ...            ├── Pair 22 (smallest, ~51 million base pairs)            └── Pair 23 (X: ~155 million, Y: ~59 million)
Key Concept: Each chromosome pair consists of:
One chromosome from father (paternal)
One chromosome from mother (maternal)
These are called homologous chromosomes
1.2 Genes, Alleles, and Genotypes
Genes
Definition: A gene is a segment of DNA that codes for a specific protein or trait.
Example:
Gene for eye color
Gene for height
Gene for blood type
Alleles
Definition: Alleles are different versions of the same gene.
Example - Eye Color Gene:
Allele B: codes for brown eyes
Allele b: codes for blue eyes
Genotype vs. Phenotype
Genotype: The genetic makeup (which alleles you have)
Examples: BB, Bb, bb
Phenotype: The observable trait (what you actually see)
Examples: Brown eyes, Blue eyes
Relationship:
Genotype → Phenotype   BB    →  Brown eyes   Bb    →  Brown eyes (B is dominant)   bb    →  Blue eyes
1.3 SNPs (Single Nucleotide Polymorphisms)
What is a SNP?
A SNP is a position in DNA where people differ by a single nucleotide (letter).
Example:
Person 1: ...A T G C A T G...Person 2: ...A T G C G T G...              ↑     ↑          Same    Different (SNP!)
Why SNPs Matter:
Mark genetic variation
Used to study inheritance
Help identify disease risk
Used in genetic analysis
SNP Notation
Reference vs. Alternate Alleles:
Reference allele (REF): The common version (e.g., A)
Alternate allele (ALT): The variant version (e.g., G)
Genotype Notation:
0/0 or 0|0: Homozygous reference (AA)
0/1 or 0|1: Heterozygous (AG)
1/1 or 1|1: Homozygous alternate (GG)
Important: The | indicates phased data (we know which copy has which allele), while / indicates unphased data.
1.4 Chromosome Pairs and Homologous Chromosomes
Homologous Chromosomes
Definition: Two chromosomes in a pair that have the same genes but may have different alleles.
Visual Example:
Child's Chromosome Pair 1:┌─────────────────────────┐  ┌─────────────────────────┐│ From Father (Paternal)  │  │ From Mother (Maternal)  ││ Position: 766007        │  │ Position: 766007        ││ Allele: A                │  │ Allele: G               ││                          │  │                          ││ Position: 777232         │  │ Position: 777232         ││ Allele: T                │  │ Allele: C               │└─────────────────────────┘  └─────────────────────────┘
Key Points:
Same genes at same positions
May have different alleles
One inherited from each parent
2. Genetics and Inheritance
2.1 How Children Inherit DNA
Basic Principle
Each parent contributes one chromosome from each pair to their child.
Example:
Father's Chromosome 1 Pair:  Copy A: [A, T, G, C]  Copy B: [A, T, G, G]Mother's Chromosome 1 Pair:  Copy A: [A, C, G, C]  Copy B: [A, T, A, C]Child receives:  One from father (randomly): [A, T, G, C] OR [A, T, G, G]  One from mother (randomly): [A, C, G, C] OR [A, T, A, C]Possible Child Genotypes:  [A|A, T|C, G|G, C|C]  ← Father Copy A + Mother Copy A  [A|A, T|T, G|A, C|C]  ← Father Copy A + Mother Copy B  [A|A, T|C, G|G, G|C]  ← Father Copy B + Mother Copy A  [A|A, T|T, G|A, G|C]  ← Father Copy B + Mother Copy B
Key Concept: The child gets a random combination from each parent's two copies.
2.2 Meiosis: The Process of Creating Gametes
What is Meiosis?
Meiosis is a special type of cell division that produces gametes (sperm or egg cells) with half the number of chromosomes.
Stages of Meiosis:
DNA Replication
Each chromosome duplicates
Now each chromosome has 2 identical copies (sister chromatids)
Pairing
Homologous chromosomes pair up
They align side by side
Recombination (Crossing Over)
Chromosomes exchange segments
Creates new combinations
Cell Division
First division: Separates homologous pairs
Second division: Separates sister chromatids
Result: 4 gametes, each with 23 chromosomes
Visual Representation:
Parent Cell (before meiosis):┌─────────────┐  ┌─────────────┐│ Chromosome  │  │ Chromosome  ││ Copy A      │  │ Copy B      ││ [A,T,G,C]   │  │ [A,T,G,G]   │└─────────────┘  └─────────────┘After Meiosis (gamete):┌─────────────┐│ Gamete      ││ [A,T,G,G]   │ ← Only ONE copy (randomly chosen)└─────────────┘
Key Point: Each gamete contains one chromosome from each pair, but which copy is random.
2.3 Recombination (Crossing Over) - Detailed
What Happens During Recombination?
During meiosis, homologous chromosomes exchange DNA segments. This is called crossing over or recombination.
Visual Step-by-Step:
Step 1: Chromosomes Align
Copy A: [A, A, A, A, A, A]Copy B: [B, B, B, B, B, B]
Step 2: Crossover Occurs (at position 3)
Copy A: [A, A, B, B, B, B]  ← Swapped segmentsCopy B: [B, B, A, A, A, A]  ← Swapped segments
Step 3: Resulting Gamete (one copy chosen)
[A, A, B, B, B, B]  ← Mixed from both copies!
Why Recombination Matters
Creates Genetic Diversity
Each gamete is unique
No two gametes are identical
Breaks Up Linkage
Genes far apart can be inherited independently
Genes close together tend to be inherited together
Evolutionary Advantage
Allows beneficial combinations to arise
Helps remove harmful mutations
Real Example with SNPs
Parent's Chromosome Pair:Copy A: [A, T, G, C, A, T]Copy B: [A, T, G, G, A, C]Crossover at position 4:Copy A becomes: [A, T, G, G, A, C]  ← G and C swapped inCopy B becomes: [A, T, G, C, A, T]  ← C and T swapped inPossible Gamete: [A, T, G, G, A, C]
2.4 Multiple Crossovers
Multiple Crossovers on One Chromosome
A single chromosome can have multiple crossovers during meiosis.
Example:
Chromosome: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]Copy A: [A, A, A, A, A, A, A, A, A, A]Copy B: [B, B, B, B, B, B, B, B, B, B]Crossovers at positions 3 and 7:Segment 1 (1-2):   Copy A → [A, A]Crossover at 3Segment 2 (3-6):   Copy B → [B, B, B, B]Crossover at 7Segment 3 (7-10):  Copy A → [A, A, A, A]Final Gamete: [A, A, B, B, B, B, A, A, A, A]
Key Points:
Each crossover switches which copy you're reading from
More crossovers = more mixing
Crossovers are random but follow biological rules
2.5 Fertilization: Combining Gametes
The Process
When a sperm and egg combine, they create a zygote (fertilized egg) with the full complement of chromosomes.
Process:
Sperm (23 chromosomes) + Egg (23 chromosomes) = Zygote (46 chromosomes)
Example:
Father's Gamete:  [A, T, G, C]Mother's Gamete:  [A, C, G, G]                    ↓Child's Genotype: [A|A, T|C, G|G, C|G]                  └─┘ └─┘ └─┘ └─┘                  SNP1 SNP2 SNP3 SNP4
Notation:
A|A: Homozygous (same from both parents)
T|C: Heterozygous (different alleles)
3. Meiosis and Recombination
3.1 Detailed Meiosis Process
Meiosis I: Reduction Division
Prophase I:
Chromosomes condense
Homologous chromosomes pair up (synapsis)
Crossing over occurs here!
Metaphase I:
Paired chromosomes align at cell center
Random orientation (which side each chromosome goes to)
Anaphase I:
Homologous chromosomes separate
Each cell gets one chromosome from each pair
Telophase I:
Two cells, each with 23 chromosomes (but each chromosome still has 2 copies)
Meiosis II: Separation of Sister Chromatids
Similar to mitosis - separates the two copies of each chromosome.
Result: 4 gametes, each with 23 chromosomes (one copy each)
3.2 Recombination Mechanism - Biological Details
How Crossovers Form
Double-Strand Breaks
Enzymes create breaks in both DNA strands
Happens at specific locations (recombination hotspots)
Strand Invasion
One broken end invades the other chromosome
Forms a structure called a "Holliday junction"
Branch Migration
The junction moves along the chromosome
Exchanges DNA segments
Resolution
The junction is cut and repaired
Results in crossover or non-crossover
Visual:
Before:Chromosome A: [A, A, A, A, A, A]Chromosome B: [B, B, B, B, B, B]Double-strand break occurs:Chromosome A: [A, A, |, A, A, A]  ← BreakChromosome B: [B, B, B, B, B, B]Strand invasion and exchange:Chromosome A: [A, A, B, B, B, B]Chromosome B: [B, B, A, A, A, A]
3.3 Obligate Crossover
What is Obligate Crossover?
Definition: At least one crossover must occur per chromosome pair during meiosis.
Biological Reason:
Ensures proper chromosome segregation
Prevents chromosomes from getting stuck together
Required for accurate cell division
Implication for ORIGAMI:
The simulation should ensure at least one crossover per chromosome
This is handled by the interference model
3.4 Recombination Hotspots and Coldspots
Hotspots
Definition: Regions with high recombination rates.
Characteristics:
More crossovers occur here
Often near gene promoters
Can be 10-100x more active than average
Example:
Position: 1,000,000 - 2,000,000 bpAverage rate: 1 cM per MbHotspot rate: 10 cM per Mb  ← 10x higher!
Coldspots
Definition: Regions with low recombination rates.
Characteristics:
Few crossovers occur here
Often in heterochromatin (densely packed DNA)
Can be near centromeres
Example:
Position: 50,000,000 - 51,000,000 bpAverage rate: 1 cM per MbColdspot rate: 0.1 cM per Mb  ← 10x lower!
4. Genetic Maps and Recombination Rates
4.1 Physical vs. Genetic Distance
Physical Distance
Definition: Actual DNA length measured in base pairs (bp).
Units:
bp: Base pairs
kb: Kilobases (1,000 bp)
Mb: Megabases (1,000,000 bp)
Example:
Position 1: 1,000,000 bpPosition 2: 2,000,000 bpPhysical distance: 1,000,000 bp = 1 Mb
Genetic Distance
Definition: Recombination probability measured in centiMorgans (cM).
Units:
cM: CentiMorgans
1 cM ≈ 1% chance of crossover
Relationship:
1 cM ≈ 1 million bp (on average, but varies!)
This is an approximation - actual relationship varies by region
Example:
Physical Distance:  0 bp    1,000,000 bp    2,000,000 bpGenetic Distance:  0 cM    1.5 cM          2.8 cM                    ↑       ↑               ↑                    Start   Hotspot         Normal
Why Different?
Recombination is not uniform
Some regions recombine more (hotspots)
Some regions recombine less (coldspots)
Physical distance is constant, genetic distance varies
4.2 Genetic Maps
What is a Genetic Map?
A genetic map is a table that shows the relationship between physical positions (bp) and genetic distances (cM).
Format:
Position (BP)    Genetic Distance (cM)1000000          0.02000000          1.53000000          2.84000000          3.0    ← Coldspot (only 0.2 cM in 1 Mb)5000000          4.5    ← Hotspot (1.5 cM in 1 Mb)
How Genetic Maps are Created
Family Studies
Track recombination in families
Observe which alleles are inherited together
Calculate recombination frequencies
Population Studies
Analyze linkage disequilibrium
Use statistical methods
Combine data from many individuals
Modern Methods
High-throughput sequencing
Large population samples
Computational analysis
ORIGAMI Uses:
Sex-specific genetic maps
Based on large population studies
Separate maps for males and females
4.3 Sex Differences in Recombination
Female Recombination
Characteristics:
More crossovers: Average ~40 per meiosis
Higher rates: Especially in telomeric regions
More uniform distribution
Example:
Chromosome 1 (female):Total length: ~280 cMAverage: ~40 crossovers per meiosis
Male Recombination
Characteristics:
Fewer crossovers: Average ~27 per meiosis
Lower rates: Especially in telomeric regions
More concentrated near ends
Example:
Chromosome 1 (male):Total length: ~250 cMAverage: ~27 crossovers per meiosis
Why Different?
Biological Reasons:
Different selection pressures
Different chromosome structures
Evolutionary adaptations
Implication for ORIGAMI:
Uses separate genetic maps for fathers and mothers
Father gametes have fewer crossovers
Mother gametes have more crossovers
4.4 Recombination Interference
What is Interference?
Definition: The phenomenon where one crossover reduces the probability of nearby crossovers.
Biological Reason:
Ensures proper chromosome segregation
Prevents too many crossovers in small regions
Maintains chromosome structure
Types of Interference
Positive Interference
One crossover reduces nearby crossovers
Most common in biology
ORIGAMI models this
Negative Interference
One crossover increases nearby crossovers
Rare in biology
Not modeled by ORIGAMI
No Interference
Crossovers are independent
Follows Poisson distribution
Not biologically realistic
Mathematical Model: Gamma Model
ORIGAMI uses the gamma model to simulate interference.
Parameters:
m: Interference parameter
m = 1: No interference (Poisson)
m = 3: Moderate interference (default, biologically realistic)
m > 3: Strong interference
Effect:
Without Interference (m=1):Crossovers might cluster: [1000, 1050, 1100, 2000]                          ↑ Too close together!With Interference (m=3):Crossovers spread out: [1000, 2000, 3000, 4000]                       ↑ More realistic
Mathematical Details:
Uses gamma distribution with shape parameter m
Controls spacing between crossovers
Implemented in simcross::sim_crossovers()
5. Genetic Data Formats
5.1 VCF (Variant Call Format)
What is VCF?
VCF is a text-based format for storing genetic variant information.
VCF File Structure
Header Lines (start with ##):
##fileformat=VCFv4.3##contig=<ID=1,length=249250621>##FORMAT=<ID=GT,Number=1,Type=String,Description="Genotype">
Column Header:
#CHROM  POS      ID          REF  ALT  QUAL  FILTER  INFO  FORMAT  SAMPLE1
Data Lines:
1       766007   rs61768174  A    G    .      .       .     GT:GP   0|1:0.9,0.1,0.0
VCF Fields Explained
CHROM: Chromosome number (1-22, X, Y)
POS: Position in base pairs
ID: Variant identifier (e.g., rs61768174)
REF: Reference allele
ALT: Alternate allele
QUAL: Quality score
FILTER: Filter status
INFO: Additional information
FORMAT: Format of sample data
SAMPLE: Sample-specific data
Genotype Format
Phased (|):
0|1  ← Copy 0 has allele 0, Copy 1 has allele 1
Unphased (/):
0/1  ← Has both alleles, but don't know which copy
Homozygous:
0|0  or  0/0  ← Both copies have allele 01|1  or  1/1  ← Both copies have allele 1
5.2 BCF (Binary VCF)
What is BCF?
BCF is the binary (compressed) version of VCF.
Advantages:
Smaller file size: 5-10x smaller than VCF
Faster reading: Binary format is faster
Indexed: Can quickly access specific regions
Conversion:
VCF (text) → BCF (binary, compressed)
Tools:
bcftools view: Convert VCF to BCF
bcftools query: Extract data from BCF
5.3 PLINK Format
What is PLINK?
PLINK is both a software tool and a file format for genetic analysis.
PLINK File Types
Text Format:
.ped: Sample information + genotypes
.map: SNP information
Binary Format:
.bed: Binary genotypes
.bim: SNP information (text)
.fam: Sample information (text)
PED File Format
Structure:
FamilyID  IndividualID  FatherID  MotherID  Sex  Phenotype  SNP1  SNP2  SNP3 ...11002     11002_1       0         0         1    0          A A   T C   G G
Fields:
FamilyID: Family identifier
IndividualID: Individual identifier
FatherID: Father's ID (0 if unknown)
MotherID: Mother's ID (0 if unknown)
Sex: 1=male, 2=female, 0=unknown
Phenotype: Phenotype value (0 if missing)
SNPs: Genotypes (space-separated, two alleles per SNP)
MAP File Format
Structure:
Chromosome  SNP_ID       Genetic_Dist  Physical_Pos1           rs61768174   0.0           7660071           rs112618790  0.15          777232
Fields:
Chromosome: Chromosome number
SNP_ID: SNP identifier
Genetic_Dist: Genetic distance (cM)
Physical_Pos: Physical position (bp)
PLINK Binary Format
.bed File:
Binary format for genotypes
2 bits per genotype:
00 = homozygous reference (0/0)
01 = missing
10 = heterozygous (0/1)
11 = homozygous alternate (1/1)
Very space-efficient
.bim File:
Text file with SNP information
Same format as .map but with additional fields
.fam File:
Text file with sample information
Similar to first 6 columns of .ped
6. Phased vs. Unphased Data
6.1 What is Phasing?
Definition
Phasing is the process of determining which alleles are on the same chromosome copy (haplotype).
Visual Explanation
Unphased:
┌─────────┐  ┌─────────┐│ Copy ?  │  │ Copy ?  ││   0     │  │   1     │  ← Don't know which is which└─────────┘  └─────────┘
Phased:
┌─────────┐  ┌─────────┐│ Copy 0  │  │ Copy 1  ││   0     │  │   1     │  ← Know exactly!└─────────┘  └─────────┘
6.2 Why ORIGAMI Needs Phased Data
The Problem with Unphased Data
If data is unphased, we don't know which alleles are on the same chromosome copy.
Example:
SNP1: 0/1  (unknown which copy)SNP2: 1/0  (unknown which copy)Can't simulate recombination correctly!
The Solution: Phased Data
With phased data, we know exactly which alleles are together.
Example:
SNP1: 0|1  (Copy 0 = 0, Copy 1 = 1)SNP2: 1|0  (Copy 0 = 1, Copy 1 = 0)Now we can simulate recombination!
6.3 How Phasing is Done
Methods
Family-Based Phasing
Use parent-child trios
Track inheritance patterns
Most accurate method
Population-Based Phasing
Use linkage patterns in populations
Statistical methods
Less accurate but works without families
Long-Read Sequencing
Read long DNA segments
Directly observe phase
Newer technology
ORIGAMI Assumption
ORIGAMI assumes input VCF/BCF files are already phased.
7. ORIGAMI's Biological Model
7.1 What ORIGAMI Simulates
Goal
ORIGAMI simulates the process of meiosis to create gametes from parental genotypes, then combines gametes to create child genotypes.
Process Overview
Input: Phased parental genotypes
Simulate Meiosis: Create gametes with recombination
Combine Gametes: Create child genotypes
Output: PLINK format files
7.2 The Meiosis Simulation Model
Step-by-Step Process
Step 1: Load Parental Data
Input: Parent's phased genotypesFormat: Position | Copy 0 | Copy 1        766007   |   0    |   1        777232   |   1    |   0
Step 2: Simulate Crossovers
Using genetic map:- Calculate total genetic length (cM)- Simulate crossover positions (with interference)- Convert cM to physical positions (BP)
Step 3: Segment Swapping
Between crossovers:- Copy segments from alternating chromosome copies- Switch at each crossover position
Step 4: Output Gamete
Result: One gamete with mixed segments
7.3 Recombination Interference in ORIGAMI
Model Used
ORIGAMI uses the gamma model with parameter m=3 (default).
Implementation
Uses simcross::sim_crossovers() function
Input: total genetic length (cM), interference parameter (m)
Output: crossover positions (in cM)
Example:
# Simulate crossovers on chromosome with 150 cM total lengthcrossovers <- sim_crossovers(150, m = 3)# Result: [25.3, 67.8, 112.4] cM
7.4 Sex-Specific Simulation
Process
Father: Uses male genetic map (fewer crossovers)
Mother: Uses female genetic map (more crossovers)
Result
Father gametes: fewer crossovers
Mother gametes: more crossovers
Biologically realistic
8. Mathematical Foundations
8.1 Probability Theory for Recombination
Basic Probability
Probability of Crossover:
1 cM = 1% chance of crossover
10 cM = 10% chance of crossover
100 cM = 100% chance (at least one crossover)
Expected Number of Crossovers
For a chromosome of length L cM:
Expected crossovers = L
Example:
Chromosome 1: ~280 cM (female)Expected crossovers: ~2.8But actual number varies!
8.2 Poisson Process (No Interference)
Definition
If crossovers were independent (no interference), they would follow a Poisson process.
Poisson Distribution
Probability of k crossovers:
P(k) = (λ^k * e^(-λ)) / k!Where:- λ = expected number (L cM)- k = actual number- e = Euler's number (~2.718)
Example:
L = 100 cMExpected: 1 crossoverP(0 crossovers) = (1^0 * e^(-1)) / 0! = 0.368P(1 crossover)  = (1^1 * e^(-1)) / 1! = 0.368P(2 crossovers) = (1^2 * e^(-1)) / 2! = 0.184
Problem: This doesn't account for interference!
8.3 Gamma Model (With Interference)
Definition
The gamma model uses a gamma distribution to model the spacing between crossovers.
Gamma Distribution
Probability density function:
f(x) = (β^α * x^(α-1) * e^(-βx)) / Γ(α)Where:- α = shape parameter (m in ORIGAMI)- β = rate parameter- Γ = gamma function
Interference Parameter (m)
m = 1: No interference (Poisson)
m = 3: Moderate interference (ORIGAMI default)
m > 3: Strong interference
Effect on Crossover Spacing
m = 1 (No interference):
Spacing can be very small:[100, 105, 110, 200, 205, 210]
m = 3 (Moderate interference):
Spacing is more spread out:[100, 200, 300, 400, 500]
m = 10 (Strong interference):
Spacing is very spread out:[100, 300, 500, 700, 900]
8.4 How simcross::sim_crossovers() Works
Algorithm (Simplified)
Calculate expected number:
   λ = L (genetic length in cM)
Generate crossover positions:
Use gamma distribution for spacing
Apply interference parameter (m)
Ensure at least one crossover (obligate crossover)
Return positions:
   [pos1, pos2, pos3, ...] in cM
Implementation Details
The actual implementation in the simcross package:
Uses rejection sampling
Ensures biological constraints
Handles edge cases
9. Technical Implementation - Step 1 (Extract)
9.1 Overview
Purpose
Extract relevant SNPs from VCF/BCF files, prepare genetic maps, and create reference files.
Input Files
VCF/BCF files (one per chromosome)
SNP list file
Genetic map files (male and female)
Reference map file
Output Files
Filtered BCF files
Processed genetic maps (est files)
Reference files
9.2 SNP List Processing
Code Location
ORIGAMI.sh lines 66-73
Process
# For each chromosome (1-22):for i in {1..22}; do    # 1. Extract all SNP positions from VCF/BCF    bcftools query -f '%CHROM\t%POS\n' chr$i.bcf.gz        # 2. Find SNPs that exist in BOTH:    #    - Your VCF file AND    #    - Your SNP list file    sort vcf_snps.txt snplist.txt | uniq -ddone
Why This Step?
VCF files may contain millions of SNPs
You only need specific SNPs
Reduces file size and computation time
Example
VCF file has:     [SNP1, SNP2, SNP3, SNP4, SNP5, ...]Your list has:    [SNP2, SNP3, SNP5]Result:           [SNP2, SNP3, SNP5]  ← Only these!
9.3 BCF File Extraction
Code Location
ORIGAMI.sh lines 78-82
Command
bcftools view -T SNP_list.txt input.bcf.gz -Ob -o output.bcf.gz
Parameters
-T: Extract only SNPs in the list
-Ob: Output binary BCF format
Creates one filtered file per chromosome
Result
Smaller, faster files
Only SNPs of interest
Ready for next steps
9.4 Genetic Map Processing (est.R)
Code Location
ORIGAMI/R/est.R
Function Purpose
Filter genetic map to match your SNPs.
Process (Line by Line)
Line 13: Read SNP list
snps = data.table::fread(snp_path, header = F)# Format: V1 = chromosome, V2 = position
Line 14: Read full genetic map
map2 = data.table::fread(estfile)# Format: pos = position, cM = genetic distance
Line 15: Sort SNPs by chromosome
snps = data.table::setorder(snps, "V1")
Lines 16-21: Handle "chr" prefix
if(length(unlist(strsplit(as.character(snps$V1[1]),"chr")))==2){    # If chromosome has "chr" prefix (e.g., "chr1")    map2_po = map2$pos[which(map2$pos>=min(snps$V2[which(snps$V1==paste0("chr",chr))]) &                               map2$pos<=max(snps$V2[which(snps$V1==paste0("chr",chr))]))]    map2_cm = map2$cM[which(map2$pos>=min(snps$V2[which(snps$V1==paste0("chr",chr))]) &                               map2$pos<=max(snps$V2[which(snps$V1==paste0("chr",chr))]))]    chr_li = rep(paste0("chr",chr),length(map2_po))    map2_newd = data.frame(chr = chr_li,po=map2_po,cm = map2_cm)    data.table::fwrite(map2_newd,outpath,quote = F, row.names = F,col.names=F,sep="\t")}
Lines 23-27: Handle numeric chromosome
else{    # If chromosome is just a number (e.g., "1")    map2_po = map2$pos[which(map2$pos>=min(snps$V2[which(snps$V1==chr)]) &                              map2$pos<=max(snps$V2[which(snps$V1==chr)]))]    map2_cm = map2$cM[which(map2$pos>=min(snps$V2[which(snps$V1==chr)]) &                              map2$pos<=max(snps$V2[which(snps$V1==chr)]))]    chr_li = rep(chr,length(map2_po))    map2_newd = data.frame(chr = chr_li,po=map2_po,cm = map2_cm)    data.table::fwrite(map2_newd,outpath,quote = F, row.names = F,col.names=F,sep="\t")}
What This Does
Finds minimum and maximum SNP positions for the chromosome
Extracts genetic map entries in that range
Saves filtered map with position (BP) and cM values
Example
Input (Full genetic map):
BP      cM1000    0.02000    0.001...766007  0.0777232  0.15901559  0.28...5000000 150.0
Output (Filtered map):
BP      cM766007  0.0777232  0.15901559  0.28914852  0.42
9.5 Reference File Creation
Code Location
ORIGAMI.sh lines 99-102
Command
bcftools query -f '%CHROM %ID %POS %REF %ALT\n' file.bcf.gz
Output Format
CHROM  SNP_ID      POS      REF  ALT1      rs61768174  766007   A    G1      rs112618790 777232   T    C
Purpose
Maps positions to SNP names
Stores reference and alternate alleles
Used later to convert 0/1 codes to actual alleles
9.6 Map File Creation (make_map.R)
Code Location
ORIGAMI/R/make_map.R
Function Purpose
Generate PLINK map files that map BP to rsid.
Process (Line by Line)
Line 15: Read reference file (SNP names)
data0 = data.table::fread(rs_file, header=T)# Format: CHR, SNP, BP columns
Line 16: Read ref file (from BCF)
ref = data.table::fread(ref_file, header=F)# Format: CHROM, ID, POS, REF, ALT
Line 21: Select columns for MAP format
data0 = data0[,c("CHR","SNP","SNP","BP")]# PLINK map format: CHR, SNP, Genetic_Dist, BP# Note: SNP appears twice (second is placeholder for genetic distance)
Lines 24-26: Filter by chromosome
data0 = data0[which(data0[,c("CHR")]==as.numeric(chr)|                    data0[,c("CHR")]==paste0("chr",as.numeric(chr))),]data0[,c("CHR")]=as.numeric(chr)
Line 29: Match order to ref file
data0 = data0[match(ref$V3,data0$BP),]# Ensures SNP order matches genotype order
Line 30: Write output
data.table::fwrite(data0,file=output_path,sep = "\t",row.names=FALSE,col.names=FALSE,quote =F)
Output Format
1  rs61768174  rs61768174  7660071  rs112618790 rs112618790 777232
10. Technical Implementation - Step 2 (Gamete)
10.1 Overview
Purpose
Simulate meiosis for each parent to generate multiple gametes.
Input
Parent IDs (father, mother)
Number of siblings to simulate
Processed genetic maps
Output
Gamete files (one per parent, per chromosome)
10.2 Parental Genotype Extraction
Code Location
ORIGAMI.sh lines 125-128
Command
bcftools view -s $fatherID file.bcf.gz | \    bcftools query -f '[%POS\t%GT\n]'
Output Format
POS      GT766007   0|1    ← Phased genotype777232   1|0901559   0|0
What 0|1 Means
Left of | = one chromosome copy (e.g., paternal)
Right of | = other copy (e.g., maternal)
Phased data required!
10.3 Data Preparation in R
Code Location
ORIGAMI/R/meiosis.R lines 17-19
Process
Line 17: Read parent's genotype file
data = data.table::fread(ind_data, sep = "\t")# Format: V1 = position, V2 = genotype (e.g., "0|1")
Line 19: Separate phased genotype
data = tidyr::separate(data, col = V2, into = c("V2", "V3"), sep = "\\|")# Now: V1 = position, V2 = copy 0, V3 = copy 1
Transformation Example
Before:
POS      GT766007   0|1777232   1|0
After:
POS      V2 (copy 0)  V3 (copy 1)766007   0            1777232   1            0
10.4 Crossover Simulation
Code Location
ORIGAMI/R/meiosis.R line 28
Process
pos <- simcross::sim_crossovers(    map$cM[nrow(map)],  # Total genetic length    m = interference_number  # Interference parameter (default 3))
What This Does
Gets total genetic length from map
Calls sim_crossovers() with interference
Returns crossover positions in cM
Example
Total genetic length: 150 cMInterference: m = 3Simulated crossovers: [25.3, 67.8, 112.4] cM
10.5 Converting cM to Physical Positions
Code Location
ORIGAMI/R/meiosis.R lines 30-44
Process (Line by Line)
Line 31: Check if crossovers exist
if(length(pos) != 0){
Lines 32-42: Convert each crossover
for (i in 1:length(pos)){    # Check if crossover is within map bounds    if(pos[i] >= map2$V3[nrow(map2)]){        pos[i] = NA  # Out of bounds (too high)    }else if(pos[i] < map2$V3[1]){        pos[i] = NA  # Out of bounds (too low)    }else{        # Find which SNP position corresponds to this cM value        x = which.max(map2$V3 > pos[i])        pos[i] = map2$V2[x]  # Replace cM with physical position (BP)    }}
Line 44: Remove invalid positions
pos <- pos[!is.na(pos)]
Example
Input (cM):
[1.2, 3.5, 7.8]
Genetic map:
BP      cM766007  0.0777232  0.15901559  0.28914852  0.42920733  0.65936487  1.01053385 1.2  ← Crossover 1.2 cM maps here1067143 1.51097335 2.81109104 3.5  ← Crossover 3.5 cM maps here
Output (BP):
[1053385, 1109104, ...]
10.6 Segment Swapping - Core Algorithm
Code Location
ORIGAMI/R/meiosis.R lines 47-66
This is the Heart of ORIGAMI!
Step-by-Step Process
Line 47: Add start and end positions
pos <- c(data$V1[1], pos, (data$V1[nrow(data)] + 1))# Example: [766007, 1053385, 1109104, 1109105]
Line 51: Randomly choose starting haplotype
curhap = sample(0:1, 1)  # e.g., starts with copy 0
Line 55: Create list for segments
gamete = vector("list", (length(pos)-1))# One list element per segment
Lines 58-66: Copy segments with switching
for (i in 2:length(pos)) {    if (curhap == 0) {        # Copy from chromosome copy 0 (V2)        gamete[[i-1]] <- as.list(data[(data$V1 >= pos[i-1]) &                                       (data$V1 < pos[i]), 2])    } else {        # Copy from chromosome copy 1 (V3)        gamete[[i-1]] <- as.list(data[(data$V1 >= pos[i-1]) &                                       (data$V1 < pos[i]), 3])    }        # Switch to other copy at crossover    curhap = 1 - curhap}
Line 67: Combine segments
g <- unlist(gamete, recursive = T)return(g)
Visual Example
Parent's two chromosome copies:Copy 0 (V2): [A, A, A, A, A, A, A, A, A, A]Copy 1 (V3): [B, B, B, B, B, B, B, B, B, B]SNP positions:     [1,    2,    3,    4,    5,    6,    7,    8,    9,   10]Crossover at:      [1,    -,    -,    4,    -,    -,    7,    -,    -,   10]Starting with copy 0:Segment 1 (pos 1-3):   Copy 0 → [A, A, A]Crossover at 4 → SWITCHSegment 2 (pos 4-6):   Copy 1 → [B, B, B]Crossover at 7 → SWITCHSegment 3 (pos 7-9):   Copy 0 → [A, A, A]Crossover at 10 → SWITCHSegment 4 (pos 10):    Copy 1 → [B]Final gamete: [A, A, A, B, B, B, A, A, A, B]              └─copy0─┘ └─copy1─┘ └─copy0─┘ └copy1┘
This is segment swapping!
10.7 Generating Multiple Gametes
Code Location
ORIGAMI/R/meiosis.R line 71
Process
G = replicate(num_sibling, meiosis2(), simplify = FALSE)
What This Does
Calls meiosis2() function num_sibling times
Each call is independent (new random crossovers)
Returns list of gametes
Example (5 siblings)
Gamete 1: [A, A, A, B, B, B, A, A, A, B]  ← Crossovers at 4, 7Gamete 2: [B, B, A, A, A, B, B, B, A, A]  ← Crossovers at 3, 6, 9Gamete 3: [A, B, B, B, A, A, A, B, B, B]  ← Crossovers at 2, 5, 8Gamete 4: [A, A, A, A, A, B, B, B, B, B]  ← Crossover at 6Gamete 5: [B, B, B, A, A, A, A, A, A, A]  ← Crossover at 4
10.8 Writing Gamete Files
Code Location
ORIGAMI/R/meiosis.R line 73
Process
data.table::fwrite(G, output_path, sep = "\t",                    row.names=FALSE, col.names=FALSE, quote=F)
Output Format
Each column = one gamete, each row = one SNP position.
Gamete1  Gamete2  Gamete3  Gamete4  Gamete50         1        0        0        11         0        1        1        00         1        1        0        1...
11. Technical Implementation - Step 3 (Combine)
11.1 Overview
Purpose
Combine father and mother gametes to create child genotypes, then convert to PLINK format.
Input
Father gamete files
Mother gamete files
Reference files
Output
PLINK binary files (.bed, .bim, .fam)
11.2 Combining Gametes (Combine_gametes.R)
Code Location
ORIGAMI/R/Combine_gametes.R
Process (Line by Line)
Lines 15-16: Read gamete files
f_gamete = data.table::fread(father_path, header = F)m_gamete = data.table::fread(mother_path, header = F)# Each column = one gamete
Lines 19-21: Read reference file
allele = data.table::fread(ref_path, header = F)ref = unlist(allele$V4)  # Reference allelesalt = unlist(allele$V5)  # Alternate alleles
Lines 23-35: For each child (column)
for(i in 1:ncol(f_gamete)){    # Convert 0/1 to actual alleles    f_gamete[[i]][f_gamete[[i]]==0] = ref[f_gamete[[i]]==0]    f_gamete[[i]][f_gamete[[i]]==1] = alt[f_gamete[[i]]==1]    m_gamete[[i]][m_gamete[[i]]==0] = ref[m_gamete[[i]]==0]    m_gamete[[i]][m_gamete[[i]]==1] = alt[m_gamete[[i]]==1]        # Combine: child gets one from father + one from mother    temp = paste(f_gamete[[i]], m_gamete[[i]])        # Write to file    write(temp, file=out_path, sep = "\t", append=T, ncolumns = length(temp))}
Example
Reference file:
Position  REF  ALT766007    A    G777232    T    C
Father gamete (0/1):
[0,    1,    0,    1]
Mother gamete (0/1):
[1,    0,    1,    0]
Convert to alleles:
Father:  [A,    G,    A,    G]Mother:  [G,    T,    G,    T]
Child genotype:
[A G,  G T,  A G,  G T]└─┘   └─┘   └─┘   └─┘SNP1  SNP2  SNP3  SNP4
11.3 Creating PLINK Files
Code Location
ORIGAMI.sh lines 175-199
Step 1: Generate Pedigree (gen_ped.R)
Code Location: ORIGAMI/R/gen_ped.R
Process:
# Read family ID listdata1 <- utils::read.table(familyID, header=F)famID <- unlist(data1)# Create individual IDsindiID <- rep(1:num_sibling, times=length(famID))familyID <- rep(famID, each=as.numeric(num_sibling))individualID <- paste(familyID, indiID, sep="_")# Write outputdata_fin <- data.frame(familyID, individualID)utils::write.table(data_fin, output_path, ...)
Example:
Family 11002 with 5 siblings:familyID:    [11002, 11002, 11002, 11002, 11002]individualID: [11002_1, 11002_2, 11002_3, 11002_4, 11002_5]
Step 2: Combine Pedigree + Genotypes
Code Location: ORIGAMI.sh line 180
paste ped_file.txt genotype_file.txt > final.ped
Step 3: Convert to Binary
Code Location: ORIGAMI.sh line 188
plink --ped file.ped --map file.map --make-bed --out output
11.4 Merging Chromosomes
Code Location
ORIGAMI.sh lines 192-199
Process
Step 1: Create merge list
for i in {2..22}; do    echo "./cohort/bfile_chr/${cohort}_${i}.bed\t./cohort/bfile_chr/${cohort}_${i}.bim\t./cohort/bfile_chr/${cohort}_${i}.fam" >> merge_list.txtdone
Step 2: Merge all chromosomes
plink --bfile chr1 --merge-list merge_list.txt --make-bed --out final_output
Result
Single PLINK file set with all 22 chromosomes merged.
12. Alternative Algorithms
12.1 meiosis_local.R
What is Different?
meiosis_local.R uses a quantile-based approach instead of simulating crossovers for the entire chromosome at once.
Code Location
ORIGAMI/R/meiosis_local.R lines 24-37
Process
Lines 26-30: Divide chromosome into quantiles
quantile0 = quantile(map$pos)quan0 = c()for(i in 1:length(quantile0)){    quan0 = rbind(quan0, map[which.min(abs(map$pos-quantile0[i])),])}
Line 31: Calculate genetic distance per segment
quan0$cM_new = c(quan0$cM[-1]-quan0$
Lines 33-37: Simulate crossovers per segment
pos = c()for(j in 1:nrow(quan0)){    temp = simcross::sim_crossovers(quan0$cM_new[j], m=3)    if(length(temp) != 0)        pos = c(pos, temp + quan0$cM[j])}
Why This Approach?
More local control: Can handle regions with very different recombination rates
Better for large chromosomes: May be more efficient
Alternative method: Different way to achieve same goal
When to Use?
If standard method has issues
For very large chromosomes
For research/comparison purposes
13. Edge Cases and Boundary Conditions
13.1 No Crossovers
What Happens?
If no crossovers occur, the gamete is just one of the two parental copies.
Code Handling
ORIGAMI/R/meiosis.R line 31:
if(length(pos) != 0){    # Process crossovers}
If length(pos) == 0, no crossovers, gamete is one complete copy.
Biological Reality
Rare but possible for very short chromosomes
Obligate crossover usually ensures at least one
13.2 Crossover at Chromosome End
What Happens?
Crossover positions are checked against map bounds.
Code Handling
ORIGAMI/R/meiosis.R lines 33-36:
if(pos[i] >= map2$V3[nrow(map2)]){    pos[i] = NA  # Too high}else if(pos[i] < map2$V3[1]){    pos[i] = NA  # Too low}
Result
Invalid crossovers are removed, ensuring all crossovers are within valid range.
13.3 Starting Haplotype Randomness
What Happens?
Each gamete randomly starts with copy 0 or copy 1.
Code
ORIGAMI/R/meiosis.R line 51:
curhap = sample(0:1, 1)
Biological Reality
In real meiosis, starting copy is random
This matches biological process
13.4 Missing Data
What Happens?
If a SNP is missing in parent data, it will be missing in gamete.
Handling
ORIGAMI doesn't explicitly handle missing data
Input data should be complete
Missing data would propagate through simulation
14. File Format Internals
14.1 BCF Binary Format
Structure
BCF is a compressed binary format based on HTSlib.
Key Components
Header: Metadata about samples and variants
Records: Binary-encoded variant data
Compression: Uses bgzip compression
Advantages
Space efficient: 5-10x smaller than VCF
Fast access: Can index and query specific regions
Standard format: Compatible with many tools
14.2 PLINK Binary Format
.bed File Structure
Header:
3 bytes: 0x6C, 0x1B, 0x01 (magic numbers)
Genotype Data:
2 bits per genotype:
00 = homozygous reference (0/0)
01 = missing
10 = heterozygous (0/1)
11 = homozygous alternate (1/1)
Storage:
Packed into bytes (4 genotypes per byte)
Row-major order (samples in rows, SNPs in columns)
Example
Genotypes: [0/0, 0/1, 1/1, 0/0]Binary:    [00,  10,  11,  00]Byte:      0x2C (binary: 00101100)
.bim File
Text file with SNP information:
Chromosome  SNP_ID  Genetic_Dist  Physical_Pos  Allele1  Allele2
.fam File
Text file with sample information:
FamilyID  IndividualID  FatherID  MotherID  Sex  Phenotype
15. Data Structures and Memory Management
15.1 R Data Structures Used
data.table
Purpose: Fast data reading/writing
Used in: All file I/O operations
Advantages: Memory efficient, fast
Lists
Purpose: Store gamete segments
Used in: meiosis.R line 55
Structure: List of lists, then unlisted
Vectors
Purpose: Store positions, alleles
Used in: Throughout code
Advantages: Fast, memory efficient
15.2 Memory Considerations
Chromosome Processing
Processes one chromosome at a time
Reduces memory usage
Allows processing large datasets
Gamete Generation
Generates gametes one at a time
Doesn't store all in memory simultaneously
Writes to file immediately
File I/O
Uses streaming where possible
Avoids loading entire files into memory
Efficient for large datasets
16. Bash Script Deep Dive
16.1 Command-Line Argument Parsing
Code Location
ORIGAMI.sh lines 3-51
Process
Uses getopts to parse command-line arguments:
while getopts "s:l:p:m:f:n:c:b:e:t:h:i:r:k:o:d:" ARGSdo    case $ARGS in        s ) step=$OPTARG ;;        l ) snplist=$OPTARG ;;        p ) fatherID=$OPTARG ;;        # ... etc    esacdone
Arguments
-s: Step (extract, gamete, combine)
-l: SNP list file
-p: Father ID
-m: Mother ID
-f: BCF/VCF file pattern
-n: Number of siblings
-c: Cohort name
-b: bcftools path
-e: Male genetic map
-t: Female genetic map
-h: R library path
-i: Family ID
-r: Reference map file
-k: PLINK path
-o: Output file name
-d: Directory
16.2 File Path Manipulation
Chromosome Substitution
Code Location: ORIGAMI.sh line 67
file1=$(echo $file | sed "s/\#/$i/")
Purpose: Replace # with chromosome number in file paths.
Example:
Input:  bcf/chr#.bcf.gzOutput: bcf/chr1.bcf.gz, bcf/chr2.bcf.gz, ...
16.3 Directory Structure Creation
Code Location
Throughout ORIGAMI.sh
Directories Created
${cohort}/vcf_snp/ - SNP positions from VCF
${cohort}/vcf_uniq_snp/ - Unique SNP positions
${cohort}/snps_new/ - Filtered SNP lists
${cohort}/bcf_new/ - Filtered BCF files
${cohort}/est/ - Processed genetic maps
${cohort}/others/ - Reference files
${cohort}/map/ - PLINK map files
${cohort}/father_bcf/ - Father genotypes
${cohort}/mother_bcf/ - Mother genotypes
${cohort}/gamete/father/ - Father gametes
${cohort}/gamete/mother/ - Mother gametes
${cohort}/combine/ - Combined genotypes
${cohort}/ped/ - PLINK ped files
${cohort}/bfile_chr/ - Per-chromosome binary files
${cohort}/bfile/ - Final merged binary files
17. Performance Analysis
17.1 Computational Complexity
Time Complexity
Step 1 (Extract): O(n × m) where n = chromosomes, m = SNPs
Step 2 (Gamete): O(n × m × k) where k = number of siblings
Step 3 (Combine): O(n × m × k)
Space Complexity
Step 1: O(m) per chromosome
Step 2: O(m × k) per chromosome
Step 3: O(m × k) per chromosome
17.2 Bottlenecks
Step 2 (Gamete)
Most computation happens here
Meiosis simulation for each parent
Can be parallelized (different families)
File I/O
Reading/writing large files
BCF operations
PLINK conversions
17.3 Optimization Strategies
Parallelization
Process different families in parallel
Process different chromosomes in parallel (with care)
Use cluster computing for large datasets
File Format
Use BCF instead of VCF (smaller, faster)
Use PLINK binary format (smaller, faster)
Memory Management
Process one chromosome at a time
Don't load entire datasets into memory
Use streaming where possible
18. Quality Control and Validation
18.1 Validation Methods
Check Recombination Rates
Compare simulated crossover counts to expected
Should match genetic map rates
Check Allele Frequencies
Parental allele frequencies should be preserved
Child frequencies should be averages of parents
Check Linkage
Nearby SNPs should show linkage
Distant SNPs should be independent
18.2 Common Issues
Too Many/Few Crossovers
Check genetic map files
Verify interference parameter
Check chromosome lengths
Missing Data
Verify input files are complete
Check for missing genotypes
Ensure phased data
File Format Errors
Verify BCF files are valid
Check PLINK file compatibility
Validate reference files
19. Complete Workflow Examples
19.1 Simple Example
Input
Father ID: 11002_4262850670_A
Mother ID: 11002_4262850624_A
Number of siblings: 5
SNP list: snplist.txt
Commands
Step 1: Extract
./ORIGAMI.sh -c ASD -s extract \  -f bcf/chr#.bcf.gz \  -b /path/to/bcftools \  -l snplist.txt \  -e male_map_chr#.txt \  -t female_map_chr#.txt \  -r reference.txt
Step 2: Gamete
./ORIGAMI.sh -c ASD -s gamete \  -d /path/to/cohort \  -b /path/to/bcftools \  -l snplist.txt \  -p 11002_4262850670_A \  -m 11002_4262850624_A \  -e male_map_chr#.txt \  -t female_map_chr#.txt \  -i 11002 \  -n 5
Step 3: Combine
./ORIGAMI.sh -c ASD -s combine \  -d /path/to/cohort \  -b /path/to/bcftools \  -i famList.txt \  -r reference.txt \  -k /path/to/plink \  -o output_bfile
19.2 Multiple Families
Process
Run Step 1 once (shared for all families)
Run Step 2 for each family (can parallelize)
Run Step 3 once (combines all families)
20. Troubleshooting Guide
20.1 Common Errors
"Step undefined"
Check step name spelling
Must be: extract, gamete, combine, help, or transmission
"File not found"
Verify file paths are correct
Check file permissions
Ensure files exist
"bcftools not found"
Verify bcftools path
Check PATH environment variable
Ensure bcftools is executable
"R package not found"
Install ORIGAMI R package
Check R library path
Verify package dependencies
20.2 Debugging Tips
Check Intermediate Files
Look at output in ${cohort}/ directory
Verify files are created correctly
Check file sizes (should not be 0)
Check Logs
ORIGAMI prints progress messages
Look for error messages
Check R error output
Test with Small Dataset
Start with one chromosome
Use small number of SNPs
Verify results make sense
Conclusion
This tutorial covered:
Biology Fundamentals: DNA, chromosomes, meiosis, recombination
Genetics: Inheritance, SNPs, phased data
Genetic Maps: Physical vs. genetic distance, interference
Data Formats: VCF, BCF, PLINK
ORIGAMI Model: Biological simulation approach
Mathematics: Probability, gamma model, crossover simulation
Technical Implementation: All three steps in detail
Alternative Algorithms: meiosis_local approach
Edge Cases: Boundary conditions, error handling
File Formats: Internal structures
Performance: Optimization strategies
Quality Control: Validation methods
Troubleshooting: Common issues and solutions
You should now have a complete understanding of ORIGAMI from biology to implementation!
End of Tutorial
How to Download This Document
Method 1: Copy and Save
Copy the entire markdown text above
Open a text editor (Notepad++, VS Code, etc.)
Paste the content
Save as ORIGAMI_Complete_Tutorial.md
Method 2: Convert to PDF
Save as .md file first
Use a markdown-to-PDF converter:
Online: Markdown to PDF
VS Code: Install "Markdown PDF" extension
Pandoc: pandoc ORIGAMI_Complete_Tutorial.md -o ORIGAMI_Complete_Tutorial.pdf
Method 3: Use GitHub/GitLab
Create a new repository
Create a file ORIGAMI_Complete_Tutorial.md
Paste the content
Commit and push
View online or download
The document is ready to use as a reference guide.
