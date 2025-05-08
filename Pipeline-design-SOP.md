Dividing the AusARG pipeline into three important modules
* Raw data processing and QC 
* Assembly & Scaffolding 
* Assembly QC

For development 
* Creating different branches for development and maintaining one main branch which always works 
* Development is done through test data that is set up and ideally I want to set up nftest on GitHub for CI/CD. That will save me from hours of debugging. I estimate it's a 2 day effort to learn and set it up. 
* Release pipeline versions for each of three modules when development is completed. 
* Input validation, storing software versions, generalising to other end-users on Gadi, proper logging, data management and error/exception handling from the get go. No cutting corners there. 
* Producing proper documentation on Github README 
* All Nextflow processes are separate modules and the workflow is as modular as possible. No one large file with 10000 lines of code.