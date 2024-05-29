
In PLS start window, click PET button and it will be highlighted. Then click Session Profile for PET data button below, the session window will open ([Figure 2](https://github.com/McIntosh-Lab/PLS/assets/131815768/2e3ba6a0-5ffe-471e-a82f-74c057e6e0f9)).


![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/2e3ba6a0-5ffe-471e-a82f-74c057e6e0f9)


Figure 2

 

In the session window, Session Description is an optional field.

 

Datamat Prefix is used to compose sessiondata file name. For example, if you put demo in this field, the sessiondata file will become demo_PETsessiondata.mat.

 

Click Input Conditions button, and add condition names one by one into the Edit Condition window. When you click DONE, Number of Conditions will show how many conditions you have selected.

 

As we mentioned above, all PET scan images for each subject should be kept in one folder, and all subjects for one analysis should be under a single folder. If a PET file is in NIfTI image and contains multiple-scans, it must be expanded to multiple single-scan files with MATLAB program expand_nii_scan.m that is included in PLS Applications.

 

Now, click Select Subjects button, and the Edit Subject Directory window will open ([Figure 3](https://github.com/McIntosh-Lab/PLS/assets/131815768/1fb0b6f2-27e8-4002-ab1d-10e844526fef)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/1fb0b6f2-27e8-4002-ab1d-10e844526fef)



Figure 3

 

There is an edit box called Number of character for subject initial in the Edit Subject Directory window. Change the value from -1 to the length of subject initial if your subject files follow the following Consistent Naming Across Subjects rule:

 

All subject files consist 2 parts, subject initial part and condition name part. e.g. SubjInit1_CondName1
Across all subject directories, the condition name part should be the same for the same condition.
Within each subject directory, the subject initial part should be the same for all conditions within this subject.
 

Click Add button, and the Subject Directory Detail window will open ([Figure 4](https://github.com/McIntosh-Lab/PLS/assets/131815768/d376c8d7-b54d-4701-80e3-1d8d43f956ee)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/d376c8d7-b54d-4701-80e3-1d8d43f956ee)



Figure 4

 

If your subject files follow the Consistent Naming Across Subjects rule, follow the steps below:

 

Enter the length of the subject initials in the Number of Characters for subject initial box in previous window.
Select one of subjects that will be used in this datamat group (Note: Remember to only select 1 subject this time).
If you have Consistent Naming Across Subjects, you will notice that File names are the same across subjects check box is checked. Uncheck it to disable this feature.
Go to right hand side, select correct subject files that match the inputted conditions at their left side. Make sure that no subject file can be duplicated.
If you have multiple subjects in this group, you can now select the rest of subjects by holding Shift or Ctrl key combination while selecting (Note: You cannot do so before this step).
Click Done button when you finish, and return to Session Information window.
 

If your subject files do not follow the Consistent Naming Across Subjects rule, you can still follow the steps above. However, you will have to go to Edit Subject Directory window, click Edit button, and select correct subject files to match the inputted conditions for each single subject.

 

Go back to PET session window, and click Create Datamat button to open Create PET Datamat window.

 

There are two ways to define brain region:

 

Use pre-defined brain region image file, which should have the same dimension and orientation as any PET scan images in the subjects. The intensity of the brain region image should be either 0 or 1 (binary image), where 1 stands for the brain region.
Define brain region automatically with a threshold. If a voxel's intensity is greater than the threshold multiplied by the maximum intensity, it is considered as a brain voxel. Since any voxel intensity that is less than the threshold multiplied by the maximum intensity will be treated non-brain region, we require that the minimum of image intensity should be no less than 0.
 

If Normalize data with volume mean is checked, datamat value will be the stacked volume intensity divided by the average intensity for each volume; otherwise, datamat value will just be the stacked volume intensity. Please be aware that by default Normalize data with volume mean is checked for PET data.

 

Click Merge Conditions button to combine two or more conditions together to a new condition by averaging them.

 

You can verify image orientation by clicking Check image orientation button. If you believe that the image orientation is wrong, you can click Re-orient button to make change.

 

Now, click Create button to generate PET sessiondata file.