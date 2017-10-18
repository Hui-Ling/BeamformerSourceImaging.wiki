# Beamformer-based Imaging of Phase-Amplitude Coupling (BIPAC)

### Author: Hui-Ling Chan

## Introduction to BIPAC

BIPAC has been published in IEEE EMBC 2015 [1] and the paper was awarded as the open finalist of student paper competition. It is a seed-based imaging method to estimate the phase-amplitude coupling (PAC) between seed activity and the activity of other regions. The program of BIPAC from has been written as a plug-in of the Matlab Software [Brainstorm](http://neuroimage.usc.edu/brainstorm/). Please download the program of BIPAC from Github:  [https://github.com/Hui-Ling/BeamformerSourceImaging](https://github.com/Hui-Ling/BeamformerSourceImaging). The .m files should be placed in the following folder: $HOME\\.brainstorm\process.

## Load Example Data

Please contact me to get the access of example data (Email: hlchan@cs.nctu.edu.tw). After obtaining access right, the example data can be downloaded here: [Tutorial_FingerLifting.zip](https://drive.google.com/a/g2.nctu.edu.tw/file/d/0B0iQX9P-3mUhak9fejhQVnRleGs/view?usp=sharing).

The MEG data used in this tutorial was acquired by Elekta Neuromag Vector View 306 Channel MEG during a self-paced finger lifting experiment, which has been used to demonstrate the accuracy of maximum contrast beamformer (MCB) [2]. An empty-room MEG data is also included, which has been processed by using _Apply SSP & CTF compensation_ in Brainstorm. The anatomy data used in this tutorial is the MRI template **Colin27**, which is built in Brainstorm. To load the example data into Brainstorm, select _File > Load from zip file_ and then select _Tutorial_FingerLifting.zip_. A subject containing empty-room data and finger-lifting data will be shown in the data explorer window. 

[[/images/LoadData.png|alt=LoadData]]

## Data Observation
### Frequency Components
* Step1: 
Drag trials of preprocessed MEG trials to input window, and press RUN
* Step2: 
Select _Frequency > Power spectrum density (Welch) > Edit (PSD options)_. Set _Output_ to be **save average PSD values (across trials)**, which can largely reduce the data size of output results. Then press OK and press Run.

[[/images/PowerSpectrum1.png|alt=PowerSpecturm_Setting]]

* Step3: 
Double click on the output file _PSD: 1/1000ms Avg, Power (MEG GRAD)_ to show power spectrum density. Then right-click on the figure and select **2D Sensor cap**.

[[/images/PowerSpectrum2.png|alt=PowerSpecturm_Open_Result]]

* Step4: 
Use left or right arrow on keyboard to show the power distributed on the 2D sensor cap for a different frequency. Find the frequency bands that you are interested in for further cross-frequency analysis.

[[/images/PowerSpectrum3.png|alt=PowerSpecturm_Result_At_Frequencies_14_22_38_Hz]]

### Time-Frequency Distributions

* Step1: 
Drag trials of preprocessed MEG trials to input window, and press RUN.

* Step2: 
Select _Frequency > Time-Frequency (Morlet wavelets)_ and then set _spectral flattening_ to be **1/f compensation**. Then edit _Morlet wavelet options_ by setting _Output_ to **save average time-frequency maps (across trials)**, which largely reduces the data size of output results. Then press OK and press Run.

[[/images/TimeFrequency1.png|alt=TimeFrequencySetting]]

* Step 3: Right-click on the output file and select _2D Layout (maps)_ from the popup window. Then the time-frequency maps of all GRAD channels will be displayed. You may left-click and move-down or -up to change the colormap.

[[/images/TimeFrequency2.png|alt=TimeFrequencyResults]]

* Step 4: Left-click on any of the time-frequency map to individually display the map in a new window. Find the frequency bands that you are interested in for further cross-frequency analysis.

[[/images/TimeFrequency3.png|alt=TimeFrequency_at_Channel_1813_0242_1332_2613]]

### Summary

The above results demonstrate that high gamma activity in the sensorimotor area may couple to the alpha and beta activity in the same area or other areas. This tutorial describes the procedure to compute the spatiotemporal distribution of cross-frequency coupling between the gamma activity at a sensorimotor seed and the whole brain activity in the alpha/beta frequency bands by using BIPAC. Hereafter, you will see the operations including (1) selection of a seed location based on the peak location of gamma brain activity, (2) extraction of the seed activity, and (3) estimation of seed-based alpha-gamma and beta-gamma PAC maps. 

## Seed Selection

The following steps demonstrate how to obtain seed location by using MCB. MCB is used to estimate the significance of sources in the manner of power contrast between active state and control state. In this tutorial, the control state is from the data recorded in an empty room. 

### Computation of Noise Covariance at Gamma Band 

* Step 1: Drag the empty-room file **Raw (5.99s,131.79s)** to _Process1_ and press RUN. 

* Step 2: In the pipeline editor, select _Pre-Process > Notch filter_, which is to reduce power-line contamination (**60 Hz** in Taiwan). Then select _Pre-Process > Bandpass filter_, which is to filter out signal at gamma band (**35-56 Hz**). Finally, select _Source > Compute Covariance (noise or data)_ as well as check **Noise covariance** and **Copy to other folders**. Press Run. 

[[/images/noisecov1.png|alt=NoiseCovarianceSettingResults]]

### Computation of Cortical Distribution of Brain Activity at Gamma Band  

* Step 1: Right-click on the channel file of lh_raw_clean_notch: _Neuromag channels (319)_. Select _Compute head model_ of the popup window. 

* Step 2: Select _Cortex surface_ and press Run. Then **Overlapping spheres** will be displayed in the data explorer window. The green color indicates the current selection of the head model for the use in source estimation.   

[[/images/headmodel.png|alt=HeadModel]]

* Step 3: Drag trials of preprocessed MEG trials to _Process1_, and press RUN.

* Step 4: Select _Pre-process > Bandpass_ to filter out the data at gamma frequency band (**35-56 Hz**). Then select _Source > Beamformer: Maximum Contrast (speedup)_. After setting the parameters, press Run. The meaning of every parameter is described below: 

1. Options: Dipole orientation - Select **unconstrained** and set the time range to be **[-500, 500] ms**. 
2. Options: Spatial filter - Check **Save spatial filters** because it is required for the extraction of seed activity. Set time range to be **[-500, 500] ms**. Increasing _regularization parameter_ may obtain a smoother cortical distribution. 
3. Options: Active state (for f-statistic map) - DOI indicates the time period for the computation of f maps. The size of a sliding window represents the length of the active state. In this tutorial, the setting represents that a 35-ms sliding window slides within [-600, 600] ms in a step of 4 ms. 

[[/images/gammaMCB1.png|alt=MCBSetting_gamma_band]]

* Step 5: Drag the output f maps _gamma source: MCB/fmap (Unconstr, no bl, ws:-581-579ms, tr:4ms)_ to _Process1_. Select _Average > Average time_ and set the time window to average f maps ([-500, 500] ms in this tutorial). Press Run.

[[/images/gammaMCB2.png|alt=AvgMCBmapSetting]]

* Step 6: Double clicked on the output file _gamma source: MCB/fmap (Unconstr, no bl, ws:-581-579ms, tr:4ms)|abs|avg(-499ms, 499ms)_ to display the averaged f map. Press 0, 1, 2, ..., or 9 to show a different view of results.  

[[/images/gammaMCB3.png|alt=AvgMCBmapResults]]

### Selection of Seed Location

There are two ways to select seed: data-driven selection or manual selection.

* Data-driven selection: Select the peak position as a new scout by using  Scout > Sources > maximal value (new scout).  
* Manual selection: Left-click on the **cross mark** and then left click on the location you want to select as seed.

[[/images/SelectScout1.png|alt=SelectScouts]]

The temporal dynamics of activity at scouts may provide more information for you to select a seed. To show the temporal dynamic, double click on the file _gamma source: MCB/fmap (Unconstr, no bl, ws:-581-579ms, tr:4ms)_, check **Scouts** to overlay, select all of the scouts that you are interested in, and click the **waveform mark**. 

[[/images/SelectScout2.png|alt=ScoutTemporalProfile]]

## Extraction of Seed Activity
In this step, the gamma activity at the selected seed location of every trial is extracted and then concatenated to be a unique matrix. The matrix will be used as a reference signal for BIPAC computation.
   
* Step 1: Put trials of bandpass MEG data, _5  | band (168 files)_, to _Process1_. Select the **brain mark**. Then press RUN.

* Step 2: Select _Extract > Scouts time series_. Select one of the scouts as the seed (scout **1** in this tutorial). Check **Concatenate output in one unique matrix**. Then press Run.

[[/images/SeedActivity.png|alt=ExtractSeedActivity]]

## Computation of PAC Maps Using BIPAC
The computation of BIPAC requires two types of input files: (1) trials of MEG measurements and (2) a matrix containing all trials of seed activity. Instead of Process1, running BIPAC requires selecting _Process2_ as input windows. Hereafter, we will show the steps to obtain alpha-gamma and beta-gamma PAC maps referenced at the selected seed location (Scout 1).

Step 1: Put trials of MEG data to _FilesA_ of _Process2_ and the file of seed activity, _Scouts: 1(5 | band (168))_,  to _FilesB_ of _Process2_. Press RUN.

Step 2: Select _Connectivity > Beamformer-based connectivity imaging_. 

Step 3: Set parameters for the computation of alpha-gamma PAC and then press Run. 

1. Comment - The prefix of the name of output files.
2. Methods (Measures) - SILSC is for seed-based correlation imaging [3] and BIPAC is for seed-based PAC imaging. In this tutorial, **BIPAC** is selected.
3. Options for BIPAC (ESC) - Nesting and nested frequency bands for PAC estimation, which should be set as alpha (**[8,12]Hz**) and gamma ([35,56]Hz) bands for the computation of alpha-gamma PAC. The ranges of a frequency band can be set as [0,0]Hz if the inputs are bandpass signals. In this tutorial, the reference signals placed in _FileB_ are trials of seed activity in _gamma band_. Thus, the nested frequency band can be set as **[0,0]Hz**.     
4. Estimation options (Files A) - _Minimum variance time window_ is used in the computation of beamforming spatial filter. It should cover the time ranges that brain sources are activated. _Time range of interest_ is to define the time period to compute PAC and a sliding window moves within this time period in a step of _Temporal resolution_. For every step, a PAC map is computed. A small value of temporal resolution increases computation time. The _Minimum variance time window_ should be large enough to cover _Time range of interest_. Previously, the time-frequency maps show strong alpha and beta oscillations before performing finger-lifting and some of the oscillations decrease before or after performing the tasks. 
Thus, we set a large time window **[-500, 500]ms** for _Minimum variance time window_ and _Time range of interest_ to cover these changes of oscillations. _Sliding window size_ defines the size of the sliding window and should be the same as the length of the reference signal, which is **800 ms** in this tutorial. _Regularization parameter_ influences the shape of a spatial filter, where a large value prevents overfitting but also allows more leakages from nearby sources. The default value **0.3%** is selected based on our simulation experiments.  
5. Reference signal options (Files B) - Select **Fixed time range (Absolute)** and set _Time range to extract ref signal_ as **[-400, 400]ms**. In this case, the gamma activity at seed during [-400,400]ms is used to compute the coupling with the alpha activity of other regions during [-500,300]ms, [-496,304]ms, ..., [-300, 500]ms. Set _Temporal resolution to extract ref signal_ as **0 ms**. This parameter is for the use in the study of multiple reference signals (function under development) [3]. _Baseline_ defines the time period of baseline and a setting of [0,0] ms represents no baseline correction for the reference signal.     

[[/images/BIPACsetting1.png|alt=BIPACsetting]]

[[/images/BIPACsetting2.png|alt=BIPACparameter]]

Step 4: Double-click on the output file _alpha-gamma: BIPAC: ESC(-499_499ms)_ to show PAC maps. Right-click on the popup window and select _Snapshot > Time contact sheet: Figure_. In the window of _Contact sheet_, set _Start time_ as **-100 ms**, _Stop time_ as **100 ms**, and _Number of snapshots_ to be **20**. Press OK.  

[[/images/BIPACresults1.png|alt=alpha-gammaPAC]]

Step 5: Set parameters for the computation of beta-gamma PAC and then press Run. Except for **[12,28]Hz** of _Nesting frequency band_, the parameter values are the same as those used in Step 3. 

[[/images/BIPACresults2.png|alt=beta-gammaPAC]]

## Reference
[1] Chan, H.-L., Y.-S. Chen, L.-F. Chen, and S. Baillet (2015), 'Beamformer-based imaging of phase-amplitude coupling using electromagnetic brain activity', 37th Conf. Proc. IEEE Eng. Med. Biol. Soc. (Milan, Italy).

[2] Chen, Y.-S., C.-Y. Cheng, J.-C. Hsieh, and L.-F. Chen (2006), 'Maximum contrast beamformer for electromagnetic mapping of brain activity', IEEE Trans. Biomed., 53 (9), 1765-74.

[3] Chan, H.-L., L.-F. Chen, I.-T Chen, Y.-S. Chen (2015), 'Beamformer-based spatiotemporal imaging of linearly-related source components using electromagnetic neural signals', NeuroImage, 114, 1-17. 

[4] Chan, H.-L., Y.-S. Chen, L.-F. Chen (2011), 'Maximum multiple-correlation beamformer for estimating source connectivities in electromagnetic brain activities', 33rd Conf. Proc. IEEE Eng. Med. Biol. Soc. (Boston, USA).



