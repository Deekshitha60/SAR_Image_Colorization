# SAR_Image_Colorization
Deep Learning-based SAR to Optical Image Colorization using CNN and Python.
# SAR Image Colorization for Comprehensive Insight Using Deep Learning Model

## Project Overview

Synthetic Aperture Radar (SAR) images are widely used in remote sensing because they can capture Earth's surface during day and night and under different weather conditions.

However, SAR images are generally represented in grayscale, making geographical features difficult to interpret.

This project aims to convert grayscale SAR images into optical-style RGB color images using Deep Learning techniques, improving the visual understanding of satellite imagery.

## Objectives

- Convert grayscale SAR images into optical-style color images.
- Extract important spatial features using CNN.
- Improve the visual interpretation of satellite images.
- Compare generated images with corresponding optical reference images.
- Explore applications in disaster management, agriculture and environmental monitoring.

## Technologies Used

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Matplotlib
- Google Colab
- Convolutional Neural Network (CNN)

## Methodology

1. Collect paired SAR and optical satellite images.
2. Resize images to 128 × 128 pixels.
3. Normalize the image data.
4. Feed grayscale SAR images into the trained CNN model.
5. Generate optical-style RGB images.
6. Compare predicted outputs with actual optical images.
7. Evaluate the generated results.

## Results

The implemented CNN model generates optical-style color images from grayscale SAR inputs.

The reported matched percentage in the mini-project report is 49.67%.

The predicted output preserves major structural patterns, although some fine details and color accuracy differ from the actual optical image.

## Applications

- Disaster management
- Flood monitoring
- Agriculture
- Environmental monitoring
- Urban planning
- Land-use and land-cover analysis

## Project Team

- G. Deekshitha
- M. Yamini
- B. Bhavani Manikanta
- K. Harshavardhan

**Department:** Electronics and Communication Engineering  
**University:** Anurag University  
**Academic Year:** 2026–2027

## Project Guide

Dr. V. Vinay Kumar  
Assistant Professor, Department of ECE

## Future Scope

- Improve color accuracy using advanced deep learning models.
- Explore Pix2Pix-based image-to-image translation.
- Improve speckle noise reduction.
- Evaluate performance using PSNR, SSIM and MAE.
- Develop a user-friendly application for SAR image colorization.

## License

See the repository license for usage and distribution terms.
