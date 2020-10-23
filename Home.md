Welcome to the ExtraLong wiki! All of the steps for processing the data are detailed here. The following steps were conducted:

1. Process the data using fMRIPrep's implementation of Freesurfer's cross-sectional pipeline (v 20.0.5_6.0.1) [Flywheel-CUBIC].
2. Use FreeQC (v 0.0.9) to calculate quality metrics and segmentation values from the output of Freesurfer's cross-sectional pipeline [PMACS].
3. Inspect distributions of quality metrics, and assess sensitivity and specificity with previously hand-validated images, to determine which images need to be viewed.
4. For all subjects who had more than one scan after validation, run their sessions through antssst (v TBD) [PMACS].
5. Pick the single subject templates from the best subjects, balanced for age, sex, and race, to build the group template and tissue class priors.
6. etc.
