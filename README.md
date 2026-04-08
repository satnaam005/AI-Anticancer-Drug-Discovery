# AI-Anticancer-Drug-Discovery

🧬 AI-Assisted Design and Prioritization of Novel Anticancer Compounds
An End-to-End Machine Learning Workflow for Kinase Inhibitor Discovery (EGFR)

🎯 Project Overview
The discovery of novel oncology drugs is a time-consuming and capital-intensive process. This project demonstrates a reproducible, end-to-end cheminformatics and machine learning pipeline to computationally predict the binding affinity (pIC50) of novel molecules against Epidermal Growth Factor Receptor (EGFR), a critical target in non-small cell lung cancer (NSCLC).

By leveraging public bioactivity data and structural molecular fingerprints, this pipeline successfully models the chemical logic of EGFR inhibition and features a virtual screening engine capable of evaluating unseen compounds prior to wet-lab synthesis.

⚙️ Pipeline Architecture
Automated Data Curation: Directly queries the ChEMBL API for raw EGFR bioactivity data, standardizing heterogeneous units (nM, µM, mM) into a clean, log-transformed molar scale (pIC50).

Feature Engineering (RDKit): Translates 1D SMILES strings into machine-readable chemical representations, calculating bulk physicochemical properties (Molecular Weight, LogP) and extracting 2D structural topography via 2048-bit Morgan Fingerprints (ECFP4).

Machine Learning & Tuning: Utilizes a RandomForestRegressor optimized via RandomizedSearchCV. High-noise, zero-variance structural bits are automatically filtered out using VarianceThreshold prior to training.

Model Interpretation (Feature Importance): Cracks the AI "black box" by mapping decision logic back to physical 2D chemical fragments, independently verifying the importance of the quinazoline/pyrimidine core in EGFR binding.

Virtual Screening Engine: A deployment-ready function that ingests novel SMILES strings, processes their features through the trained pipeline, and outputs predicted IC50 values.

📊 Key Results
Predictive Performance: The tuned Random Forest model achieved an R² > 0.51 and an RMSE < 0.59 on unseen test data, providing a statistically sound baseline for early-stage virtual screening.

Chemical Logic Validated: Feature importance analysis revealed that the model correctly prioritized specific nitrogen-containing aromatic rings (e.g., Morgan Bit 489) over basic bulk properties (like LogP), aligning with known rational drug design principles for kinase hinge-region binding.

Real-World Validation: When exposed to novel, unseen compounds, the model successfully differentiated between a highly potent, FDA-approved EGFR inhibitor and an inactive negative control:

Gefitinib (Cancer Drug): Predicted IC50 ~ 29 nM (Highly Active)

Aspirin (Painkiller): Predicted IC50 ~ 52,000 nM (Inactive/Noise)

📁 Repository Structure
Plaintext
AI-Anticancer-Drug-Discovery/
│
├── data/
│   └── final_ml_dataset.csv          # Cleaned, standardized bioactivity data
│
├── models/
│   ├── rf_tuned_model.pkl            # Serialized Random Forest model
│   └── feature_selector.pkl          # Serialized variance threshold filter
│
├── figures/
│   ├── feature_importance.png        # Bar chart of top AI decision factors
│   └── bit_489_fragment.png          # 2D RDKit render of the top structural feature
│
├── Anticancer_AI_Pipeline.ipynb      # The complete Jupyter/Colab Notebook workflow
└── README.md
🚀 How to Run (Quick Start)
You can run this entire pipeline directly in your browser using Google Colab, with no local setup required.

Clone this repository or open Anticancer_AI_Pipeline.ipynb directly in Google Colab.

Install the required dependencies in the first cell:

Bash
pip install chembl_webresource_client rdkit pandas numpy scikit-learn matplotlib seaborn
Run the notebook sequentially to fetch live data, train the model, and launch the virtual screening engine.

🛠️ Tools & Stack
Data Gathering: chembl_webresource_client

Cheminformatics: rdkit (SMILES parsing, Morgan Fingerprints, Descriptor calculation, 2D drawing)

Machine Learning: scikit-learn (Random Forest, Hyperparameter Tuning, Variance Thresholding)

Data Manipulation & Visualization: pandas, numpy, matplotlib, seaborn

⏭️ Future Work
Integrate 3D conformational data or docking scores (e.g., AutoDock Vina) to supplement 2D fingerprints.

Expand the dataset to include multi-kinase profiling (e.g., predicting EGFR vs. HER2 selectivity).

Experiment with deep learning architectures (e.g., Graph Neural Networks using PyTorch Geometric) for potentially higher predictive accuracy.

*** Developed as a portfolio project demonstrating the intersection of data engineering, machine learning, and computational chemistry.
