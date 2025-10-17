#  Tree Leaf Recognition using ResNet50

##  Overview
This project focuses on classifying tree leaf images using a pretrained ResNet50 deep learning model. The model is trained, validated, and tested entirely in **Google Colab**, using a dataset of tree leaves categorized by species. The goal is to automatically identify tree species from leaf images to support biodiversity research and plant classification.

---

##  Objectives
- Develop a CNN-based image classifier for tree leaf identification.
- Use transfer learning with ResNet50 to achieve high accuracy.
- Train and evaluate the model in **Google Colab**.
- Generate accuracy and loss plots for performance analysis.

---

## Dataset
- Dataset: [Add your dataset name or link here]
- Structure:dataset/ ├── train/ ├── val/ └── test/
- 
- Each folder contains class-wise subfolders for tree species.
---

## Model Details
- **Model:** ResNet50 (pretrained on ImageNet)
- **Framework:** TensorFlow / Keras
- **Optimizer:** Adam
- **Loss Function:** Categorical Crossentropy
- **Epochs:** 15 (can be adjusted)
- **Metrics:** Accuracy, Loss

---

## Implementation Steps
1. Mount Google Drive and load dataset  
2. Unzip and prepare data  
3. Apply preprocessing and augmentation  
4. Load pretrained ResNet50 model  
5. Compile and train the model  
6. Plot accuracy and loss curves  
7. Evaluate on test dataset  

---

## Results
| Metric | Value |
|--------|--------|
| Training Accuracy | [Add value]% |
| Validation Accuracy | [Add value]% |
| Test Accuracy | [Add value]% |

### Training Graphs
![Accuracy Plot](results/accuracy_plot.png)
![Loss Plot](results/loss_plot.png)

---

## How to Run
1. Open [Google Colab](https://colab.research.google.com/)  
2. Upload the `Tree_Leaf_Recognition.ipynb` notebook  
3. Upload or mount your dataset from Google Drive  
4. Run all cells sequentially  
5. View results and saved plots  

---

## 👩‍💻 Author
**names **  
Project: *Tree Leaf Recognition using Transfer learning*  
GitHub: [your GitHub username]
