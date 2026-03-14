# 🧠 Imagin -- Muffin vs Chihuahua Classifier

A **data-centric AI project** developed for the **3LC X Sphere Hive AI
Hackathon**.

The goal of this project is to build an image classifier that
distinguishes between **muffins 🧁 and chihuahuas 🐕** using a
**ResNet‑18 model**, while improving performance through **data‑centric
techniques** instead of modifying the model architecture.

------------------------------------------------------------------------
# Check releases for the Model zip file 

 link : https://github.com/creed-labs/Imagin/releases/tag/beta_v.1
 
------------------------------------------------------------------------

# 👥 Team

**Team Name:** Creed

### Team Leader

-   Ibrahim Shah

### Team Members

-   Ibrahim Shah\
-   Jithinkrishnan V\
-   Mohammad Alif\
-   Yusuf Suhail

------------------------------------------------------------------------

# 🎯 Project Objective

The task is to build a binary image classifier that predicts whether an
image is:

  Label   Class
  ------- -----------
  0       Chihuahua
  1       Muffin

Model architecture used:

    ResNet‑18

Instead of changing the model architecture, accuracy was improved by
**improving the dataset quality**.

------------------------------------------------------------------------

# 📊 Dataset

  -----------------------------------------------------------------------
  Dataset                             Description
  ----------------------------------- -----------------------------------
  Train                               100 labeled images (50 muffins + 50
                                      chihuahuas) + 3579 unlabeled images

  Validation                          1000 labeled images

  Test                                1184 hidden images
  -----------------------------------------------------------------------

Unlabeled images were progressively labeled using **3LC dashboard
insights and embeddings**.

------------------------------------------------------------------------

# 🔄 Data‑Centric Workflow

The project followed an iterative workflow:

    Train → Analyze → Label → Retrain

Steps:

1.  Train model with initial labeled data
2.  Analyze predictions in the **3LC Dashboard**
3.  Inspect embeddings and confidence scores
4.  Label useful unlabeled samples
5.  Retrain the model
6.  Repeat until accuracy improves

------------------------------------------------------------------------

# 🚀 Steps Taken to Improve Accuracy

### 1. Verification of Initial Labels

The initial **50 muffin and 50 chihuahua images** were manually checked
to ensure correct labeling.

### 2. Relabeling Low‑Confidence Undefined Samples

Images with **low confidence predictions** and undefined labels were
inspected and labeled correctly.

### 3. Correction of High‑Confidence Incorrect Predictions

Samples predicted with **high confidence but incorrect labels** were
manually corrected.

### 4. Increasing Weight of Informative Samples

Correct samples with low confidence were assigned higher training
importance:

    weight = 1.2

### 5. Handling Low‑Quality Images

Blurry or hard‑to‑recognize images were assigned reduced weights:

    weight = 0.5 – 0.8

This limited their negative impact on training.

------------------------------------------------------------------------

# ⚖️ Sample Weight Strategy

  Image Type                     Weight
  ------------------------------ ------------
  Clear correct samples          1.0
  Hard but informative samples   1.2
  Slightly noisy samples         0.5 -- 0.8
  Undefined samples              0

------------------------------------------------------------------------

# 🤖 Model

Model Architecture:

    ResNet‑18

Characteristics:

-   Trained from scratch
-   Binary classifier
-   Softmax confidence output

------------------------------------------------------------------------

# 🛠 Tools & Technologies

-   Python
-   PyTorch
-   3LC Data‑Centric AI Platform
-   UMAP embeddings
-   Kaggle

------------------------------------------------------------------------

# 📂 Project Structure

    Imagin/
    │
    ├── train.py
    ├── predict.py
    ├── register_tables.py
    ├── config.yaml
    ├── submission.csv
    │
    ├── data/
    │   ├── train/
    │   ├── val/
    │   └── test/
    │
    └── README.md

------------------------------------------------------------------------

# ⚙️ How to Run

### Install dependencies

    pip install 3lc torch torchvision joblib pytz umap-learn

### Register dataset

    python register_tables.py

### Train model

    python train.py

### Generate predictions

    python predict.py

This generates:

    submission.csv

------------------------------------------------------------------------

# 📈 Results

Data‑centric improvements increased model performance:

    Initial training → ~70–76%
    After relabeling samples → ~82–86%
    After weighting adjustments → ~88–92%

------------------------------------------------------------------------

# 🔗 Repository

GitHub Repository:

https://github.com/creed-labs/Imagin.git

------------------------------------------------------------------------

# 📚 Key Learning

This project demonstrates the importance of **data‑centric AI**.

Key takeaways:

-   Improving **data quality** can significantly improve model
    performance
-   **Active learning** speeds up labeling
-   **Embeddings visualization** helps detect mislabeled samples
-   **Sample weighting** improves difficult predictions
