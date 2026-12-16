# UFLP_Datasets
This repository holds 145 uncapacitated facility location problems from other authors, intended for use 
in research. For Ghosh-asymmetric, Ghosh-symmetric, and k-median, warm starts I derived from Glover et al.'s paper 
"A simple multi-wave algorithm for the uncapacitated facility location problem" are also provided.

## Used for getting M*, MED and Ghosh asymmetric/symmetric problems:
“Algorithms & Complexity.” UflLib - Computer Science 1 - RWTH Aachen University, 
[algo.rwth-aachen.de/ufllib/](https://algo.rwth-aachen.de/ufllib/).

## Used for getting the Beasley Problems:
Beasley, J E. “OR-Library.” Uncapacitated Location, 
[people.brunel.ac.uk/~mastjjb/jeb/orlib/uncapinfo.html](https://people.brunel.ac.uk/~mastjjb/jeb/orlib/uncapinfo.html). 

## Warm starts:
- Elements contained within the square brackets designate each customer’s assigned facility. The facilities are referenced based on 0 indexing (the 1st facility is number 0).
    - Ex: The 1st number is for the 1st customer’s assigned facility, 2nd for 2nd, and so on.
- Only covers MED and Ghosh symmetric/asymmetric warm starts as these are the only Glover multi-wave algorithm warm starts we had access to.

## Notes
- MED problems are generated using the K-median instance generator in the UflLib, in which I just took each base problem (designated as #-10) and divided the fixed facility costs by a factor of 10 and 100 for each.
- I made minor changes from UflLib in each dataset.
    - Flattening problems into the same folder.
    - Removing filenames from the start of each test file.
    - Removed optimality files (can be found from my citations if desired).
