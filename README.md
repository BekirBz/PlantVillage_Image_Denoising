# PlantVillage Image Denoising

This project applies **image denoising** techniques to the [PlantVillage dataset](https://github.com/spMohanty/PlantVillage-Dataset) to enhance plant disease images by removing noise.  
It was developed as part of coursework to explore **deep learning–based denoising** pipelines, evaluate model performance, and store results for further classification tasks.

---

## Project Overview

- **Goal**: Improve image quality by removing noise while preserving disease-relevant details.
- **Dataset**: PlantVillage (colored leaf images of healthy and diseased plants).
- **Approach**:
  - Add artificial noise to plant images.
  - Train a denoising model to reconstruct clean images.
  - Save denoised outputs for further analysis.
- **Framework**: Implemented in Python using Jupyter Notebook.

---

## Repository Structure

```
PlantVillage-Bekir/
├── denoised_outputs/              # Model output images (basic denoising)
├── denoised_outputs_combined/     # Combined / processed outputs
├── denoised_outputs_mlp/          # MLP-based denoising outputs
├── PlantVillage/                  # Original dataset images
├── Plant_Images_Denoising.ipynb   # Main notebook (training & inference)
├── train_losses.csv               # Training loss log
└── .gitignore
```

---

## 🛠 Requirements

Install dependencies before running the notebook:

```bash
pip install numpy pandas matplotlib opencv-python tensorflow keras scikit-learn
```

---

## How to Run

1. **Clone the repository**:
   ```bash
   git clone https://github.com/<your-username>/PlantVillage_Image_Denoising.git
   cd PlantVillage_Image_Denoising
   ```

2. **Open the notebook**:
   ```bash
   jupyter notebook Plant_Images_Denoising.ipynb
   ```

3. **Run all cells**:
   - Loads the dataset.
   - Adds noise to images.
   - Trains the denoising model.
   - Saves outputs into `denoised_outputs`, `denoised_outputs_combined`, and `denoised_outputs_mlp`.

---

## Outputs

- **`denoised_outputs/`**: Standard CNN-based denoising results.
- **`denoised_outputs_combined/`**: Post-processed / combined results.
- **`denoised_outputs_mlp/`**: Results from an MLP-based denoising architecture.

Example (Before vs After):

| Noisy Image                | Denoised Image                   |
|----------------------------|----------------------------------|
| ![Noisy](sample_noisy.png) | ![Denoised](sample_denoised.png) |

---

## Training Log

The `train_losses.csv` file contains epoch-wise training loss values for analysis and visualization.

---

## Possible Improvements

- Test with **UNet** or **DnCNN** architectures for improved denoising.
- Apply noise models closer to real-world conditions.
- Benchmark performance with PSNR/SSIM metrics.
- Fine-tune on specific plant diseases for higher classification accuracy after denoising.

---

## Author

**Bekir Bozoklar**  
University of Europe for Applied Sciences – Software Engineering (M.Sc.)
