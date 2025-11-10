## # Purpose and Scope 


## # Trainging Pipeline Overview

The Model Trading pipeline transforms raw query-product pairs into production-ready search artifacts through a multi-stage process involving tow distinct model fine-tuning operations and subsequent embedding generation.


## # Training Data Stucture
The traininig pipeline uses two distinct datasets for fine-tuning the Sentence Transformer and FLAN-T5 models respectively.


## #Sentence Trasfromer Training Dataset
The dataset contains natural language queries paired with full product metadata including title, brand, features, specifications and descriptive text. Each positive pair represents a relevant query product match used to train the sematic similarity model.