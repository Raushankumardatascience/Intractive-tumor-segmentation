# Intractive-tumor-segmentation
🧠 Liver Tumor Segmentation Using MONAI (Medical AI)
📌 Project Overview

This project implements an AI-based medical imaging system to automatically segment liver tumors from CT scans and calculate tumor size and volume.

It is built using MONAI, a specialized deep learning framework for medical imaging, along with PyTorch.
The system supports NIfTI (.nii/.nii.gz) and DICOM medical image formats and provides high-quality visualizations of tumor regions.

⚠️ This project is intended for research and educational purposes only and is not for clinical diagnosis.

🚀 Key Features

Automatic liver tumor segmentation from CT scans

Supports NIfTI and DICOM medical image formats

Accurate tumor size and volume calculation

Clear visualization of segmentation masks

End-to-end medical AI pipeline

Built using MONAI best practices

🧬 Dataset & Input Formats

CT Scan Images

Supported formats:

NIfTI (.nii, .nii.gz)

DICOM series

The pipeline includes:

Medical image loading

Spatial normalization

Intensity scaling

Resampling and preprocessing

🧠 Model & Framework

Framework: MONAI (Medical Open Network for AI)

Deep Learning Backend: PyTorch

Model Type: Segmentation model (U-Net–based architecture)

Loss Functions: Dice Loss / Combined Dice + Cross Entropy

Evaluation Metrics: Dice Score, Tumor Volume Accuracy

📊 Tumor Size & Volume Calculation

After segmentation:

Tumor regions are extracted from the segmentation mask

Tumor area and volume are computed using voxel spacing

Results help in quantitative tumor analysis

🖼️ Visualization

The system provides:

Original CT slices

Overlayed tumor segmentation masks

Clear visualization for analysis and reporting

Visualization is done using:

Matplotlib

MONAI visualization utilities

🛠️ Tech Stack

Programming Language: Python

Deep Learning: PyTorch

Medical AI Framework: MONAI

Medical Imaging: NIfTI, DICOM

Visualization: Matplotlib

Environment: Jupyter Notebook / Python scripts

📁 Project Structure
liver-tumor-segmentation/
│
├── data/
│   ├── dicom/
│   └── nifti/
│
├── preprocessing/
├── training/
├── inference/
├── visualization/
│
├── models/
├── utils/
├── requirements.txt
└── README.md

🧪 Use Cases

Medical AI research

Academic projects

AI healthcare prototypes

Medical imaging experiments

📌 Disclaimer

This project is not intended for medical diagnosis or clinical use.
It is developed strictly for research, learning, and AI prototyping purposes.

👨‍💻 Author

Raushan Kumar
Data Scientist & Generative AI Engineer
