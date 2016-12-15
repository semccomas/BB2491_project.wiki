export PATH=$PATH:crux-3.0.Darwin.i386/bin

is what we need to run from the command line each time we start up crux. Add to ~/.bashrc later if you want it to be permanent 



Here is a description of everything in the directory ***study_package*** we have so far:
* ***prest-index***
    * some sort of indexing file for the prest fragements, don't know what to do with it yet
* iPRG2016_instructions.pdf 
    * instruction to the inference conference       
* iPRG2016.fasta
    * fasta database of E. Coli. Background and prest frags        
* ***crux-3.0.Darwin.i386*** 
    * the crux executable.            
* ***verify_retults***
    * this I think we will also use later
* changed_example_soln.py   
    * from the iprg_2016_two_peptide_rule.ipyn script. Basically just copied and we will change this to add parsimony, change fdr evals, maybe print some graphs osv. Also exists in code dir.       
* example_results
    * example scripts and solutions from the iprg folks
* ***crux-output***
    * dir on crux output. changed_example_soln is what dictates this                     
* ***fasta***
    * ACTUAL fasta files from iprg. This we can compare to later and make evaluations on our model                           
* ***raw_files***
    * the raw files, not really in use anymore
* ***mz_ml_files***
    * the converted raw files that we will use in changed_example_soln to parse and run inference on. This is the main dataset 