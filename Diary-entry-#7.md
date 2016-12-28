***
26 December, 2016
***


Still need to finish the scripts to find the actual FDR/ q value for each indivudual peptide. Right now, the parsimony script works but the correct FDR calculations are still missing.
An example:
* This is from our parsimony script. 
    * 'HPRR2700128': 1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 0.8485925925925926, 0.8495813397129187, 0.8569725864123957, 1.0, 1.0, 0.690098261526833
    * 'HPRR4320642': 0.8605263157894737, 1.0, 1.0, 1.0, 1.0, 0.8542772861356932, 1.0, 1.0, 1.0, 0.6840900419687143, 1.0, 0.690098261526833

        * but it is apparent that the FDR calculations are not actually working because the last value for both are exactly the same (so basically right now the script can do inference but fails on calculating individual FDR). We will change this so that we get the q value from Crux to be reflected in these numbers for each pool and then the model should be finished. 
        * to make sure we get this right, we will start by changing the [parsimony script](https://github.com/semccomas/BB2491_project/blob/master/parsimony.py) and then incorporating it into the [main script](https://github.com/semccomas/BB2491_project/blob/master/inference_parsimony.py). 
        * an example output of the changed scripts is [here](https://github.com/semccomas/BB2491_project/blob/master/my_resultFile2.txt). This we can apply different FDR thresholds to. 

More ideas if we have time:
* compare to the two peptide rule's model, how much better was ours? Overlapping ROC curves?
* a ROC curve for each pool (A fragments, B fragments, A+B fragments, and pool D, background noise)