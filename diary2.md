
***
1 December 2016 
***

Today I am reading [this review paper](http://bib.oxfordjournals.org/content/13/5/586.long) as mentioned in Diary #1 in order to understand better the algorithms behind the protein inference problem. The algorithm I am going to look at is ProteinProphet. Here I will take some notes on inference and the algorithm as I read the paper:

General algorithm info:
* split into search engine based or algorithm based 
 * bipartate graph model
     * parimonious
     * statistical
     * non parametric or parametric
     * optimistic
 * supplementary info model
     * MS generated data
         * Raw
         * single stage
         * peptide expression profile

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
