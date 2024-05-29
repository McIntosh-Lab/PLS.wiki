In PLS start window, click ERP button and it will be highlighted. Then click Session Profile for ERP data button below, the session window will open ([Figure 5](http://pls.rotman-baycrest.on.ca/UserGuide.htm#figure5)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/3bcad234-9caf-44d2-b8c6-f01e586ff510)



Figure 5

 

In the session window, Session Description is an optional field.

 

Datamat Prefix is used to compose file names for ERP sessiondata file and ERP data file. For example, if you put demo in this field, demo_ERPsessiondata.mat will be the ERP sessiondata file name and demo_ERPdata.mat will be the ERP data file name.

 

Digitization Interval is the inverse of sampling rate. It is in millisecond (default is 2ms).

 

Prestim Baseline shows how early the time points start before stimulus is applied to a subject. It is also in millisecond (default is 0), and the value should be less than or equal to 0.

 

Click Input Conditions button, and add condition names one by one into the Edit Condition window. When you click DONE, Number of Conditions will show how many conditions you have selected.

 

As we mentioned above, all ERP raw data for each subject should be kept in one folder, and all subjects for one analysis should be under a single folder. Now, click Select Subjects button to select and edit subjects in subject folder. The steps are the same as those in PET.

 

If ERP data is a delimited text file, each row usually stands for an electrode channel and each column usually stands for a time point. However, column can be used for channel if Channel in column check box is selected.

 

In order to match row (or column) of ERP data with electrode channel name, you need to click Edit Channel Order button. If your ERP data are binary files, an additional Select an EEG format window will popup, and you can select the proper vendor name and machine format. No matter your ERP data are binary files or plain text files, you will end up with an Edit Channel Order window ([Figure 6](http://pls.rotman-baycrest.on.ca/UserGuide.htm#figure6)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/a6ceb425-92d7-406e-8c9b-beffd1a4eeb1)



Figure 6

 

What on the left panel of Edit Channel Order window is a complete channel name list based on the two system boxes below that panel. You can either manually select and add them to the right panel (you only need to do this once), or load from an existing channel list text file that you have saved before through File menu (much more conveniently). Click DONE when finish, and Number of Channels will show how many channels you selected.

 

In the lower left corner of the Edit Channel Order window, you can select different scalp electrode location systems and sub-systems. When you change the system or sub-system, you can notice that channel name list on the left panel of Edit Channel Order window changes.

 

What if you have a scalp electrode system that can not be found in the system boxes (e.g. Standard 10-20 EEG System with 19 cap electrodes)? Please follow the steps below to add your own system:

 

Put all electrode names on a piece of grid paper, and make sure that they are spatially located appropriately.
Select an origin for XY coordinates. You can pick any point (on or off any electrode) as your origin. For example, Cz is a good selection, the most lower left grid is also a good selection.
Use a ruler (or count the grid) to measure the x and y location from the origin.
Assign your channel names to chan_nam variable, and assign x and y location to chan_loc variable (x is at left, and y is at right). The rows of chan_nam must match the rows of chan_loc variable, which stand for the channels. Like this:
 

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

 

Assume that your current folder is the one that you will save sessiondata & result files, then run:
 

save erp_loc_besa148 chan_loc chan_nam

 

Now you have your own electrode system in Edit Channel Order window if you select ERP/BESAThetaPhi system.

 

Obviously, here the ERP/BESAThetaPhi system now represents your own system instead of the real ERP/BESAThetaPhi system from PLS Applications. If you want to restore the real ERP/BESAThetaPhi system from PLS Applications, you can choose a different folder for different experiment, or simply remove erp_loc_basa148.mat file in this folder.

 

ERP module is very different from other modules, because of its small raw dataset. For this reason, we put all subjects with all conditions into one file, which we call it ERP data file. Then you can have several ERP sessiondata files point to one ERP data file, and each of those ERP sessiondata file is part (or all) of this ERP data. ERP data file is generated at the same time when you generate ERP sessiondata file.

 

Go back to ERP session window, and click Create Datamat button to open Create Datamat window ([Figure 7](http://pls.rotman-baycrest.on.ca/UserGuide.htm#figure7)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/7a42152f-e56e-4754-a699-dbd852204caa)



Figure 7

 

In this window, you can deselect Channels, Subjects and Conditions. The Select All button below let you easily reset to the default all selected.

 

Edit Channel Order here can also let you modify the channel name, but we suggest that you had better to do it in the session window, since any change here will not be saved in the sessiondata file.

 

Click Merge Conditions button to combine two or more conditions together to a new condition by averaging them.

 

You can also specify time-points range for ERP datamat, which must be within Prestim Baseline and End of Epoch.

 

Now, click Create button to generate ERP sessiondata file and ERP data file.