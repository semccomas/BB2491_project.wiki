***
18, 20 December 2016
***


Today we will change the script changed_example_soln.py to add parsimony to the function. We will update the script in the code section of this repo. 
I think the most important step of this process is to make sure nothing changes in the output of either of these so that we can expect that the script is parsing and outputting everything correctly. 

So most of the work today has been commenting through the scripts in order to understand each piece to be able to comment through the scripts. See changes at [code section](https://github.com/semccomas/BB2491_project/blob/master/inference_parsimony.py)

A question I have right now is that in the two peptide rule function they use the score assigned from percolator while the parsimony function uses the q value function. I don't really understand why they would use two different scores, wouldn't that affect the outcome?
The script [changed_example_soln.py](https://github.com/semccomas/BB2491_project/blob/master/changed_example_soln.py) actually never again accounts for that score so it should not actually matter!! 


Another question I have is that is there any way that we account for the support of > 1 fragments following one protein in parsimony? I.e. when it's like "HPRR4280057	DLSQAQLQHYMK	ESAQLLSEK" instead of just "HPRR3920089	VFGHSGGPCGGLLSLSFPHEK". 

Other things to change to make it work:
indexing
isDecoy 


We are still making changes to the script but to little success at the moment. It is a lot to understand at once and we can't really move forward until we get the parsimony to work with the script. 