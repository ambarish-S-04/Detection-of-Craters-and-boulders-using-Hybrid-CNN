
# Craters and Boulders Detection using Hybrid CNN (FocusNet)

![Python](https://img.shields.io/badge/python-3.8%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?logo=PyTorch&logoColor=white)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-CNN%2BAttention-green)
![Status](https://img.shields.io/badge/status-active-brightgreen)

This repository contains the implementation of **FocusNet**, a hybrid CNN architecture designed for **lunar surface segmentation**. The model integrates **attention mechanisms** into an encoder–decoder framework to accurately detect **craters, boulders, and other geological features** in satellite imagery of the Moon.  

---

## 📂 Project Structure

```
├── __pycache__/             # Compiled cache files
├── data_preparation/        # Scripts for preprocessing and augmentation
├── data_processed/          # Preprocessed and ready-to-train datasets
├── dataset/                 # Raw dataset (lunar surface images + masks)
├── models/                  # Model architectures (FocusNet, U-Net, etc.)
│
├── dataloader.py            # Custom PyTorch dataloader
├── Epoch20.py               # Example script for 20-epoch training run
├── load_model.py            # Load saved model weights for inference
├── main.py                  # Main training and evaluation entry point
├── maintest.py              # Quick test script for model inference
├── train.py                 # Training pipeline script
│
├── model_epoch_1.pth        # Saved checkpoint (epoch 1)
├── model_epoch_2.pth        # Saved checkpoint (epoch 2)
├── model_epoch_20.pth       # Saved checkpoint (epoch 20)
```

---

## ⚙️ Methodology

1. **Data Preparation**
   - Raw lunar imagery is stored in `/dataset`
   - Preprocessing (`data_preparation/`) applies:
     - Normalization (0–1 scaling)
     - Data augmentation (rotation, flips, scaling, brightness adjustment)
   - Final processed data stored in `/data_processed`

2. **Model Architecture (FocusNet)**
   - Encoder–decoder backbone (inspired by U-Net)
   - **Attention blocks** (spatial + channel attention) for feature refinement
   - **Residual connections** to stabilize training

3. **Training**
   - Loss: **Binary Cross-Entropy + Dice Loss**
   - Optimizer: **Adam**
   - Early stopping enabled
   - GPU acceleration supported

4. **Evaluation Metrics**
   - **IoU (Intersection over Union)**
   - **F1 Score**

---

## 🚀 Installation & Usage

### 1. Clone the repository
```bash
git clone https://github.com/your-username/craters-boulders-detection.git
cd craters-boulders-detection
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Prepare the dataset
Place your raw lunar images and segmentation masks in:
```
/dataset/images
/dataset/masks
```

Preprocess and augment data:
```bash
python data_preparation/preprocess.py
```

### 4. Train the model
```bash
python train.py --epochs 20 --batch_size 16 --data ./data_processed
```

### 5. Run evaluation
```bash
python main.py --model ./model_epoch_20.pth --data ./data_processed
```

### 6. Quick inference on test images
```bash
python maintest.py --input ./dataset/images/sample.png --model ./model_epoch_20.pth
```

---

## 📊 Results

- **FocusNet** outperforms U-Net, FCN, SegNet, and Mask R-CNN in lunar segmentation tasks.  
- Robust to overlapping textures and noisy inputs.  
- Stable training convergence without overfitting.  

Sample outputs and metrics are stored in `/results` (add screenshots/graphs here if available).
