# Robotics and Computer Integrated Manufacturing

A computer vision and deep learning project by Noble Singh for automated weld seam classification in robotic manufacturing. Using transfer learning with MobileNetV2, the pipeline classifies weld seam images into four categories (`seam1`, `seam2`, `seam3`, `seam4`), evaluates performance with a confusion matrix, and measures seam width using OpenCV edge detection.

## Dataset

* **Images:** 2,000 weld seam images (500 images per class) organized under `training dataset` across four seam categories
* **Reference Labels:** Corresponding color labeled reference images in `label color folder`
* **Research Context:** Accompanying reference paper (`1-s2.0-S073658451830406X-main.pdf`)

## Technology Stack

* **Language:** Python
* **Deep Learning:** TensorFlow, Keras, TensorFlow Hub (MobileNetV2 feature extractor)
* **Computer Vision:** OpenCV (`cv2`)
* **Data and Evaluation:** Scikit-learn, Pandas, NumPy, Matplotlib, Seaborn

## Results

The MobileNetV2 transfer learning model reaches up to 98.75% validation accuracy across the four weld seam classes after 21 training epochs, with per class performance verified through a confusion matrix.

## Installation and Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/NobleSingh/WeldVision-Robotics.git
   cd WeldVision-Robotics
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Ensure `training dataset` and `label color folder` are in the project root, then open `main.ipynb` in Jupyter Notebook or JupyterLab and run all cells.

## Author

**Noble Singh**
Computer Engineering Graduate, Guru Nanak Dev University, Amritsar
* GitHub: [NobleSingh](https://github.com/NobleSingh)
* LinkedIn: [Noble Singh](https://www.linkedin.com/in/noble-singh-6248aa295)
* Email: noblesingh2003@gmail.com

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
