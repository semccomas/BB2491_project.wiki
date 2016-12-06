***
5 December 2016
***

[This paper](http://pubs.acs.org.focus.lib.kth.se/doi/pdf/10.1021/ac0341261) is the original paper regarding ProteinProphet, which is the algorithm that I will study a bit more in depth and run to get an understanding of protein inference better. 

I will be trying to run ProteinProphet on a set of data in order to get an understanding of how protein inference works in reality. 

In our study_package folder from [the iPRG 2016 conference](http://iprg2016.org/) are some files. We have instructions, a fasta file, 12 raw data files from MS, along with example solutions and example results. From this, we will provide a list of proteoforms in each dataset, along with an FDR (which were both required as a submission in the iPRG), and from there we can also do our own forms of analysis (ie. ROC curves or other useful measurements). 

In the example solutions for the iPRG:
1. they first begin by specifying a search engine which was comet here
2. convert to MzML format, this is just a way of manipulating the MS data output so that we can easily understand what it looks like and not have to take the instrument into account.
3. Use the search engine specified in 1 on the fasta file we have been provided.



Something I've been stuck on while getting starting. Even though we have read some papers on how these algorithms work, it is hard to see the workflow for MS just because we are so new to it (i.e. what to do with the MS data in order to reach the stage of inference, since it seems we don't yet have a list of peptides). 
* when we use a search engine we get a protein list, but really what the search engine is getting is PSM's. So basically the search engine is doing the protein inference for us by going from PSM --> protein.
* so it seems we first need to choose a search engine to actually get the PSM's and then we can do the inference. 


I'm also confused on how PeptideProphet can be search engine independent, where would one get the peptides from if you don't search a database first?

