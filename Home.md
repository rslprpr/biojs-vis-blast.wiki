# Blast Visualization Component
Sebastian Wilzbach, Homa Rasouli

Department for Bioinformatics and Computational Biology
Fakultät für Informatik, Garching, Germany
Supervisors: Xavier Watkins, Tatyana Goldberg, Juan Miguel Cejuela , Prof. Dr. Burkhard Rost





**Abstract**
___________

Background

One way to find interesting sequences is to look for sequences that are similar to a known sequence. Several search algorithms have been developed that can search the database for sequences that are similar to a query sequence.  
The BLAST algorithm is among the most important algorithms used to search sequence databases for retrieving sequence information.

Results

we have created a bioinformatics utility, Blast Visualization Component(BVC) to quickly visualize blast output results of searching whole database of protein-coding sequences against reference target protein.
Conclusion
The Blast visualization component uses row view of visualizing and analysing massive BLAST output data by integrating features, filtering and rendering of BLAST hits.

You can find the component at :[Blast Visualization Component](http://blast.biojs.de/)

**Introduction**
________________________

BLAST algorithm finds regions of local similarity between sequences. It allows to search for genes, proteins and genome segments in databases like Uniprot or Genbank without the need to have an overlap or match in the database (in fact PSI-BLAST can find orthologs with even less than 30% sequence similarity). It is the best known algorithm in bioinformatics with more than 105k citations.  
Visualizing Blast result can be informative for many reasons: for finding the function of specific protein, shows where the target query is similar to other sequences ,the name of hit sequences similar to target query, the alignment between target query and the reported hits, a list of the various features and parameters used for the search.
We present Blast visualization Component, for displaying range of protein sequence features in comparison to other proteins on a table view representation.

BVC is a set of javascript scripts that generate a dynamic graphics of features on sequence alignment. It can be used as interactive online visualization tool  for the result of BLAST - a component that in the end could be used by Uniprot 

The Blast Component Visualization code itself along with supporting scripts, and sample web implementations can be  downloaded from source at:
[https://github.com/greenify/biojs-vis-blast/.]

BVC was initially developed as a open source visualization project and BioJS component for bioinformatic course, Protein Prediction 2 [1], at at the Technical University of Munich (TUM). It can also found at: [http://blast.biojs.de/]

**Implementation**
_____________________________________

BVC consists of a package of Javascript scripts along with HTML5, CSS and JQuery technologies.The visualisation uses the biojs-io-blast parser to read from a BLAST xml file (NCBI and EBI formats are supported).  

To start, the target query sequence by the name is in the green box at the top. The Blast results can be sorted by several features like Bit-score, Score, E-value and identity along with that the alignments can be filtered by the feature filter which provides the upper bound filter and lower bound filter both together or individually. The value of the filter must be similar to the sorting value.So, choosing different sorting type leads to different filtering and the diffetent name displayed on the left side of filters as filter label. A “feature” filter can be just about anything that can be associated with “protein” for example, score, Pvalue or Evalue...In future It will be customized by audience priorities.

The two handle slider component helps audience to analyse large number of alignment results more specifically, by filtering them on their hit length. The range also has lower bound and upper bound to specified the sequences.
The term “hit” here refers to the matches alignments, that can be found as red rectangles in table view graphical Blast result. Actually, the red rectangles represents the bounded hsps of each hit aggregated by their length to reduce gap between the local alignments.
The hit information can be determined by moving mouse pointer over the hit rectangles and it will shows hit name and the hit details simultaneously at the top of results.  

**Examples**
_______________________________

The display of blast results (Figure 1) illustrates the use of Blast Visualziation component for those alignments with score between 100 and 100000 and hit length between 854 and 3334 for the query sequence “sp|P51587|BRCA2_HUMAN Breast cander type 2”.

![alt text](https://github.com/rslprpr/biojs-vis-blast/blob/master/blast22.png " Figure 1")
