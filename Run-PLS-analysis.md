The purpose of performing PLS analysis on neuroimaging data is to obtain result data that can better interpret the brain activities and other brain statistical information, which can include singular values, singular vectors, etc. The internal procedures of an analysis includes:

 

1. Stack datamat in the format of subject within condition within group. For Behavior PLS and Multiblock PLS, behavior data should also be stacked in this way.
2. Generate a covariance or correlation matrix from the stacked datamat (and stacked behavior data).
3. Decompose the covariance or correlation matrix to compute the singular vectors.
4. Run permutation for significance test (optional).
5. Run bootstrap for reliability test (optional).
 

In PLS start window, select a module and then click _Run PLS Analysis_ button below, the analysis window will open ([Figure 18](https://github.com/McIntosh-Lab/PLS/assets/131815768/1e10189a-3e13-4e16-bdf1-a9ec4bb010a8)).

 


![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/1e10189a-3e13-4e16-bdf1-a9ec4bb010a8)

Figure 18


 

The PLS analysis window is almost identical across all modules. However, there are still some slight differences. e.g. For PET, ERP and Structural module, each group only contains one sessiondata file. For E.R.fMRI and Blocked fMRI module, each group can contain more than one sessiondata file.

 

In the analysis window, group files must be added first. For PET, ERP and Structural module, click _Add_ button to select a sessiondata file for each group. For E.R.fMRI and Blocked fMRI module, click _Add_ button will open a _Select Session Profile_s window ([Figure 19](https://github.com/McIntosh-Lab/PLS/assets/131815768/e1709c6e-ef85-4ffe-ba46-cd9db59e44be)) for a group.

 


![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/e1709c6e-ef85-4ffe-ba46-cd9db59e44be)

Figure 19

 

Highlight E.R.fMRI and Blocked fMRI sessiondata files for this group, and click >> button to add them into the right panel. You can save this selection by clicking _Save to a text file_ under File menu of _Select Session Profiles_ window. Next time, you do not need to select those sessiondata files again. You can click _Load from a text file_ under _File_ menu of this window, and those selections you selected will be loaded in this window.

 

The _Group Total_ in PLS analysis window will display how many groups you selected. The _Save Datamats_ check box is only selected if you want to save the stacked datamat. We advise regular users not to select this check box, since it will make the size of result file much larger. After all group files are added, you also have an option to remove some conditions by clicking _Deselect conditions_ under _Deselect_ menu. You do not have to do this unless it is necessary.

 

Now you have to select one of the PLS options:

 

If you choose _Mean-Centering Task PLS_ option, the data will be mean-centered before being decomposed with singular value decomposition (SVD) to singular values, singular vectors, etc. In _Mean-Centering Task PLS_, _Non-Rotated Task PLS, Multiblock PLS_ and _Non-Rotated Multiblock PLS_, Mean-Centering Type can be selected, which is set to 0 by default.

 

If you choose _Non-Rotated Task PLS_, _No-Rotated Behav PLS_ or _Non-Rotated Multiblock PLS_, priori contrast is used to restrict the patterns derived from PLS. So you also need to provide a contrast in order to run this analysis. Click _Load design data_ button below, and the _Contrast_ window ([Figure 20](hhttps://github.com/McIntosh-Lab/PLS/assets/131815768/f7ff952c-afc5-4e4f-aa57-856ac450ebe9)) will open.

 

![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/f7ff952c-afc5-4e4f-aa57-856ac450ebe9)


Figure 20

 

In the contrast window, field _Contrast 1_ stands for 1st contrast, and field _Contrast 2_ stands for 2nd contrast, etc. The 1st value in each contrast field is for the 1st selected condition, and the 2nd one is for the 2nd selected condition, etc. Click _Add_ button beside contrast field to input the contrast value, and click _Plot_ button to display bar graph of this contrast. If you have more than 1 group, you also have to fill all contrast fields for all groups. Highlight different group name in _Groups_ panel to switch groups.

 

By clicking _Load_ or _Save_ item under _File_ menu of the contrast window, you can load a contrast from a text file or save it to a text file.

 

For _Regular Behav PLS, Non-Rotated Behav PLS, Multiblock PLS_ or _Non-Rotated Multiblock PLS_, you must have at least 3 subjects in order to generate proper correlation matrix and run PLS properly. In these PLS options, you can select _Correlation Mode_ which is set to 0 by default. In addition, behavior data must be provided to compute the correlation matrix between the measures and the datamat. Each column in the behavior data stands for one behavior measure, and is separated by a space. The rows should be arranged in the **order of subjects in selected conditions in groups**, which is the same as datamat row order.

 

For example, let's say you have group1 and group2 with condition1, and condition2. In group1, you have 2 subjects, and in group2 you have 3 subjects. Here is the order of the behavior file:

 

group1      condition1      subject1

group1      condition1      subject2

group1      condition2      subject1

group1      condition2      subject2

group2      condition1      subject1

group2      condition1      subject2

group2      condition1      subject3

group2      condition2      subject1

group2      condition2      subject2

group2      condition2      subject3

 

In _Multiblock PLS_, some conditions in behavior block can also be deselected, and there is no behavior data for the deselected conditions. In that case, please pad any number (e.g. 0) to the missing value in behavior data for those deselected conditions, which will be skipped during the analysis.

 

To input behavior data for PLS Applications, click _Load behavior data_ button, and the _Edit Behavior Data_ window will open ([Figure 21](https://github.com/McIntosh-Lab/PLS/assets/131815768/0ddd8eab-732b-4261-bea8-0522ef05208e)).

 
![image](https://github.com/McIntosh-Lab/PLS/assets/131815768/0ddd8eab-732b-4261-bea8-0522ef05208e)



Figure 21

 

In this window, you can either input behavior data values directly into _Behavior Data_ text editor, or you can click _Load_ button to load a _behavior data_ text file. Once the behavior data is inputted or loaded, you can change the _Behavior name_ to some meaningful string, such as RT and ACC etc. Click _OK_ button when finish. If you deselect any condition after loading behavior data, you have to click _Load behavior data_ button again. This is because the behavior data should correspond to the selected conditions only.

 

If _Mean-Centering Type_ or _Correlation Mode_ pull-down menu is enabled, you can have the opportunities to choose different values. If you do not know how to do so, please leave the default value (i.e. 0) unchanged, so the conventional mean-centering or correlation algorithm will be applied. The meanings of these two menus are provided by N. Kovacevic below.

 

_Mean-Centering Type_ feature allows you to choose the kind of mean-centering of the data matrix before running _Mean-Centering Task PLS, Non-Rotated Task PLS, Multiblock PLS, Non-Rotated Multiblock PLS_. Depending on your scientific question, by selecting a specific type for mean-centering you can remove main effects that are not of interest and focus on those that are relevant. The options are as follows:

 

0 - (default) Within each group remove group means from conditon means. Tells us how conditions are modulated by group membership. Boosts condition differences, removes overall group differences. Best suited if you are interested in condition and condition- by-group effects.

1 - Remove grand condition means from each group condition mean. Tells us how conditions are modulated by group membership. Boosts group differences, removes overall condition differences. Best suited if you are interested in group and group-by-condition effects.

2 - Remove grand mean (over all subjects and conditions). Tells us full spectrum of condition and group effects (group, conditions and group-by-condition).

3 - Remove all main effects, subtract condition and group means (group by condition). This type of analysis will deal with pure group by condition interaction.

 

_Correlation Mode_ feature applies to _Regular Behav PLS, Non-Rotated Behav PLS, Multiblock PLS, Non-Rotated Multiblock PLS_. You can choose among different measures of association between brain data and behavioral data. The options are as follows:

 

0 - (default) Pearson correlation

2 - Covaraince

4 - Cosine angle

6 - Dot product

 

Permuatation tests are used for significance testing, where an effect size, measured by the corresponding singular value is tested for being grater than chance using permutations. In order to run Permutation tests, you need to set values greater than 0 for Number of Permutation loops.

 

Within each Permutation loop, you can also run additional Number of Split loops for reliability tests. The Splithalf resampling examines each latent variable for the reliability of association between brain and design patterns. If you want to learn more about the Splithalf resampling, please read the paper in the link: http://www.utdallas.edu/~herve/abdi2013-kabam-plscv.pdf. In this case, PLS application will estimate two p-values, which reflect the reliability of the brain pattern (p_ucorr) and the design pattern (p_vcorr). Simulations have shown that this type of testing is less prone to false positives and may improve detection rate. However, this option is computationally more demanding. In order to run Splithalf resampling, you need to set values greater than 0 to both _Number of Permutation_ and _Number of Split fields_. Good rule of thumb is to choose 100 for both values. If you have parallel computing toolbox for Matlab, it is a good idea to set matlabpool open, because it will considerably speed up the tests. If your computer is not fast enough to run Splithalf permutation, you can disable this option by setting _Number of Split field_ to default value (i.e. 0).

 

Reliability of individual voxels, as part of a brain pattern is tested using Bootstrap resampling. In order to run Bootstrap tests, you need to set values greater than 0 for _Number of Bootstrap_ loops. However, make sure you have enough subjects, because we reorder bootstrap data with replacement and it contains repeated subjects after reordering. The bootstrap result includes the upper and lower percentile of Correlations or Brain Scores. It is determined by the value in _Confidence Level_ field, which is 95 percent by default.

 

The Bootstrap resampling for Splithalf permutation is different from the conventional one, because the conventional one includes the procrustes rotation. Simulation shows that use of the procrustes rotation has a significant effect on p-value, but very little effect on bootstrap results. Therefore, no procrustes rotation is applied during Bootstrap resampling for Splithalf permutation, and single p-value associated with a singular value is equivalent to the _Non-Rotated PLS_ method.

 

You can either click _Run_ button to run PLS analysis right away, or click Save to Batch button to save the PLS analysis setting into a batch file. In either case, you will need to input a result file name first. The saved batch file can be used in Batch Process to get the result file in batch. It can also be used to save your PLS analysis setting, and you can bring the setting up in the future by clicking _Load from Batch_ button and select this saved batch file.
