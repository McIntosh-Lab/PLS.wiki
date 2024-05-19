Instead of using mouse click, messages can also be loaded from a batch file and sent automatically to GUI interface in batch. The first advantage of the batch process is that it dramatically reduces the Human-Computer Interactions. So, you can issue batches at the end of a day, and the computer will create all the sessiondata files one by one and run all the analysis for you. When you come back next day, a PLS result file is ready for you to display. The second advantage is that it is very easy to modify a batch file to re-create a sessiondata file or re-run an analysis. The third advantage is that the sessiondata files and result files that are generated from batch files are fully compatible with those that are generated from GUI interface. The only disadvantage is that batch files must be checked carefully, especially when you want to run batch overnight.

## How to write a batch file
In order to create datamats or run analyses in batch, you will first need to prepare corresponding batch files. Batch files are simply text files, and we will discuss them in detail in the following sections.



Coming with PLS Applications, you will find several demo batch files:

batch_demo_fmri_data1.txt                % batch file to create E.R.fMRI sessiondata

batch_demo_fmri_data2.txt                % batch file to create E.R.fMRI sessiondata

batch_demo_fmri_data3.txt                % batch file to create E.R.fMRI sessiondata

batch_demo_fmri_analysis.txt             % batch file to run E.R.fMRI PLS analysis

 

batch_demo_bfm_data1.txt                 % batch file to create Blocked fMRI sessiondata

batch_demo_bfm_data2.txt                 % batch file to create Blocked fMRI sessiondata

batch_demo_bfm_data3.txt                 % batch file to create Blocked fMRI sessiondata

batch_demo_bfm_analysis.txt              % batch file to run Blocked fMRI PLS analysis

 

batch_demo_erp_data1.txt                 % batch file to create ERP sessiondata

batch_demo_erp_data2.txt                 % batch file to create ERP sessiondata

batch_demo_erp_analysis.txt              % batch file to run ERP PLS analysis

 
batch_demo_pet_data1.txt                 % batch file to create PET sessiondata

batch_demo_pet_data2.txt                 % batch file to create PET sessiondata

batch_demo_pet_analysis.txt              % batch file to run PET PLS analysis

 

batch_demo_struct_data1.txt              % batch file to create Structural sessiondata

batch_demo_struct_data2.txt              % batch file to create Structural sessiondata

batch_demo_struct_analysis.txt           % batch file to run Structural PLS analysis