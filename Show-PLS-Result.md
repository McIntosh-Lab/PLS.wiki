This User's Guide only describes how to display a PLS result file. If you would like to know how to interpret your result, please refer to relevant papers.

## Displaying PET result file
In the PLS start window, click _PET_ button and the button will be highlighted. Then click _Show PLS Result for PET data_ button below, you will be asked to select a result file. Once you have selected the result file, the _PET Result_ window will open ([Figure 22](https://github.com/McIntosh-Lab/PLS/assets/131815768/6e5b1d5b-a378-4787-bcab-73781477a178)). All slices are displayed, and slice indices are equal to X value plus Y value. This kind of labeling is very helpful in zooming.

 


![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/6e5b1d5b-a378-4787-bcab-73781477a178)

Figure 22

 

If the result file contains a bootstrap result, the result window will display a view of Bootstrap Ratio first, and you can switch to a view of Brain LV by clicking View menu. Otherwise, the result window will display a view of Brain LV, and there will be no View menu.

 

_Image Rotation_ menu provided limited amount of rotations for display only. If you want to change image orientation, you have to do so in _Creating PET sessiondata file_ step.

 

If the crosshair bothers you, you can turn it off or change its color under Crosshair menu. You can click _Zoom on menu_ to get a closer look at the region of interest.

 

Here we use two different thresholds (Pos / Neg Thresh) just in case the distribution of data is extremely biased. Therefore, it is still suggested to use symmetric threshold, and it is not recommended to modify the threshold arbitrarily, unless you know what you are doing.

 

Most information in result data is rendered under _Windows_ menu.

### Singular Values Plot
Singular values are usually checked first ([Figure 23](https://github.com/McIntosh-Lab/PLS/assets/131815768/2404f558-89fe-4ae7-93fd-b2b81b2f9341)).

 

![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/2404f558-89fe-4ae7-93fd-b2b81b2f9341)


Figure 23

 

Click _Singular Values Plot under Windows_ menu, and the _Singular Value Plot_ window will open (blue bar). If the value is very low for certain LVs, you may want to discard those LVs. If permutation test is included, you can also check whether those LVs are trustable by plotting the permuted singular value. Click _Permuted Singular Values_ under _View_ menu of _Singular Value Plot_ window, _Permuted Singular Plot_ window will open (red bar). It is the probability of those permuted singular values that are greater than the observed singular values. If the chances that permuted singular values are greater than the observed singular values are very high for certain LVs, you may also want to discard those LVs.

### Voxel Intensity Response
To view voxel values in the created datamat, click _Voxel Intensity Response_ under _Windows_ menu, and the response window will open behind the result window. If you click anywhere on the brain in the result window, the voxel value in the location that is specified by XYZ will be plotted ([Figure 24](https://github.com/McIntosh-Lab/PLS/assets/131815768/84130abb-9125-401b-87a6-b5ce82ef6561)).

 

![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/84130abb-9125-401b-87a6-b5ce82ef6561)


Figure 24

 

Different subjects can be distinguished by legend marks. Subject average for each condition is provided in the bar graph. If you have more than one datamat, select the datamat that you would like to watch from the _Datamat_ selection box.

 

You can use average intensity of the neighborhood voxels for intensity of the clicked voxel by specifying _Neighborhood Size_ field (An edit box in Voxel Intensity Plot window). By default, it is 0, which means no neighborhood voxel is included. Otherwise, neighborhood size represents the distance (number of voxels) from the clicked voxel. In this case, the average intensity will include those voxels:

 

1. The clicked voxel.
2. The stabled voxels that meet the bootstrap threshold criteria, if bootstrap result is available.
3. The clustered voxels of the current view. (Cluster mask of BrainLV View is different from that of Bootstrap View).
 

Do not set neighborhood size unnecessarily large, because the maximum number of neighborhood voxels is equal to the cubic of  (SIZE * 2 + 1). e.g. Neighborhood Size 1 could have a neighborhood of 27, and Neighborhood Size 3 could have a neighborhood of 343, etc.

### Multiple Voxels Extraction
To extract voxel values from created datamats to a text file, you should prepare a voxel location text file in advance. This file contains XYZmm positions. It must be voxel location with unit in millimeter, instead of absolute voxel location XYZ. One row stands for each voxel, XYZmm are separated by spaces, like:

 

            32.0 24.0 -20.0

            -36.0 -48.0 -4.0

 

Click _Multiple Voxels Extraction_ under _Windows_ menu, and select the above voxel location file. Input only a prefix of the extracted file name, and you will be prompted to select a voxel neighborhood size to use average intensity of the neighborhood voxels for intensity of the selected voxels in your location file. It works the same way as the neighborhood voxels we discussed above. Click OK button, it will generate two kinds of files:

 

1. prefix_MODULEvoxeldata.txt:  This file includes all subjects in all groups. The rows of this file are in the order of **subjects in conditions in groups**.
2. prefix_MODULE_grp_[subj]_voxeldata.txt:  Each of these files will correspond to each session/datamat pair.
 

Columns of the extracted files stand for voxels in the order listed in the voxel location file. For E.R.fMRI, each voxel will take multiple columns which stand for multiple lags (the size of temporal window).

### Design LV and Design Scores Plot
For Mean-Centering PLS, Non-Rotated Task PLS, or Multiblock PLS, you have the option to click Design LV and Design Scores Plot under Windows menu, and the plot window will open ([Figure 25](https://github.com/McIntosh-Lab/PLS/assets/131815768/19589610-af73-4e21-ba6a-e1a9d2059ad5)).

 

![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/19589610-af73-4e21-ba6a-e1a9d2059ad5)


Figure 25

 

This window has three views: _Brain Scores vs. Design Scores, Design Scores_ and _Design LVs_. Click View menu in this window to switch between views. If the result has more than one LV, select the LV that you would like to watch in the left panel. Usually the first thing you may want to check is the outlier subject(s) in the _Brain Scores vs. Design Scores_ view. If there are any outlier subjects, you may want to reconsider whether you want to keep them or remove them. If you decide to remove them, you will have to run analysis again without those subjects.

### Task PLS Brain Scores with CI
For Mean-Centering PLS and Non-Rotated Task PLS, you also have the option to click _Task PLS Brain Scores with CI_ under _Windows_ menu, and the plot window will open ([Figure 26](https://github.com/McIntosh-Lab/PLS/assets/131815768/1256315f-70d6-41dc-96b9-56375682e7c1)).

 

![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/1256315f-70d6-41dc-96b9-56375682e7c1)


Figure 26

 

For Behavior PLS or Multiblock PLS, the following submenu will also be available under _Windows_ menu: _Brain Scores vs. Behavior Data Plot, Datamat Correlations Response_, and _Datamat Correlations Plot_.

###   Brain Scores vs. Behavior Data Plot
Clicking _Brain Scores vs. Behavior Data Plot_ submenu will start with the _Brain Scores Plot_ window ([Figure 27](https://github.com/McIntosh-Lab/PLS/assets/131815768/47364eaf-46a0-4883-8b36-5552626096f1)).

 

![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/47364eaf-46a0-4883-8b36-5552626096f1)


Figure 27

 

It displays brain scores vs. behavior data for each condition and each LV. If you have more than one group, select the group that you would like to watch in the upper left panel. If the result has more than one LV, select the LV that you would like to watch in the lower left panel. The title of each plot shows which LV is currently selected, and the variable r stands for correlation coefficient between behavior data and datamat.

 

You can click _Show Brain Scores Overview_ under _Plot_ menu to view all plots of different conditions and behavior measures ([Figure 28](https://github.com/McIntosh-Lab/PLS/assets/131815768/714f52fe-092a-4209-ae36-d2368b96c425)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/714f52fe-092a-4209-ae36-d2368b96c425)



Figure 28

 

Clicking _Show Correlation Plot_ under _Plot_ menu will display the correlation bar. It reflects the correlations between behavior data and brain scores. If bootstrap test is included, the correlation bar will come with an error bar specified by the upper and lower error range for the correlation. You can also select different groups and LVs in the same way above. Click _Show Correlation Overview_ under _Plot_ menu to view a correlation bar that includes all groups and conditions with all behavior measures ([Figure 29](https://github.com/McIntosh-Lab/PLS/assets/131815768/cb1533c8-daed-47b0-9280-c66a12554232)).

 

![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/cb1533c8-daed-47b0-9280-c66a12554232)


Figure 29

 

Click _Show Behavior LV Overview_ under _Plot_ menu to view Behavior LV bar for all groups and conditions ([Figure 30](https://github.com/McIntosh-Lab/PLS/assets/131815768/aa0d7e10-3261-44d9-9c38-2ca2b78bb45e)).

 

![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/aa0d7e10-3261-44d9-9c38-2ca2b78bb45e)


Figure 30

### Datamat Correlations Response
The Datamat correlations are correlation between behavior data and datamats. Click _Datamat Correlations Response_ under _Windows_ menu, and the response window will open behind the result window. If you click anywhere of the brain in result window, correlation value at XYZ will be plotted in bar graph ([Figure 31](https://github.com/McIntosh-Lab/PLS/assets/131815768/bb4347b5-faae-4908-a5ef-64334bb71439)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/bb4347b5-faae-4908-a5ef-64334bb71439)



Figure 31

### Datamat Correlations Plot
Like datamat correlations in the above response window, _Datamat Correlations Plot_ window also reflects the correlations between behavior data and datamats. However, Datamat Correlations Plot gives you an overview of the correlation values in the entire brain for each condition and each behavior measure ([Figure 32](https://github.com/McIntosh-Lab/PLS/assets/131815768/4ea23fa1-1de4-42bb-87a6-3bcf7053719d)).

 

![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/4ea23fa1-1de4-42bb-87a6-3bcf7053719d)


Figure 32

 

Instead of selecting a group name from selection box, you need to enter a group ID, which is ordered sequentially, in _Group Index_ field. Parameters in _Datamat Correlation_s frame below that are merely for display purposes. Only those voxels with values that are above the _Threshold_ (and _BS Threshold_ if bootstrap test is included) will be displayed. Voxel's datamat correlation value is referred by to its color.

### Cluster Report
We define it as a cluster if there are at lease N voxels connected together (5 voxels by default), and we call the one with the highest value a peak voxel. If the distance between the peak voxels of any two clusters is too close (10 mm by default), they will be treated as one cluster. _Report_ menu provides you with capabilities of creating and loading a cluster report. You can also click _Set Cluster Report Options_ under _Report_ menu to change the default setting. Don't change _Origin location_ field unless you have a good reason.

 

The accuracy of cluster report also depends on the recursion limitation of the MATLAB on your computer. Because of this recursion limit, you may encounter active voxels in the same cluster are separated into two or more clusters, some active clusters are not listed, the result of cluster report are different from one computer (or MATLAB version) to the other. Please refer to the FAQ.txt for more details.

 

Click _Create Cluster Report_ under _Report_ menu will generate cluster report for the current view (either Brain LV or Bootstrap). The report will display _Voxel Mean, XYZ (absolute location), XYZ in mm, Brain LV Value or Bootstrap Value_, and _Cluster Size in voxels_ for the peak voxels of all clusters that are listed sequentially. It will also display the _Source result file name, Current LV index, Current Threshold, Minimum Cluster Size_, and _Minimum Cluster Distance_ at the bottom ([Figure 33](https://github.com/McIntosh-Lab/PLS/assets/131815768/1d0e1971-b0bf-49de-b3ba-c6c308cb0b9a)).

 

![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/1d0e1971-b0bf-49de-b3ba-c6c308cb0b9a)


Figure 33

 

There are two _Save_ submenus and two _Export_ submenus under _File_ menu of _Cluster Report_ window.

 

* _Save to .mat file_ saves _cluster_info_ structure into a MATLAB file, which can be loaded from _Load Cluster Report_ under _Report_ menu.
* _Save to .txt file_ writes the content on _Cluster Report_ window to a plain text file.
* _Export All Locations_ writes XYZmm locations of all cluster voxels to a plain text file.
* _Export Peak Location_ writes XYZmm locations of only peak voxels to a plain text file.
 

Select _Cluster Mask_ under _Report_ menu to display only the clustered voxels. However, you must create or load cluster report first. Then you can either close the cluster report window or leave it on.

### File menu
If you would like to view a brain template underlying the result plot, you can click _Load Background Image_ under _File_ menu and select the brain template image as background image. The background image must have the same dimension as the images that are used in datamats.

 

_Save brain region to IMG file_ takes the coordinates of the common brain region from the result file, and saves it to a brain region image file.

 

_Save Current Display to IMG files_ saves the result image that is currently displayed to image files, and it also saves the colormap of current figure to a MATLAB file that is ended with "_cmap.mat".

 

_Save the BLV (or BSR) result to IMG files_ saves the result values (either Brain LV or Bootstrap Ratio) that are currently displayed to image files.

## Displaying Structural MRI result file
The way to display a Structural MRI result file is the same as the way to display a [PET result file](https://github.com/McIntosh-Lab/PLS/wiki/Show-PLS-Result#displaying-pet-result-file).

## Displaying Blocked fMRI result file
The way to display a Blocked fMRI result file is the same as the way to display a [PET result file](https://github.com/McIntosh-Lab/PLS/wiki/Show-PLS-Result#displaying-pet-result-file).

## Displaying E.R.fMRI result file
The way to display an E.R.fMRI result file is a little bit different from the way to display a PET or a Blocked fMRI result file. Here are the differences:

### Different slices layout in result window
E.R.fMRI displays all lags of temporal window in the result window ([Figure 34](https://github.com/McIntosh-Lab/PLS/assets/131815768/47293872-d877-4d88-b796-fa90c7fe11ad)).

 

![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/47293872-d877-4d88-b796-fa90c7fe11ad)


Figure 34

 

Lag stands for scan in temporal window, which starts from 0. Lag is displayed on Y-axis, and each row displays all the slices that are selected. This is very different from Blocked fMRI or PET display, which do not have lag information. In Blocked fMRI and PET result widnow, all slices are displayed row by row.

 

Slices are selected from the left panel. When you specify a _First Slice_ index, a _Step_, and a _Last Slice_ index. It will display the first slice, and slices for every step. If any slices go beyond the last slice, they will not be displayed. When you select a voxel from _LagXYZ_ field instead of clicking on the brain, please make sure that the slice index you entered is currently displayed. Otherwise, it will prompt warning that _Invalid number in X, Y, or Z._

 

Here we use two different thresholds (Pos / Neg Thresh) just in case the distribution of data is extremely biased. Therefore, it is still suggested to use symmetric threshold, and it is not recommended to modify the threshold arbitrarily, unless you know what you are doing.

### Response Function Plot vs. Voxel Intensity Response
_Response Function Plot_ window in E.R.fMRI plots the intensity change of a clicked voxel for the entire temporal window. Its counterpart in Blocked fMRI and PET is _Voxel Intensity Response_ window, which does not have temporal window time series information.

 

In Response Function Plot window ([Figure 35](https://github.com/McIntosh-Lab/PLS/assets/131815768/001e85c3-4dbb-4c81-b4be-0eb50f25d7cb)), all subjects for each condition take one row, with an average plotted at the end. Intensity value is displayed on Y-axis, and Lag number is displayed on X-axis. If bootstrap test is included, special symbols (small circle and diamond) will also be marked at top and bottom of each plot to represent the stable time points for the 1st & 2nd LVs. Click _Stable off_ menu to hide those stable symbols.

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/001e85c3-4dbb-4c81-b4be-0eb50f25d7cb)



Figure 35

 

There is an _Export Data_ under _Data_ menu of the response window. The row order of _st_data_ variable in the exported data is determined by _st_evt_list_ variable. However, we suggest people to use _Multiple Voxels Extraction_ under _Windows_ menu. This way, you can get all voxels' data at once. In addition, you do not have to worry about the order of rows, which is always in the order of **subjects in conditions in groups**.

 

You can change the display appearance by selecting submenus under _Option_ menu. For example, to _Hide / Show Average Plot; to Combine / Separate plots within conditions_; to _Enable / Disable Data Normalization_; etc.

### Temporal Brain Scores Plot
For Mean-Centering PLS, Non-Rotated Task PLS, or Multiblock PLS, there is a submenu under _Windows_ menu for E.R.fMRI result. It is called _Temporal Brain Scores Plot_, and displays the brain scores for the entire temporal window. The appearance and usage of _Temporal Brain Scores Plot_ window is very similar to _Response Function Plot_ window. However, it opens in front of the result window. You need to click _Plot_ button to display, and click _LV_ radio button to select which LV you would like to watch.

###  Temporal Brain Correlation Plot
For Behavior PLS or Multiblock PLS, there is a submenu under _Windows_ menu for E.R.fMRI result. It is called _Temporal Brain Correlation Plot_, and displays the correlations between behavior data and brain scores for the entire temporal window. Since brain scores in result file do not contain time series information, we have to generate it from a subset of Datamats and Brain LV on fly for each lag of temporal window. The appearance and usage of _Temporal Brain Correlation Plot_ window is very similar to the _Temporal Brain Scores Plot_ window, and both windows open in front of the result window.


### Different Datamat Correlations Response window
_Datamat Correlations Response_ window in E.R.fMRI plots the correlations between behavior data and datamats of a clicked voxel for the entire temporal window. Its counterpart in Blocked fMRI and PET does not have time series information. The appearance and usage of _Datamat Correlations Response_ window is very similar to the _Temporal Brain Correlation Plot_ window. However, it opens behind the result window. If you click anywhere of the brain in result window, correlation value for the entire temporal window at XYZ will be plotted.

## Displaying ERP result file
The way to display ERP result file is much different from the way to display Blocked fMRI, E.R.fMRI, or PET result file.

 

In PLS start window, click _ERP_ button and it will be highlighted. Then click _Show PLS Result for ERP data_ button below, you will be asked to select a result file. Once you select the result file, ERP _Electrode Salience_ waveform window will open ([Figure 36](https://github.com/McIntosh-Lab/PLS/assets/131815768/04e193ec-4eca-45ab-bff9-436964c60c5c)). It plots the salience on each electrode, and uses menu to control the display. If you click any waveform, a pink information box that contains channel name and wave name will be popped up.


![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/04e193ec-4eca-45ab-bff9-436964c60c5c)


Figure 36

### TOOL menu
Under _Tool_ menu, there is a _Display Options_ submenu. If bootstrap test is included, there is also a _Bootstrap Options_ submenu.

 

In _Display Options_ window, you can select which waveform(s) to be displayed. If you click _Select All Waves_ button, all waves will be displayed. However, the more waves you selected, the longer it will take to display. You can also change axis intervals and font size by selecting the proper values beside them. If electrodes are distributed too sparse (or too crowded), you can also adjust the _Wave Size_ scroll bar to change the wave size for every electrode.

 

Bootstrap stability is displayed in small circles or diamond. A circle will be marked at the time point that the bootstrap value exceeds the threshold. Bootstrap from different LV will take different horizontal lines. In _Bootstrap Options_ window, there are 2 panels. The left panel displays the LV to be edited. You can only select 1 LV at a time to edit it. The parameters below that panel (_Threshold_ etc.) can be edited and are all for the LV that you selected in the left panel. Click _Reset to default value_ will reset those parameters to their default values. The right panel displays the LV to be displayed in _Electrode Salience_ window. You can select one or more LVs to be displayed at the same time.

###  LEGEND menu
Click _Legend On_ under _Legend_ menu to display color legend for the wave and bootstrap displayed in the waveform window. Click _Legend Off_ will remove the color legend. Because the limitation of MATLAB, it will be very slow if this is your first click of _Legend On_. Especially when there are a lot of waveforms displayed. After you click _Legend Off_, the subsequent clicks of _Legend On_ will be quick.

### ZOOM menu
Click _Zoom on_ to have a closer look at a few electrodes. Click _Zoom off_ to cancel the zooming status. Actually, we have another way to do it using _Plot Detail_ under the _View_ menu.

###  EDIT menu
There are 3 submenus under _Edit_ menu. They are: _Select Electrodes with Rubberband, Select All Electrodes,_ and _De-Select All Electrodes_. As is known by the submenu names, they are used to select or deselect electrodes. The other way to select an electrode is to click the electrode name directly and make it bold. After an electrode is selected, its detail can be plotted using _Plot Detail_ under _View_ menu.

 

The reason that we call this menu _Edit_ is because we can visually screen out bad subjects and/or electrodes in _ERP Amplitude_ window immediately after creating or modifying ERP sessiondata file. In _ERP Amplitude_ window, you can select a bad subject by selecting the bad subject waveform, and select a bad electrode by clicking its names and making it bold. Then click _Modify Datamat_ under _Edit_ menu, the _Modify Datamat_ window opens, and the selected subjects and electrodes are preliminary un-highlighted. Once you click _Modify_ button in _Modify Datamat_ window, the bad subjects and electrodes will be removed from the sessiondata file.

###   VIEW menu
This is the main menu to get information from the result data. There are several submenus under _View_ menu, they are: _Subject Amplitude, Average Amplitude, Spatiotemporal Correlation_ (only for Behavior PLS and Multiblock PLS), _Plot Detail, Plot Singular Values, Plot Design Scores_ (not for Behavior PLS), _Plot Temporal Scores_ (not for Behavior PLS), _Plot Scalp Scores_ (only for Behavior PLS and Multiblock PLS), _Plot Temporal Correlation_ (only for Behavior PLS and Multiblock PLS).

**Subject Amplitude**

 

Click _Subject Amplitude_ under _View_ menu will open _Group Subject Amplitude waveform_ window. It plots the ERP amplitude of all subjects in all conditions and all groups that are used by this result.

 

Like _Electrode Salience_ window, you can open _Display Options_ window under _Tool_ menu to select which waveform(s) to plot. However, this _Display Options_ window is different from that from Electrode Salience window. In this _Display Options_ window, you can easily select all subjects in a certain condition or all conditions in a certain subject by selecting the proper pull down menu.

 

**Average Amplitude**

 

Click _Average Amplitude_ under _View_ menu will open _Grand Average Amplitude waveform_ window. It plots the average ERP amplitude of all subjects in a particular condition and a particular group.

 

It also has its own _Display Options_ window under _Tool_ menu to select which one to plot. If bootstrap test is included, you can also open _Bootstrap Options_ window, and the _Bootstrap Options_ window is exactly like what you see in the _Electrode Salience_ window.

 

Under _Tool_ menu of _Grand Average Amplitude_ window, there are 2 more submenus: _Display Condition Average_ and _Display Condition Difference._

 

_Display Condition Average_ allows you to display the average of the existing average waves. You can select several conditions from the left panel, give a name for the newly averaged condition, and click ->> button to make the averaged condition. The default averaged condition name will be the one with plus signs inserted among selected conditions.

 

For _Display Condition Difference_, it allows you to display the waveform of one condition subtracted by the other. Once you open the _Condition Difference_ window, click _Add_ button first. Then, select two conditions from the pull down menu.

 

**Spatiotemporal Correlation**

 

If it is a result of Behavior or Multiblock PLS, you can click _Spatiotemporal Correlation_ under _View_ menu to display the correlation waveform between behavior data and datamats. The usage is very similar to the _Subject Amplitude waveform_ window, and its counterpart in other modules is called _Datamat Correlation Plot_.

 

It also has its own _Display Options_ window under _Tool_ menu to select which one to plot. If bootstrap test is included, you can also open _Bootstrap Options_ window, and the _Bootstrap Options_ window is exactly like what you see in the _Electrode Salience_ window.

**Plot Detail**

 

If you only want to plot some of those electrodes, you can open _Plot Detail_ window once you have selected one or more electrodes. You know the electrodes are selected if their names become bold. Click on the names can toggle the electrode select or deselect. You can also select or deselect electrodes using the tools provided under _Edit_ Menu.

 

In _Plot Detail_ window ([Figure 37](https://github.com/McIntosh-Lab/PLS/assets/131815768/3aeb3a8b-a227-4046-a2df-e9f3fa2f13fa)), it only displays the waveforms of the selected electrodes, with detail grid and units. If you click on any waveform, an pink information box that contains wave name, channel name, X & Y locations will be popped up.

 

![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/3aeb3a8b-a227-4046-a2df-e9f3fa2f13fa)


Figure 37

**Subject Amplitude for Given Timepoints**

 

It looks like _Plot Detai_l window with two more menus: _Response Plot_ and _Multiple Extraction_, and you can plot the response of datamat value and extract multiple time points from this window.

 

To plot the response, click _Response Plot_ menu in this window, and the _Response Plot_ window will pop up and then stay behind the current window. The _Response Plot_ window looks exactly the same as the _Voxel Intensity Response_ window in PET.

 

To extract multiple time points, you need to prepare a time points file in advance. The time points file contains a single column of data, and each row represents a time point in milliseconds. When you click the _Multiple Extraction_ menu, you will be prompted for this file. The behavior is the same as its counterparts in all other modules.

 

**Other Submenus**

 

The rest of submenus under _View_ menu are very similar to the ones under _Windows_ menu in E.R.fMRI module. For example, _Plot Singular Values_ is equivalent to _Singular Values Plot_; _Plot Design Scores_ is equivalent to _Design LV_ and _Design Scores Plot_; _Task PLS Scalp Scores with CI_ is equivalent to _Task PLS Brain Scores with CI_; _Plot Temporal Scores_ is equivalent to _Temporal Brain Scores Plot_; _Plot Scalp Scores_ is equivalent to _Brain Scores vs. Behavior Data Plot_; _Plot Temporal Correlation_ is equivalent to _Temporal Brain Correlation Plot_.

 
