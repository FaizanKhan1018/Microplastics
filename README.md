# 🧪 Microplastic Retention Efficiency – Deep Learning & Morphology-Aware Filtration

## 📌 Overview
This project presents a **deep learning and physics-informed framework** for analyzing and improving the **retention efficiency of microplastic morphologies (beads, fibers, fragments)** in filtration grids.  

We designed a **customized U-Net segmentation model** to classify microplastic particles in SEM images and coupled it with a **Physics-Informed Neural Network (PINN)** that incorporates hydrodynamic constraints such as **drag force** and **Reynolds number**.  

Our results show that:
- **Horizontal grids** are most effective for bead capture,  
- **Vertical grids** work best for fibers,  
- **Multi-orientation grids** improve fragment retention,  
- Smaller pore sizes increase retention efficiency across all morphologies.  

This hybrid deep learning + physics approach provides a **scalable, interpretable, and sustainable method** for mitigating microplastic pollution in wastewater treatment systems.  

---

## 🔬 Research Paper
📄 *A Study on Retention Efficiency of Filtration Grids for Microplastic Morphologies Using Deep Learning and Morphology-Aware Design*  
Accepted at **ICCSP 2025 (11th International Conference on Communication and Signal Processing)**  

---

## ⚙️ Methodology

### 1. **Datasets**
- **SEM Microplastic Dataset** [Mendeley Data, 2022]  
- **Wastewater Microplastic Dataset**  
- Combined using **transfer learning** to improve generalization across morphologies.  

### 2. **Preprocessing**
- Images resized to **256×256** pixels.  
- Normalized to [0,1].  
- Data Augmentation: rotations, flips, scaling for morphological variability.  

### 3. **Segmentation (U-Net)**
- Modified U-Net with:
  - Residual connections
  - Batch normalization
  - Skip connections  
- Output: Binary masks of beads, fibers, and fragments.  

### 4. **Physics-Informed Neural Network (PINN)**
- Inputs: Area, perimeter, circularity, drag force, Reynolds number.  
- Custom loss: Combines data-driven learning with **fluid dynamics equations**.  
- Output: Retention probability `[0,1]`.  

### 5. **Uncertainty Quantification**
- **Monte Carlo dropout** during inference to estimate confidence intervals.  

---

## 📊 Results

| Metric              | U-Net Segmentation | PINN Prediction |
|---------------------|--------------------|-----------------|
| Mean IoU            | 0.7428             | -               |
| Dice Coefficient    | 0.8396             | -               |
| Mean Accuracy       | 95.1%              | -               |
| Final Training Loss | -                  | 0.0058          |
| Validation Loss     | -                  | 0.0044          |
| MAE                 | -                  | ~0.03           |

✅ High segmentation accuracy with morphology-specific retention insights.  
✅ Physically consistent predictions with low error and high interpretability.  

---

## 📌 Key Contributions
- Introduced **morphology-specific retention analysis** using deep learning.  
- Combined **U-Net segmentation** with **physics-informed neural networks**.  
- Quantified **uncertainty in predictions** for reliability.  
- Proposed **grid orientation strategies** for practical filtration design.  

---

## 🛠️ Tech Stack
- **Languages:** Python  
- **Libraries:** TensorFlow / Keras, NumPy, Pandas, Matplotlib, OpenCV, Seaborn  
- **Tools:** Jupyter Notebook, Docker (for reproducibility), GitHub  
- **ML Concepts:** U-Net, PINN, Monte Carlo Dropout, Transfer Learning  

---

## 📸 Figures
- Filtration grid images  
- Microplastic morphology classification (beads, fibers, fragments)  
- U-Net architecture  
- Retention probability vs Reynolds number plots  

*(Add screenshots/plots from your paper here for better visualization)*  

---

## 🚀 How to Run
1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/microplastic-retention.git
   cd microplastic-retention
