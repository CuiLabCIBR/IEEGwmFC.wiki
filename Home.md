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
>We filter the data at 0.01-0.2Hz and regress motion, CSF time series, and global time series using the XCPD toolbox.

(5) step_1st_MRIprep_5_resliceT1spacefMRIdata.m
>We used the SPM toolbox to reslice the preprocessed fMRI data in native space.

(6) step_1st_MRIprep_6_dsidata_qsiprep.sh
>We used the QSIprep toolbox to preprocess the DSI data.

## Step 2: preprocessing SEEG raw data
(1) step_2nd_SEEGprep_1_excludebadchannel.m
>We used the FieldTrip toolbox to exclude the bad channels.

(2) step_2nd_SEEGprep_2_detect_artifact.m
>We used the FieldTrip toolbox to detect the artifacts in the SEEG data.

(3) step_2nd_SEEGprep_3_filtering.m
>We used Fieldtrip to reduce power-line noise and filter the SEEG data between 0.5 and 300 Hz.

(4) step_2nd_SEEGprep_4_removeartifact_afterfiltering.m
>We eliminated the artifact signal using Fieldtrip.

(5) step_2nd_SEEGprep_5_convert_T1_2_acpc_coordinate.m & step_2nd_SEEGprep_6_covert_CT_2_acpc_coordinate.m & step_2nd_SEEGprep_7_fuseCTandT1.m & Brainstorm
>To determine the precise position of contacts on SEEG electrodes, we fused the pre-T1 and post-CT images using Fieldtrip and Brainstorm.

(6) step_2nd_SEEGprep_8_common_reference.m
>We used Fieldtip to rereference the white matter SEEG signal with the average signal of all contacts in white matter.

## step 3: construct FC network, SC network and distance network
(1) step_3rd_networkConstruct_Distancenetwork_1_EDmatrix.m
>To generate the distance network, we calculated the Euclidean distance between two contacts.

(2) step_3rd_networkConstruct_BOLDFCnetwork_1_extract_ROI_signal.m
>We extract the ROI signal from preprocessed fMRI data.

(3) step_3rd_networkConstruct_BOLDFCnetwork_2_BOLDFCmatrix.m
>To generate the BOLD FC network, we calculated the Pearson correlatin between two ROI signals as the edge of the netwrok.
  
(4) step_3rd_networkConstruct_SCnetwork_1_DSIreconstruction.bash
>We used the Dsistudio to re-construct DSI data. A generalized q-sampling imaging approach was adopted to generate an orientation distribution function (ODF) map with a diffusion sampling length ratio of 1.25.

(5) step_3rd_networkConstruct_SCnetwork_2_constructROI_usingbrainstormMRI.m & step_3rd_networkConstruct_SCnetwork_3_convertBrainstorm2qsiprep.m
>We constructed ROI for fibertracing via Brainstorm and SPM.

(6) step_3rd_networkConstruct_SCnetwork_4_fibertracking.bash
>Based on the ODF, we reconstructed the whole-brain white matter tracts using a quantitative anisotropy (QA) based deterministic fiber tracking algorithm.

## step 4: correlation analysis
(1) step_4th_correlationAnalysis_1_SEEGFC_BOLDFC_correlation.mlx
> We investigated the correlation between BOLD-FC network and SEEG-FC network while controlling the distance.

(2) step_4th_correlationAnalysis_2_BOLDFC_DSISC_correlation.mlx
> We investigated the correlation between BOLD-FC network and DSI-SC network while controlling the distance.

(3) step_4th_correlationAnalysis_3_SEEGFC_DSISC_correlation.mlx
>We investigated the correlation between SEEGFC network and DSI-SC network while controlling the distance.

## step 5: show results
(1) step_5th_showResults_Fig1c_SEEGFC_BOLDFC_scatter.R

(2) step_5th_showResults_Fig1d_barplot_correlationvalue.R

(3) step_5th_showResults_Fig2_violinplot_seegFC_boldFC_correlation.R

(4) step_5th_showResults_Fig3b_scatter_BOLDFC_DSISC.R

(5) step_5th_showResults_Fig3c_DSISC_BOLDFC_violinplot.R

(6) step_5th_showResults_Fig3e_DSISC_SEEGFC_scatter.R

(7) step_5th_showResults_Fig3f_violinplot_dsisc_seegfc.R

(8) step_5th_showResults_FigS2_SEEGFCBOLDFCspearman.R

(9) step_5th_showResults_FigS3_SEEGFCdistancespearman.R

(10) step_5th_showResults_FigS4a_BOLDFC_SEEGFC_spearman_nativespace.R & step_5th_showResults_FigS4b_SEEGFC_BOLDFC_filtering001008.R & step_5th_showResults_FigS4c_SEEGFC_BOLDFC_CSFglobalsignal.R

(11) step_5th_showResults_FigS5a_2mmROI.R & step_5th_showResults_FigS5b_4mmROI.R

(13) step_5th_showResults_FigS6a_4swinsow.R & step_5th_showResults_FigS6a_8swindow.R

(14) step_5th_showResults_FigS7_SEEGFC_coherence.R



