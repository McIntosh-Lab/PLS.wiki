PLS session profile need to be created before running analysis. The file name of PLS session profile should look like this: prefix_MODULEsessiondata.mat. However, in PLS version 5.x or earlier, old file pair session.mat / datamat.mat were used. In order to make the version change seamless, a program session2sessiondata.m is provided, which can convert old file pair into a single sessiondata.mat file. For more information, please type: help session2sessiondata in MATLAB command window. For Structural MRI and ERP modules, sometimes there can be more datamat.mat files point to one session.mat file. In this case, simply copy the datamat.mat file to sessiondata.mat file, and keep the prefix of datamat.mat file. However, this does not apply to other modules.

 

In order to create session profile, raw data (scan images, ERP data etc.) must be saved in following ways before launching PLS Applications.

 

For PET and ERP modules, each subject should have its own folder containing PET scan images or ERP data of all conditions for this subject, and all subjects' folders should under the same (parent) folder.
 

For E.R.fMRI and Blocked fMRI modules, each run should have its own folder containing MRI scan images of all conditions for this run. All image file names in the run folder should be sorted in alphabetic ascend order that represents scans of this run in time series sequence.
 

For Structural MRI module, all subjects with all conditions are kept in a single folder. The naming convention for raw data files in Structural module is critically important, which will be introduced in Creating Structural MRI sessiondata file section.
 

For PET, Structural MRI, E.R.fMRI and Blocked fMRI data, PLS can use both Aanalyze format images (Mayo Clinic) and NIfTI format images (National Institutes of Health). For ERP (including MEG) data, PLS can read tab (or space) delimited text data files from any system, as well as some of the binary data files, such as NeuroScan average data, ANT's average data, EGI's simple-binary data.

 

All raw data must be properly pre-processed (registered to the same brain template, smoothed with some filters, etc.) prior to using PLS.


## Creating PET sessiondata file

