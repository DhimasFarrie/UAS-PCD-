# UNESA Cyber CCTV Analytics — Image Enhancement & Analytics System

**UNESA Cyber CCTV Analytics** is a web-based image processing application developed to improve CCTV image quality through digital image processing techniques.

Built with Python, OpenCV, and Streamlit, the application processes CCTV videos and images using noise reduction, image filtering, contrast enhancement, and sharpening techniques. It also provides quantitative image quality evaluation and historical analytics to help users analyze processing results.

## Key Features

### 1. CCTV Image & Video Upload
- Upload CCTV images in JPG, JPEG, and PNG formats.
- Upload CCTV videos in MP4, AVI, and MOV formats.
- Automatically extract up to 10 frames from uploaded videos.
- Convert input images into grayscale for further processing.
- Organize uploaded data into separate project records.

### 2. Noise Reduction & Image Filtering
Simulate image degradation and evaluate different noise reduction techniques.

- **Gaussian Noise** — Simulates random intensity variations in image pixels.
- **Salt & Pepper Noise** — Simulates random black and white pixel disturbances.
- **Median Filter** — Reduces impulse noise while preserving edges.
- **Gaussian Filter** — Smooths images to reduce noise.
- **Hybrid Filtering** — Combines Gaussian and Median filters in different processing sequences.

Available filtering methods:
- Median
- Gaussian
- Gaussian - Median (Hybrid A)
- Median - Gaussian (Hybrid B)

### 3. CCTV Image Enhancement
Improve image visibility and object details through image enhancement techniques.

- **CLAHE (Contrast Limited Adaptive Histogram Equalization)** — Enhances local contrast and improves visibility in dark image regions.
- **Unsharp Masking** — Sharpens image details and emphasizes object edges.
- Adjustable CLAHE Clip Limit.
- Adjustable Sharpening Strength.

### 4. Image Quality Evaluation

The application provides quantitative metrics to evaluate image processing results.

| Metric | Description |
|---|---|
| MSE (Mean Squared Error) | Measures the average squared pixel differences between the original and filtered images. |
| PSNR (Peak Signal-to-Noise Ratio) | Measures the reconstruction quality of the processed image in decibels (dB). |
| RMS Contrast | Measures image contrast using pixel intensity standard deviation. |
| Shannon Entropy | Measures the information content and intensity distribution of an image. |
| Edge Density | Measures the percentage of detected edge pixels using Canny Edge Detection. |

### 5. Historical Analytics & Visualization
- Store image processing configurations and evaluation results.
- Maintain project-based processing history.
- Display quantitative evaluation results in tables.
- Compare original, noisy, filtered, and enhanced images.
- Review processing parameters and image resolution.
- Delete previously stored project records.

## Application Workflow

```text
CCTV Image / Video Upload
          |
          v
   Frame Extraction
          |
          v
    Grayscale Conversion
          |
          v
    Processing Scenario
       /          \
      v            v
 Noise Simulation  Direct Enhancement
      |            |
      v            |
 Image Filtering   |
      |            |
      +------------+
           |
           v
     CLAHE Enhancement
           |
           v
      Image Sharpening
           |
           v
   Image Quality Evaluation
           |
           v
    SQLite Data Storage
           |
           v
   Historical Analytics
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| OpenCV | Image processing, frame extraction, filtering, and edge detection |
| NumPy | Numerical operations and pixel manipulation |
| Streamlit | Interactive web application and dashboard |
| Matplotlib | Data visualization |
| SQLite | Storage for project records and image analytics |
| Pillow | Image handling support |

## Project Structure

```text
UAS-PCD/
├── .streamlit/
│   └── config.toml
├── core/
│   ├── database.py
│   ├── metrics.py
│   └── processing.py
├── data/
│   ├── db/
│   │   └── cctv_analytics.db
│   ├── temp_frames/
│   └── output_frames/
├── app.py
└── README.md
```

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/USERNAME/CCTV_Image_Enhancement_System.git
cd CCTV_Image_Enhancement_System
```

Replace `USERNAME` with the GitHub account that owns the repository.

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment.

**Windows (PowerShell):**

```powershell
.\venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install streamlit opencv-python numpy matplotlib
```

### 4. Run the Application

```bash
streamlit run app.py
```

Open the application in your browser:

```text
http://localhost:8501
```

## How to Use

1. Open the application dashboard.
2. Upload a CCTV image or video through the upload menu.
3. For video input, extract up to 10 frames automatically.
4. Navigate to the image processing menu.
5. Select a processing scenario:
   - **Scenario A:** Noise simulation and filtering evaluation.
   - **Scenario B:** Direct CCTV image enhancement.
6. Adjust filtering, CLAHE, and sharpening parameters.
7. Run the image processing pipeline.
8. Review the processed images and quantitative evaluation results.
9. Access historical analytics to compare previous processing projects.

## Image Processing Methods

The system implements several digital image processing techniques:

| Processing Stage | Method |
|---|---|
| Image Preparation | Grayscale Conversion |
| Noise Simulation | Gaussian Noise, Salt & Pepper Noise |
| Noise Reduction | Median, Gaussian, Hybrid Filtering |
| Contrast Enhancement | CLAHE |
| Image Sharpening | Unsharp Masking |
| Edge Detection | Canny Edge Detection |
| Quality Evaluation | MSE, PSNR, Contrast, Entropy, Edge Density |

## Database Design

The application uses SQLite to store project information and image processing analytics.

**Main Tables:**

- `tb_proyek` — Stores project information, uploaded video or image names, and upload timestamps.
- `tb_analitik` — Stores frame information, processing parameters, image quality metrics, and output image paths.

Each analytics record is associated with a project through a foreign key relationship.

## Limitations

- Video processing extracts a maximum of 10 frames per uploaded video.
- Processing is performed on grayscale images.
- MSE and PSNR are calculated by comparing the original image with the filtered image.
- Contrast, Entropy, and Edge Density are calculated from the final enhanced image.
- The system focuses on image quality enhancement and analytics, not real-time CCTV streaming or automatic facial and license plate recognition.

## License

This project was developed for academic purposes as part of a Digital Image Processing (Pengolahan Citra Digital) course at Universitas Negeri Surabaya (UNESA).
