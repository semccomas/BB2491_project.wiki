
***
1,2 December 2016 
***

I am reading [this review paper](http://bib.oxfordjournals.org/content/13/5/586.long) as mentioned in Diary #1 in order to understand better the algorithms behind the protein inference problem. The algorithm I am going to look at is ProteinProphet. Here I will take some notes on inference and the algorithm as I read the paper:

General algorithm info:
* split into search engine based or algorithm based 
 * bipartate graph model
     * parimonious
         * Occam's razor for degenerates and homologs, a small subset of prot should explain them all. Min subset that covers all prot. Fast, greedy algorithm
         * IDPicker does this for example
             * find False pos rate and then use greedy algorithm to find matches
     * statistical
         * more informative than parsimonious
         * large quantities to estimate prob, divided into non parametric or parametric
         * non parametric: 
             * no assumptions on probability => more robust
             * **ProteinProphet** does this, iterative probability of peptide being present 
                 * PANORAMICS could one up this, a bit more accurate and fast
         * parametric:
             * assume distribution pattern
             * often binomial dist 
     * optimistic
         * return all potential proteins that fit a certain criteria 
 * supplementary info model
     * bipartate cannot improve further, use other data to improve results
     * MS generated data
         * Raw
         * single stage
         * peptide expression profile
     * data from other sources
         * protein interaction network
         * mRNA expression data
         * Gene model 
* can be split into further classifications after that (search engine depenent, independent... parametric or nonparametric)
* parametric is generally better just because it assumes some sort of distribution 


Protein Prophet:
* Probabilistic model 
* still uses database search engines like SEQUEST, validates peptide assignments in this way
* generates score called discrimination score, = scores combined from diff. searching tools
* parametric or nonparametric modeling
* can combine with some supervised learning to incorporate decoy matches
* search engine **independent** approach. Does therefore not rely on identification from SEQUEST or Mascot. It seems that this just means that it can handle results from any search engine. In any case, this is the *parametric approach*.
* probability is one input param
* most widely used for inference 
* 
