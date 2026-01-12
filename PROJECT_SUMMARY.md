# Skin Cancer Detection Web Application - Project Summary

## 📋 Project Overview

A professional, client-server web application for skin lesion analysis using deep learning. This system uses a pre-trained MobileNetV2 model to classify skin lesions into three categories: **Benign**, **Malignant**, and **Normal**.

## 🎯 Key Features

- **Professional Medical-Themed UI**: Clean, responsive, and intuitive interface
- **Real-Time Image Analysis**: Upload skin lesion images and receive instant AI-powered predictions
- **Comprehensive Results**: View prediction results with confidence scores and probability distributions
- **Drag & Drop Support**: Easy image upload functionality
- **Image Preview**: Preview uploaded images before analysis
- **Educational Disclaimer**: Clear disclaimer emphasizing educational use only

## 📁 Project Files Structure

```
Skin_cancer_website/
│
├── app.py                      # Flask backend server (main application)
├── requirements.txt            # Python dependencies
├── README.md                   # Complete project documentation
├── PROJECT_SUMMARY.md          # This file - project overview
├── test_model_load.py          # Model loading test script
│
├── templates/
│   └── index.html             # Main HTML frontend template
│
├── static/
│   ├── style.css              # Professional CSS styling
│   └── script.js              # Frontend JavaScript logic
│
├── uploads/                    # Temporary upload directory (auto-created)
│
└── skin_cancer_mobilenetv2.h5 # Model file (should be in Downloads folder)
```

## 🔧 Technical Stack

### Backend
- **Framework**: Flask 2.3.3
- **AI/ML**: TensorFlow 2.20.0, Keras
- **Image Processing**: OpenCV 4.11.0
- **Data Processing**: NumPy 1.24.3
- **CORS**: Flask-CORS 4.0.0

### Frontend
- **HTML5**: Semantic markup
- **CSS3**: Modern, responsive design with medical theme
- **JavaScript**: Vanilla JS (ES6+)

### Model
- **Architecture**: MobileNetV2 (pre-trained)
- **Input Size**: 224x224 pixels (RGB)
- **Output Classes**: 3 (Benign, Malignant, Normal)
- **Model Size**: ~25.76 MB
- **Layers**: 158

## 🚀 Quick Start

### 1. Installation
```bash
pip install -r requirements.txt
```

### 2. Model Configuration
Ensure the model file is at:
```
C:\Users\mani8\Downloads\skin_cancer_mobilenetv2 (1).h5
```

Or set environment variable:
```bash
set MODEL_PATH=path\to\your\model.h5
```

### 3. Run Application
```bash
python app.py
```

### 4. Access Application
Open browser: `http://localhost:5000`

## 🧪 Testing

### Test Model Loading
```bash
python test_model_load.py
```

This will verify:
- TensorFlow installation
- Keras availability
- Model file existence
- Model loading capability
- Model input/output shapes

## 📊 Model Information

- **Input Shape**: (None, 224, 224, 3)
- **Output Shape**: (None, 3)
- **Preprocessing**: 
  - RGB conversion (OpenCV BGR → RGB)
  - Resize to 224x224
  - Normalize to [0, 1] range
  - Batch dimension expansion

## 🔌 API Endpoints

### `GET /`
Returns the main web interface.

### `POST /predict`
Accepts image upload and returns prediction.

**Request**: multipart/form-data with `image` field

**Response**:
```json
{
  "result": "Benign",
  "confidence": 0.95,
  "probabilities": {
    "Benign": 0.95,
    "Malignant": 0.03,
    "Normal": 0.02
  },
  "success": true
}
```

### `GET /health`
Health check endpoint.

**Response**:
```json
{
  "status": "healthy",
  "model_loaded": true
}
```

## ⚠️ Important Notes

### Model Class Labels Order
The class labels in `app.py` are set as:
```python
CLASS_LABELS = ["Benign", "Malignant", "Normal"]
```

**IMPORTANT**: This order must match your model's output layer indices (0, 1, 2). If your model was trained with a different order, adjust this accordingly.

### Model Path Configuration
Default model path is:
```python
MODEL_PATH = r"C:\Users\mani8\Downloads\skin_cancer_mobilenetv2 (1).h5"
```

To use a different path, set the `MODEL_PATH` environment variable.

## 📝 Project Status

✅ **Completed Features**:
- Backend Flask server with error handling
- Frontend with professional medical-themed UI
- Image upload and preprocessing
- Model inference integration
- Results display with confidence scores
- Educational disclaimer
- Health check endpoint
- Comprehensive documentation

## 🎓 Academic Use

This project is suitable for:
- Final-year engineering project submissions
- Academic demonstrations and presentations
- Viva presentations
- Research and educational purposes

## ⚠️ Disclaimer

**This application is for EDUCATIONAL and ACADEMIC PURPOSES ONLY.**

- NOT a substitute for professional medical diagnosis
- Results should NOT be used for medical decisions
- Always consult qualified healthcare professionals
- Intended for research and educational demonstration only

## 🐛 Troubleshooting

### Model Not Loading
1. Verify model file exists at specified path
2. Check file permissions
3. Verify TensorFlow version compatibility
4. Run `test_model_load.py` to diagnose issues

### Server Errors
- Check console output for detailed error messages
- Verify all dependencies are installed
- Ensure port 5000 is not in use

### Image Processing Issues
- Supported formats: PNG, JPG, JPEG, GIF, BMP
- Maximum file size: 10MB
- Ensure image is not corrupted

## 📞 Support

For issues or questions:
1. Check the README.md for detailed documentation
2. Run test_model_load.py to verify setup
3. Check server console for error messages
4. Verify all dependencies are correctly installed

---

**Project Name**: Skin Cancer Detection Web Application  
**Version**: 1.0  
**Last Updated**: 2026  
**Status**: Production Ready

