In PLS start window, click Blocked fMRI button and it will be highlighted. Then click Session Profile for Blocked fMRI data button below, the session window will open ([Figure 11](http://pls.rotman-baycrest.on.ca/UserGuide.htm#figure11)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/76f08e98-a66a-47c1-8fdf-e670795ad28d)



Figure 11

 

This window is very similar to the regular E.R.fMRI session window, except that there is a check box called Use HRF instead of Blocked Length. If you check this box, your sessiondata file is for E.R.fMRI with user defined HRF; if you uncheck this box, your sessiondata file will become Blocked fMRI, which will be described below. Once you make the decision, it cannot be changed. If you really want to change, you will have to make a new sessiondata file.

 

Like regular E.R.fMRI session window, click Edit Runs button to open Run Information window ([Figure 12](http://pls.rotman-baycrest.on.ca/UserGuide.htm#figure12)):

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/d3968525-8a8e-4844-8e15-f170299fc4d2)



Figure 12

 

This is also very similar to the regular E.R.fMRI Run Information window, except that there is one more field under Onsets, which is called Duration, and is used for epoch-related response. If your experiment is only for event-related response, just enter 0.

 

Go back to session window, click Create Datamat button to open the Generate Datamat window ([Figure 13](http://pls.rotman-baycrest.on.ca/UserGuide.htm#figure13)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/d0c7ff8a-0255-4f26-bda8-d70664bf7f12)



Figure 13

 

The Brain Region section is exactly the same as the regular E.R.fMRI, but the Datamat section is completely different.

 

If Normalize data with volume mean is checked, datamat value will be the stacked volume intensity divided by the average intensity for each volume; otherwise, datamat value will just be the stacked volume intensity. Please be aware that by default Normalize data with volume mean is not checked for both E.R.fMRI and Blocked fMRI data. Don't select this check box unless you have good reason to do so.

 

If Use SPM ReML is checked, you are using the feature that is copied from SPM to remove the voxel outliers over the run. It is a temporal whitening function using restricted maximum likelihood estimation.

 

Degree of Legendre Polynomials for regressors is used to define the baseline regressor(s). By default, it is 0, which provides a single column of all ones.

 

You must enter the length of TR (in seconds) in order to define the HRF.

 

Then, you have two options to define the HRF:  HRF1 & HRF2. In HRF1, TR will be further divided when calculating design matrix. By default, it will use HRF model from SPM, since most codes are copied from SPM. In HRF2, TR is always the smallest unit when calculating design matrix. By default, it will use GAMMA HRF from AFNI. In both case, you can click Customize HRF to modify the model, and click Save HRF to save the model.

 

When you click Plot Regressors, the entire hemodynamic response across the run will be displayed. This is actually the convolution result between HRF and event (or epoch), which is sometimes also called design matrix.

 

Now, click Create button to generate E.R.fMRI sessiondata file with user defined HRF.