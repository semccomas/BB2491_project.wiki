*** 
7 December 2016
***


Yesterday my group and I met to discuss how we have been going so far and to help each other with any questions we had. We also came up with questions that we were not able to answer ourselves to ask in our seminar or to ask our supervisor. 

These were:
* What are the 1,2,3 in the raw data? (i.e. A1, A2, A3..) and what does each letter stand for? We figured that A was for pool A, B was for pool B, C was for pool A+B, but then we weren’t sure what D was. Is it random sequences? 


* Do we work with the raw data or the fasta files given from the protein inference conference? If we do raw files, how?? Use a search engine?? 
    * Two peptide rule?
    * ID picker? (parsimony)


* How to find source code for IDpicker? Not online, need some script to know how to work parsimonious file. Same for greedy algorithm. 


In the meantime, we made a very preliminary [data analysis](https://github.com/semccomas/BB2491_project/blob/master/test_analysis.py) that can be found on the code section of this Github repo. This basically was our way of understanding how we might analyze the data. In it, we compare the probabilities reported by the example results from the inference conference and compared it to the actual protein list and reported values such as false positive rate, false negative rate, etc. We will then be able to add on this script to our pipeline, and add to the script as we see fit. Right now it is only analyzing pool A and is doing very minimal quality assessment, but we felt to quickly put together a script to actually get some experience with the data was a good idea at this time. It will also make things easier later on when we are developing a full pipeline.

Something worth considering for this evaluation is how we will be able to program the specific analysis of how the algorithms handle degenerate proteins and one hit wonders but I think we won't understand that until we actually work with the data a bit more. 