Welcome to the IEEGwmFC wiki!

# Abstract:
While functional MRI (fMRI) studies have mainly focused on gray matter, recent studies have consistently found that blood-oxygenation-level-dependent (BOLD) signals can be reliably detected in white matter, and functional connectivity (FC) has been organized into distributed networks in white matter. Nevertheless, it remains unclear whether this white matter FC reflects the underlying electrophysiological synchronization. To address this question, we employed intracranial stereotactic-electroencephalography (SEEG) and resting-state fMRI data from a group of 16 patients with drug-resistant epilepsy. We found that BOLD FC was correlated with SEEG FC in white matter, and this result was consistent across a wide range of frequency bands for each participant. By including diffusion spectrum imaging data, we also found that white matter FC from both SEEG and fMRI were correlated with white matter structural connectivity, suggesting that anatomical fiber tracts underlie the functional synchronization in white matter. These results provide novel evidence for the electrophysiological and structural basis of white matter BOLD FC, which could be a potential biomarker for psychiatric and neurological disorders.

# Run the codes according to the order

## Step 1: preprocessing MRI data
(1) step_1st_MRIprep_1_fMRIprep.sh
>We used the fMRIprep toolkit to preprocess the Raw fMRI data in BIDS style.

(2) step_1st_MRIprep_2_xcpd_24p_001020.sh
>We used the xcpd toolbox to regress motion from preprocessed fMRI data and then filter the data with a frequency range of 0.01-0.2Hz. 

(3) step_1st_MRIprep_3_xcpd_24p_001008.sh
>We used the xcpd toolbox to regress motion from preprocessed fMRI data and then filter the data with a frequency range of 0.01-0.08 Hz. 

(4) step_1st_MRIprep_4_xcpd_confounds_global_CSF.m &&&& step_1st_MRIprep_4_xcpd_24pglobalCSF_001020.sh
>We used the xcpd toolbox to regress motion, CSF time series, and global time series from preprocessed fMRI data before filtering the data with 0.01-0.2Hz.

(5) step_1st_MRIprep_5_resliceT1spacefMRIdata.m
>We used the  SPM toolbox to reslice the preprocessed fMRI data in Native space.

(6) step_1st_MRIprep_6_dsidata_qsiprep.sh
>We used the QSIprep toolbox to preprocess the DSI data.

## Step 2: preprocessing SEEG raw data
(1) step_2nd_SEEGprep_1_excludebadchannel.m
> We used the FieldTrip toolbox to exclude the bad channels.

(2) step_2nd_SEEGprep_2_detect_artifact.m
> We used the FieldTrip toolbox to detect the artifact trial in SEEG data.

(3) step_2nd_SEEGprep_3_filtering.m
> We used the FieldTrip toolbox to filtering the SEEG data with 0.5-300Hz, and used band-stop filtering to attenuate power-line noise. 
 
>We used the Brainstorm to localize the position of electrode from pre-operation T1 image, and post-operation CT.  

(2) Step_2st_SEEG_preprocessing  
>We used the fieldtrip toolbox to preprocessing the SEEG signals, including bad channel excluding, re-reference, filtering and artifact removing.  

(3) Step_3st_fMRI_preprocessing  
>We used the fMRIpre and XCPD to preprocess the T1 and fMRI data, including intensity correction, tissue segmentation, surface reconstruction, distortion correction, EPI correction, co-registration, slice-time correction, head-motion correction, MNI normalization, 24P-motion regression and filtering.  

(4) Step_4st_DSI_preprocessing  
>We used the QSIprep and DSIstudio to preprocess the DSI data and reconstruct the structural connectivity matrix, including MP-PCA denoising, B1 bias correstion, motion correction, GQI deterministic fiber tracking.  

## Step_2nd_electrode_reorder.
(1) WM_step0_reloc_DSI_car_pre.m:  
>reorder white matter contracts.

(2) WM_step0_reloc_for_CAR_pre.m:  
>identify and reorder white matter contracts.

## Step_3rd_Coordinate transformation.
WM_step1_mni2mat.m:  
>transfer the MNI coordination into matlab coordination.  

WM_step2_extrROI_from_sameSub.m:  
>extra the ROI signals of fMRI.  

## Step_4th_WM_contact_identification and BOLD WM FC calculation.
(1) WM_step5_detect_wm_location.m:  
>identify white matter location.  

(2) WM_step6_detect_gm_location.m:  
>identify gray matter location.  
 
(3)WM_step3_detrend_filter_computeCorr.m:  
>compute the correlation matrix of fMRI signals.  

## Step_5th_correlation_between_BOLD_SEEG_DSI.  
WM_step4_SEEG_car_7_measures_all_mean_BOLD_DSI.m:  
>compute the correlation between fMRI, SEEG and DSI.  

## Step_6th_correlation_between_BOLD_SEEG_HFB_envolope.  
WM_step7_SEEG_car_10_HFB.m:  
>compute the correlation between fMRI and SEEG high frequency broad envelope.  

## Step_6th_Make figures.  
wm_fc_compared_between_BOLD_SEEG_sub01.m:  
>compare the correlation matrix between BOLD and SEEG data for sub_01, with the scatter plot.  

wm_fc_compared_between_DSI_SEEG_sub01.m:  
>compare the correlation matrix between DSI and SEEG data for sub_01, with the scatter plot.  

wm_fc_compared_between_DSI_BOLD_sub01.m:  
>compare the correlation matrix between DSI and BOLD data for sub_01, with the scatter plot.  

wm_fc_compared_BOLD_SEEG_HFB_boxplot.m:  
>compare the correlation between fMRI and SEEG high frequency broad envelope for all subjects.  

wm_fc_compared_BOLD_SEEG_DSI_boxplot.m:  
>compare the correlation matrix between fMRI, SEEG and DSI data for all subjects.  