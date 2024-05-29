In PLS start window, click Structural button and it will be highlighted. Then click Session Profile for Structural data button below, the session window will open ([Figure 14](http://pls.rotman-baycrest.on.ca/UserGuide.htm#figure14)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/a1138860-672a-4ea6-a510-56d71376de4d)



Figure 14

 

In the session window, Session Description is an optional field.

 

Datamat Prefix is used to compose file names for Structural sessiondata file and Structural data file. For example, if you put demo in this field, demo_STRUCTdatamat.mat will be the Structural sessiondata file name and demo_STRUCTdata.mat will be the Structural data file name.

 

Dataset Directory is where raw data of all subjects with all conditions are kept. The file name convention for dataset file here is criticlly important. All those file names have to be composed in three parts: subject part followed by condition part followed by dataset format part. For the same subject, different conditions should have the same subject part; for the same condition, different subjects should have the same condition part; the dataset format part should be either .nii or .img/hdr. For example, assuming that there are subjects "s1_" "s2_" "s3_" with conditions "wm" "gm" and format "nii", there must be at least six files in this folder: s1_wm.nii, s2_wm.nii, s3_wm.nii, s1_gm.nii, s2_gm.nii, s3_gm.nii.

 

Click Input Conditions button, and add condition names one by one into the Edit Condition window ([Figure 15](http://pls.rotman-baycrest.on.ca/UserGuide.htm#figure15)). Besides Condition Name field, there is one more field: Condition Filter. You must enter wildcard (e.g. *wm.nii) to distinguish files with different conditions. When you click DONE, Number of Conditions will show how many conditions you have selected.

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/d39da435-c600-47da-806b-5d7b62b0bd5b)



Figure 15

 

Click Select Subjects button, and the Edit Subject Directory window will open ([Figure 3](http://pls.rotman-baycrest.on.ca/UserGuide.htm#figure3)). Now, click Add button, and the Subject Directory Detail window will open ([Figure 16](http://pls.rotman-baycrest.on.ca/UserGuide.htm#figure16)). You can select one or more subjects for this datamat group. By default, subject name is the dataset file name without condition filter part. If you feel the subject name too long, you can always change it in the Edit Subject Directory window.

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/a571b461-6117-4aab-87a3-ad9215080ca5)



Figure 16

 

Like ERP module, we put all subjects with all conditions into one file, which we call it Structural data file. Then we have several Structural sessiondata files point to one Structural data file, and each of those Structural sessiondata file is part (or all) of this Structural data. Structural data file is generated at the same time when you create Structural sessiondata file.

 

In Structural session window, click Create Datamat button and it opens Create Datamat window ([Figure 17](http://pls.rotman-baycrest.on.ca/UserGuide.htm#figure17)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/b7d8e7b9-ef91-44ed-89a2-5754557a7c2a)



Figure 17

 

In this window, you can deselect the subjects. The Select All Subjects button below let you easily reset to the default all selected.

 

In Brain Mask File field, you must provide a pre-defined brain region image file.

 

Now, click Create button to generate Structural sessiondata file and Structural data file.