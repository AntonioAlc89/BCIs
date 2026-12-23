# BCIs

Good morning and welcome to this Master’s Final Project. In this project, we set out to create a small-scale brain decoding model based on brain signals recorded via functional magnetic resonance imaging (fMRI). To do this, we used the publicly available BOLD5000 dataset.

1. REPOSITORY MAP

- The `CapDec_Proyecto` folder contains the CapDec model, originally published at https://github.com/davidhuji/capdec, along with its associated pre-trained weights. This folder is divided into two subfolders:

  + `CapDec`: Contains the model itself. 
  + `pesos_capdec`: Contains all the published weights.

- The `BOLD5000` folder contains all the data required for the experiment:

  + The folders `CSI1` through `CSI4` contain the preprocessed fMRI data for each subject. 
  + The `stim_lists` folder contains files detailing the stimuli viewed by each subject. 
  + The `captions_train2014.json` file contains descriptions of the COCO stimuli viewed by the subjects.

- The `TFM.ipynb` file is the Jupyter Notebook for the experiment.

- The `resultados_cv_5pliegues.csv` file contains the results obtained from the experiment.

- The PDF file contains the project report.

2. NOTES

- The code is designed to be run from Google Drive. If you prefer not to upload the files to Google Drive, please update the file paths accordingly.

- The cell that dynamically patches the `transformers` library may occasionally fail; if this happens, simply re-run the cell.