In PLS start window, click _PET_ button and it will be highlighted. Then click _Session Profile for PET_ data button below, the session window will open ([Figure 2](https://github.com/McIntosh-Lab/PLS/assets/131815768/2e3ba6a0-5ffe-471e-a82f-74c057e6e0f9)).


![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/2e3ba6a0-5ffe-471e-a82f-74c057e6e0f9)


Figure 2

 

In the session window, Session Description is an optional field.

 

_Datamat Prefix_ is used to compose sessiondata file name. For example, if you put demo in this field, the sessiondata file will become demo_PETsessiondata.mat.

 

Click _Input Conditions_ button, and add condition names one by one into the _Edit Condition_ window. When you click _DONE, Number of Conditions_ will show how many conditions you have selected.

 

As we mentioned above, all PET scan images for each subject should be kept in one folder, and all subjects for one analysis should be under a single folder. If a PET file is in NIfTI image and contains multiple-scans, it must be expanded to multiple single-scan files with MATLAB program expand_nii_scan.m that is included in PLS Applications.

 

Now, click _Select Subjects_ button, and the _Edit Subject Directory_ window will open ([Figure 3](https://github.com/McIntosh-Lab/PLS/assets/131815768/1fb0b6f2-27e8-4002-ab1d-10e844526fef)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/1fb0b6f2-27e8-4002-ab1d-10e844526fef)



Figure 3

 

There is an edit box called _Number of character for subject initial in the Edit Subject Directory_ window. Change the value from **-1** to the **length of subject initial** if your subject files follow the following Consistent Naming Across Subjects rule:

 

1. All subject files consist 2 parts, subject initial part and condition name part. e.g. SubjInit1_CondName1
2. Across all subject directories, the condition name part should be the same for the same condition.
3. Within each subject directory, the subject initial part should be the same for all conditions within this subject.
 

Click _Add_ button, and the _Subject Directory Detail_ window will open ([Figure 4](https://github.com/McIntosh-Lab/PLS/assets/131815768/d376c8d7-b54d-4701-80e3-1d8d43f956ee)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/d376c8d7-b54d-4701-80e3-1d8d43f956ee)



Figure 4

 

If your subject files follow the _Consistent Naming Across Subjects_ rule, follow the steps below:

 

1. Enter the length of the subject initials in the _Number of Characters for subject initial_ box in previous window.
2. Select one of subjects that will be used in this datamat group (Note: Remember to only select 1 subject this time).
3. If you have _Consistent Naming Across Subjects_, you will notice that _File names are the same across subjects_ check box is checked. Uncheck it to disable this feature.
4. Go to right hand side, select correct subject files that match the inputted conditions at their left side. Make sure that no subject file can be duplicated.
5. If you have multiple subjects in this group, you can now select the rest of subjects by holding Shift or Ctrl key combination while selecting (Note: You cannot do so before this step).
6. Click _Done_ button when you finish, and return to Session Information window.
 

If your subject files do not follow the _Consistent Naming Across Subjects_ rule, you can still follow the steps above. However, you will have to go to _Edit Subject_ Directory window, click _Edit_ button, and select correct subject files to match the inputted conditions for each single subject.

 

Go back to PET session window, and click _Create Datamat_ button to open Create PET Datamat window.

 

There are two ways to define brain region:

 

1. Use pre-defined brain region image file, which should have the same dimension and orientation as any PET scan images in the subjects. The intensity of the brain region image should be either 0 or 1 (binary image), where 1 stands for the brain region.
2. Define brain region automatically with a threshold. If a voxel's intensity is greater than the threshold multiplied by the maximum intensity, it is considered as a brain voxel. Since any voxel intensity that is less than the threshold multiplied by the maximum intensity will be treated non-brain region, we require that the minimum of image intensity should be no less than 0.
 

If _Normalize data with volume mean_ is checked, datamat value will be the stacked volume intensity divided by the average intensity for each volume; otherwise, datamat value will just be the stacked volume intensity. Please be aware that by default _Normalize data with volume mean_ is checked for PET data.

 

Click _Merge Conditions_ button to combine two or more conditions together to a new condition by averaging them.

 

You can verify image orientation by clicking _Check image orientation_ button. If you believe that the image orientation is wrong, you can click _Re-orient_ button to make change.

 

Now, click _Create_ button to generate PET sessiondata file.

## Creating ERP sessiondata file
In PLS start window, click _ERP_ button and it will be highlighted. Then click _Session Profile for ERP data_ button below, the session window will open ([Figure 5](https://github.com/McIntosh-Lab/PLS/assets/131815768/3bcad234-9caf-44d2-b8c6-f01e586ff510)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/3bcad234-9caf-44d2-b8c6-f01e586ff510)



Figure 5

 

In the session window, _Session Description_ is an optional field.

 

_Datamat Prefix_ is used to compose file names for ERP sessiondata file and ERP data file. For example, if you put demo in this field, demo_ERPsessiondata.mat will be the ERP sessiondata file name and demo_ERPdata.mat will be the ERP data file name.

 

_Digitization Interval_ is the inverse of sampling rate. It is in millisecond (default is 2ms).

 

_Prestim Baseline_ shows how early the time points start before stimulus is applied to a subject. It is also in millisecond (default is 0), and the value should be less than or equal to 0.

 

Click _Input Conditions_ button, and add condition names one by one into the Edit Condition window. When you click DONE, Number of Conditions will show how many conditions you have selected.

 

As we mentioned above, all ERP raw data for each subject should be kept in one folder, and all subjects for one analysis should be under a single folder. Now, click _Select Subjects_ button to select and edit subjects in subject folder. The steps are the same as those in PET.

 

If ERP data is a delimited text file, each row usually stands for an electrode channel and each column usually stands for a time point. However, column can be used for channel if _Channel_ in column check box is selected.

 

In order to match row (or column) of ERP data with electrode channel name, you need to click _Edit Channel Order_ button. If your ERP data are binary files, an additional _Select an EEG format_ window will popup, and you can select the proper vendor name and machine format. No matter your ERP data are binary files or plain text files, you will end up with an _Edit Channel Order_ window ([Figure 6](https://github.com/McIntosh-Lab/PLS/assets/131815768/a6ceb425-92d7-406e-8c9b-beffd1a4eeb1)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/a6ceb425-92d7-406e-8c9b-beffd1a4eeb1)



Figure 6

 

What on the left panel of _Edit Channel Order_ window is a complete channel name list based on the two system boxes below that panel. You can either manually select and add them to the right panel (you only need to do this once), or load from an existing channel list text file that you have saved before through _File_ menu (much more conveniently). Click _DONE_ when finish, and _Number of Channels_ will show how many channels you selected.

 

In the lower left corner of the _Edit Channel Order_ window, you can select different scalp electrode location systems and sub-systems. When you change the system or sub-system, you can notice that channel name list on the left panel of _Edit Channel Order_ window changes.

 

What if you have a scalp electrode system that can not be found in the system boxes (e.g. Standard 10-20 EEG System with 19 cap electrodes)? Please follow the steps below to add your own system:

 

1. Put all electrode names on a piece of grid paper, and make sure that they are spatially located appropriately.
2. Select an origin for XY coordinates. You can pick any point (on or off any electrode) as your origin. For example, Cz is a good selection, the most lower left grid is also a good selection.
3. Use a ruler (or count the grid) to measure the x and y location from the origin.
4. Assign your channel names to chan_nam variable, and assign x and y location to chan_loc variable (x is at left, and y is at right). The rows of chan_nam must match the rows of _chan_loc_ variable, which stand for the channels. Like this:
 

chan_nam=[

     'Fp1'

     'Fp2'

     'F7 '

     'F3 '

     'Fz '

     'F4 '

     'F8 '

     'T7 '

     'C3 '

     'Cz '

     'C4 '

     'T8 '

     'P7 '

     'P3 '

     'Pz '

     'P4 '

     'P8 '

     'O1 '

     'O2 '   ]

 

chan_loc=[

     -3  10

     3   10

     -8  6

     -5  7

     0   8

     5   7

     8   6

     -10 0

     -7  0

     0   0

     7   0

     10  0

     -8  -6

     -5  -7

     0   -8

     5   -7

     8   -6

     -3  -10

     3   -10   ]

 

5. Assume that your current folder is the one that you will save sessiondata & result files, then run:
 

save erp_loc_besa148 chan_loc chan_nam

 

Now you have your own electrode system in _Edit Channel Order_ window if you select _ERP/BESAThetaPhi_ system.

 

Obviously, here the _ERP/BESAThetaPhi_ system now represents your own system instead of the real _ERP/BESAThetaPhi_ system from PLS Applications. If you want to restore the real _ERP/BESAThetaPhi_ system from PLS Applications, you can choose a different folder for different experiment, or simply remove erp_loc_basa148.mat file in this folder.

 

ERP module is very different from other modules, because of its small raw dataset. For this reason, we put all subjects with all conditions into one file, which we call it ERP data file. Then you can have several ERP sessiondata files point to one ERP data file, and each of those ERP sessiondata file is part (or all) of this ERP data. ERP data file is generated at the same time when you generate ERP sessiondata file.

 

Go back to ERP session window, and click Create Datamat button to open Create Datamat window ([Figure 7](https://github.com/McIntosh-Lab/PLS/assets/131815768/7a42152f-e56e-4754-a699-dbd852204caa)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/7a42152f-e56e-4754-a699-dbd852204caa)



Figure 7

 

In this window, you can deselect _Channels, Subjects and Conditions_. The _Select All_ button below let you easily reset to the default all selected.

 

_Edit Channel Order_ here can also let you modify the channel name, but we suggest that you had better to do it in the session window, since any change here will not be saved in the sessiondata file.

 

Click _Merge Conditions_ button to combine two or more conditions together to a new condition by averaging them.

 

You can also specify time-points range for ERP datamat, which must be within _Prestim Baseline_ and _End of Epoch_.

 

Now, click _Create_ button to generate ERP sessiondata file and ERP data file.

## Modifying ERP sessiondata file and saving to a different file name
In ERP session window, click _Modify Datamat_ button, and select an ERP sessiondata file that you are going to modify. The _Modify Datamat_ window opens with _ERP Amplitude_ plot window. As you can see that _ERP Modify Datamat_ window is very close to ERP Create Datamat window. There are only two differences, which are:

 
1. _Merge Conditions_ button is removed, since you cannot change ERP data file by modifying ERP sessiondata file.
2. Save _Datamat As field_ is added. This way, we only need to create a single ERP sessiondata file, and then modify it (e.g. select different subjects etc.) and save it to a different ERP sessiondata file name.
 

Click _Modify_ button to save the modified sessiondata file, and the _ERP Amplitude plot_ will immediately reflect the new sessiondata file.

## Creating E.R.fMRI sessiondata file
In PLS start window, click _E.R.fMRI_ button and it will be highlighted. Then click Session Profile for _E.R.fMRI data_ button below, the session window will open ([Figure 8](https://github.com/McIntosh-Lab/PLS/assets/131815768/d0dc2cf8-d37b-4100-8ad9-98dbcb387806)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/d0dc2cf8-d37b-4100-8ad9-98dbcb387806)



Figure 8

 

In the session window, Session Description is an optional field.

 

_Datamat Prefix_ is used to compose sessiondata file name. For example, if you put demo in this field, the sessiondata file will become demo_fMRIdatamat.mat.

 

Datamat can be merged _Across All Runs_ or _Within Each Run_ only. If _Across All Runs_ is selected (by default), data will be averaged together across all runs for the same condition names. If _Within Each Runs_ is selected, the same condition name in different runs will be treated as different conditions. So the actual conditions will be automatically expand to something like Run1Cond1, Run1Cond2, …, Run2Cond1, etc.

 

Click _Edit Conditions_ button, and add condition names one by one into the _Edit Condition_ window. Besides _Condition Name_ field, there are two more fields: _Relative Ref. Scan Onset_ and _Number of Reference Scans_. They are only used if you select _Normalize data with ref. scans_ check box in _Generate ST Datamat_ window. _Relative Ref. Scan Onset_ refers the offset of the first reference scan from the first scan of each onset. Negative value means that reference scan starts before the first scan of each onset. By default, it is 0. _Number of Reference Scans_ means how many scans after the first reference scan will be averaged together to become a reference scan. By default, it is 1, which means that only 1 scan is used for reference scan. When you click _DONE, Number of Conditions_ will show how many conditions you selected.

 

_Number of Runs_ field must be entered first before clicking _Edit Runs_. It indicates how many runs of data will be used. Each run of data must be kept in a separate folder.

 

Click _Edit Runs_ button to open _Run Information_ window ([Figure 9](https://github.com/McIntosh-Lab/PLS/assets/131815768/58a81da0-ae1b-4396-9957-9bbc98e2501f)):

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/58a81da0-ae1b-4396-9957-9bbc98e2501f)



Figure 9

 

1. _Number of Scans_ field must be specified first in this window.
2. If _Number of scans to be skipped_ is not 0, the first several scans in this run to be skipped should not be included in the Data Files, and Number of Scans should reflects the actual number of un-skipped scans. The onset number in the fields below still starts from the very first scan of this run. If the onsets that you entered are within the skipped scans, they will be excluded when the datamat is created.
3. Click _Browse_ to open _Select Data Files_ window. Once click _DONE_ in _Select Data Files_ window, _Data Directory_ field and _Data Files_ field in the _Run Information_ window are both filled.
4. Fill _Onsets_ fields condition by condition. Please be aware that the scan starts from 0, and unit is TR or _scan_, not _second_. i.e. If you put number 10, it refers the 11th scan image you selected.
5. If you have many onset numbers in a field, we suggest you to prepare them in text files. One text file for each run, each line stands for a condition, and all onsets for that condition are separated by a space and listed on that condition line. Click _Load Onsets from a text file for this run_ under _Edit_ menu to let the PLS applications fill the onset numbers for you. Click _Save Onsets to a text file for this run_ will save the current filled numbers to a text file.
6. If _Replicate trial information across run_ is selected (by default), the onset number will stay the same while you traverse from run to run.
7. If you decide to completely drop this run, you can click _Delete_ under _Edit_ menu to delete this run.
 

Click >> button to go to next run, and repeat the steps above for all the runs.

 

Go back to E.R.fMRI session window, and click _Create ST Datamat_ button to open _Generate ST Datamat window_ ([Figure 10](https://github.com/McIntosh-Lab/PLS/assets/131815768/c6def4ca-780b-4347-9042-4abfd0a7af73)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/c6def4ca-780b-4347-9042-4abfd0a7af73)



Figure 10

 

There are two ways to define fMRI brain region, and they are the same as two ways to define PET brain region. Since any intensity of voxel that is less than the threshold of maximum intensity will be treated non-brain region, we require that the minimum of image intensity should be no less than 0.

 

_Temporal window_ size refers to the length of hemodynamic period, and unit is TR or scan. e.g. If the length of hemodynamic period is 16 seconds and each TR is 2 seconds, then _Temporal window size_ is 8 scans.

 

If _Normalize data with volume mean_ is checked, datamat value will be the stacked volume intensity divided by the average intensity for each volume; otherwise, datamat value will just be the stacked volume intensity. Please be aware that by default _Normalize data with volume mean_ is not checked for both E.R.fMRI and Blocked fMRI data. Don't select this check box unless you have good reason to do so.

 

If _Normalize data with ref. scans_ is checked, datamat will be normalized by the selected ref. scans. Please be aware that by default _Normalize data with ref. scans_ is selected for both E.R.fMRI and Blocked fMRI data to prevent huge DC offset (low frequency noise).

 

_Single subject analysi_s is only used to analyze single subject with very few onsets. If this check box is selected, each onset block will be stacked as a separate volume. So, datamat will only be averaged within each onset block, rather than within each condition.

 

_Single reference scan_ will use the reference scan below for all the scans in the datamat, which will replace whatever _Relative Ref. Scan Onset_ and _Number of Reference Scans_ that you set in the _Edit Condition_ window. It is also only used when you select the _Normalize data with ref. scans check_ box. In _Single reference scan_ onset edit box below, you enter an absolute reference scan onset, instead of a relative reference scan onset.

 

Now, click _Create_ button to generate E.R.fMRI sessiondata file.

## Creating E.R.fMRI sessiondata file with user defined HRF
In PLS start window, click _Blocked fMRI_ button and it will be highlighted. Then click _Session Profile for Blocked fMRI_ data button below, the session window will open ([Figure 11](https://github.com/McIntosh-Lab/PLS/assets/131815768/76f08e98-a66a-47c1-8fdf-e670795ad28d)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/76f08e98-a66a-47c1-8fdf-e670795ad28d)



Figure 11

 

This window is very similar to the regular E.R.fMRI session window, except that there is a check box called _Use HRF instead of Blocked Length_. If you check this box, your sessiondata file is for E.R.fMRI with user defined HRF; if you uncheck this box, your sessiondata file will become Blocked fMRI, which will be described below. Once you make the decision, it cannot be changed. If you really want to change, you will have to make a new sessiondata file.

 

Like regular E.R.fMRI session window, click _Edit Runs_ button to open _Run Information_ window ([Figure 12](https://github.com/McIntosh-Lab/PLS/assets/131815768/d3968525-8a8e-4844-8e15-f170299fc4d2)):

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/d3968525-8a8e-4844-8e15-f170299fc4d2)



Figure 12

 

This is also very similar to the regular _E.R.fMRI Run Information window_, except that there is one more field under _Onsets_, which is called _Duration_, and is used for epoch-related response. If your experiment is only for event-related response, just enter 0.

 

Go back to session window, click _Create Datamat_ button to open the _Generate Datamat_ window ([Figure 13](https://github.com/McIntosh-Lab/PLS/assets/131815768/d0c7ff8a-0255-4f26-bda8-d70664bf7f12)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/d0c7ff8a-0255-4f26-bda8-d70664bf7f12)



Figure 13

 

The _Brain Region_ section is exactly the same as the regular E.R.fMRI, but the _Datamat_ section is completely different.

 

If _Normalize data with volume mean_ is checked, datamat value will be the stacked volume intensity divided by the average intensity for each volume; otherwise, datamat value will just be the stacked volume intensity. Please be aware that by default _Normalize data with volume mean_ is not checked for both E.R.fMRI and Blocked fMRI data. Don't select this check box unless you have good reason to do so.

 

If _Use SPM ReML_ is checked, you are using the feature that is copied from SPM to remove the voxel outliers over the run. It is a temporal whitening function using restricted maximum likelihood estimation.

 

_Degree of Legendre Polynomials for regressors_ is used to define the baseline regressor(s). By default, it is 0, which provides a single column of all ones.

 

You must enter the length of _TR_ (in seconds) in order to define the HRF.

 

Then, you have two options to define the HRF:  HRF1 & HRF2. In HRF1, TR will be further divided when calculating design matrix. By default, it will use HRF model from SPM, since most codes are copied from SPM. In HRF2, TR is always the smallest unit when calculating design matrix. By default, it will use GAMMA HRF from AFNI. In both case, you can click _Customize HRF_ to modify the model, and click _Save HRF_ to save the model.

 

When you click _Plot Regressors_, the entire hemodynamic response across the run will be displayed. This is actually the convolution result between HRF and event (or epoch), which is sometimes also called design matrix.

 

Now, click _Create_ button to generate E.R.fMRI sessiondata file with user defined HRF.

## Creating Blocked fMRI sessiondata file
Creating Blocked fMRI sessiondata file is almost the same as Creating E.R.fMRI sessiondata file with user defined HRF. However, don’t check Use _HRF instead of Blocked Length_ check box, which is for E.R.fMRI with user defined HRF.

## Creating Structural sessiondata file
In PLS start window, click _Structural_ button and it will be highlighted. Then click _Session Profile for Structural data_ button below, the session window will open ([Figure 14](https://github.com/McIntosh-Lab/PLS/assets/131815768/a1138860-672a-4ea6-a510-56d71376de4d)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/a1138860-672a-4ea6-a510-56d71376de4d)



Figure 14

 

In the session window, _Session Description_ is an optional field.

 

_Datamat Prefix_ is used to compose file names for Structural sessiondata file and Structural data file. For example, if you put demo in this field, demo_STRUCTdatamat.mat will be the Structural sessiondata file name and demo_STRUCTdata.mat will be the Structural data file name.

 

_Dataset Directory_ is where raw data of all subjects with all conditions are kept. The file name convention for dataset file here is criticlly important. All those file names have to be composed in three parts: subject part followed by condition part followed by dataset format part. For the same subject, different conditions should have the same subject part; for the same condition, different subjects should have the same condition part; the dataset format part should be either .nii or .img/hdr. For example, assuming that there are subjects "s1_" "s2_" "s3_" with conditions "wm" "gm" and format "nii", there must be at least six files in this folder: s1_wm.nii, s2_wm.nii, s3_wm.nii, s1_gm.nii, s2_gm.nii, s3_gm.nii.

 

Click _Input Condition_s button, and add condition names one by one into the _Edit Condition_ window ([Figure 15](https://github.com/McIntosh-Lab/PLS/assets/131815768/d39da435-c600-47da-806b-5d7b62b0bd5b)). Besides _Condition Name_ field, there is one more field: _Condition Filter_. You must enter wildcard (e.g. *wm.nii) to distinguish files with different conditions. When you click _DONE, Number of Conditions_ will show how many conditions you have selected.

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/d39da435-c600-47da-806b-5d7b62b0bd5b)



Figure 15

 

Click _Select Subjects_ button, and the _Edit Subject Directory_ window will open ([Figure 3](https://github.com/McIntosh-Lab/PLS/assets/131815768/1fb0b6f2-27e8-4002-ab1d-10e844526fef)). Now, click _Add_ button, and the _Subject Directory Detail_ window will open ([Figure 16](https://github.com/McIntosh-Lab/PLS/assets/131815768/a571b461-6117-4aab-87a3-ad9215080ca5)). You can select one or more subjects for this datamat group. By default, subject name is the dataset file name without condition filter part. If you feel the subject name too long, you can always change it in the _Edit Subject Directory_ window.

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/a571b461-6117-4aab-87a3-ad9215080ca5)



Figure 16

 

Like ERP module, we put all subjects with all conditions into one file, which we call it Structural data file. Then we have several Structural sessiondata files point to one Structural data file, and each of those Structural sessiondata file is part (or all) of this Structural data. Structural data file is generated at the same time when you create Structural sessiondata file.

 

In Structural session window, click _Create Datamat_ button and it opens _Create Datamat_ window ([Figure 17](https://github.com/McIntosh-Lab/PLS/assets/131815768/b7d8e7b9-ef91-44ed-89a2-5754557a7c2a)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/b7d8e7b9-ef91-44ed-89a2-5754557a7c2a)



Figure 17

 

In this window, you can deselect the subjects. The _Select All Subjects_ button below let you easily reset to the default all selected.

 

In _Brain Mask File_ field, you must provide a pre-defined brain region image file.

 

Now, click _Create_ button to generate Structural sessiondata file and Structural data file.

## Modifying Structural sessiondata file and saving to a different name
In Structural session window, click _Modify Datamat_ button, and select a Structural sessiondata file that you are going to modify. The _Modify Datamat_ window opens. As you can see that _Structural Modify Datamat_ window is very close to _Structural Create Datamat_ window. There are only three differences, which are:

 

1. _Brain Mask File_ field is removed, since you cannot change Structural data file by modifying Structural sessiondata file.
2. _Check image orientation_ button is removed for the same reason.
3. _Save Datamat As_ field is added. This way, we only need to create a single Structural sessiondata file, and then modify it (e.g. select different subjects etc.) and save it to a different Structural sessiondata file name.
 

Click Modify button to save the modified sessiondata file.


