# Camouflaged Object Detection (COD) Web Application

A fully automated web application for detecting camouflaged objects in images using an ensemble of advanced AI models including SINetV2, YOLOv8, SAM, and Gemini AI for intelligent object identification.

## 🚀 Features

- **Multi-Model Ensemble**: Combines SINetV2, YOLOv8, and SAM for comprehensive detection
- **Real-Time Sensitivity Control**: Live slider updates via WebSocket connections
- **Intelligent Object Identification**: Uses Google Gemini AI to name detected objects
- **Automatic Image Analysis**: Analyzes image difficulty and texture complexity
- **Responsive UI**: Modern React interface with dark theme and real-time updates
- **WebSocket Support**: Live updates without page refresh
- **Comprehensive Metrics**: Processing time, confidence scores, and performance analytics

## 🏗️ Architecture

```
COD Application
├── Backend (FastAPI + Python)
│   ├── Multiple AI Models (SINetV2, YOLOv8, SAM)
│   ├── Ensemble Processing Logic
│   ├── Gemini API Integration
│   ├── WebSocket Real-time Updates
│   └── Image Processing & Analysis
└── Frontend (React + TypeScript)
    ├── Image Upload with Drag & Drop
    ├── Live Sensitivity Control
    ├── Real-time Results Display
    └── Performance Metrics Dashboard
```

## 📋 Prerequisites

- Python 3.8+
- Node.js 16+
- CUDA-capable GPU (recommended)
- Google Gemini API Key (optional, for object naming)

## 🛠️ Installation

### Backend Setup

1. **Navigate to backend directory:**
   ```bash
   cd backend
   ```

2. **Create virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Setup environment variables:**
   ```bash
   cp .env.example .env
   # Edit .env and add your Gemini API key
   ```

5. **Download model weights:**
   - YOLOv8 will auto-download
   - SAM model will auto-download (2.5GB)
   - SINetV2: Place your trained weights in `./models/SINetV2.pth`

### Frontend Setup

1. **Navigate to frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

## 🚀 Running the Application

### Start Backend Server
```bash
cd backend
python main.py
```
Backend will start on http://localhost:8000

### Start Frontend Development Server
```bash
cd frontend
npm start
```
Frontend will start on http://localhost:3000

## 📖 Usage

1. **Upload Image**: Drag and drop or click to upload an image
2. **Automatic Processing**: The system automatically:
   - Analyzes image difficulty
   - Runs all models simultaneously
   - Applies ensemble logic
   - Identifies objects using Gemini AI
3. **Adjust Sensitivity**: Use the live slider to adjust detection sensitivity
4. **View Results**: See detected objects with confidence scores and model sources

## 🔧 Configuration

### Environment Variables (.env)

```env
# API Keys
GEMINI_API_KEY=your_gemini_api_key_here

# Server Configuration
HOST=localhost
PORT=8000

# Model Configuration
SINETV2_MODEL_PATH=./models/SINetV2.pth
YOLO_MODEL_PATH=yolov8n.pt
SAM_MODEL_PATH=./models/sam_vit_h_4b8939.pth

# Detection Settings
DEFAULT_CONFIDENCE_THRESHOLD=0.5
DEFAULT_IOU_THRESHOLD=0.5

# Ensemble Weights
ENSEMBLE_WEIGHTS_SINET=0.4
ENSEMBLE_WEIGHTS_YOLO=0.3
ENSEMBLE_WEIGHTS_SAM=0.3
```

## 📊 API Endpoints

### REST API
- `POST /upload` - Upload and process image
- `POST /update-sensitivity` - Update detection sensitivity
- `GET /session/{session_id}` - Get session information
- `DELETE /session/{session_id}` - Cleanup session
- `GET /models/status` - Get model loading status

### WebSocket
- `WS /ws/{session_id}` - Real-time sensitivity updates

## 🧠 AI Models

### SINetV2
- **Purpose**: Camouflaged object detection
- **Specialization**: Detecting objects that blend with backgrounds
- **Weight**: 40% in ensemble

### YOLOv8
- **Purpose**: General object detection
- **Specialization**: Fast and accurate object detection
- **Weight**: 30% in ensemble

### SAM (Segment Anything Model)
- **Purpose**: Precise segmentation
- **Specialization**: High-quality masks and boundaries
- **Weight**: 30% in ensemble

### Gemini AI
- **Purpose**: Object identification
- **Function**: Names detected objects intelligently

## 🎯 Ensemble Logic

The application uses intelligent ensemble fusion:

1. **Weighted Voting**: Each model contributes based on performance weights
2. **Difficulty Adaptation**: Adjusts weights based on image complexity
3. **NMS (Non-Maximum Suppression)**: Removes overlapping detections
4. **Confidence Boosting**: Increases confidence for multi-model agreements

## 🔄 Real-time Updates

- **WebSocket Connection**: Maintains live connection for instant updates
- **Fallback HTTP**: Automatic fallback if WebSocket fails
- **Sensitivity Slider**: Updates results instantly as you move the slider
- **Live Metrics**: Real-time processing time and confidence updates

## 📱 Frontend Components

- **ImageUploader**: Drag & drop interface with preview
- **SensitivitySlider**: Real-time sensitivity control
- **ResultsPanel**: Detection results with confidence visualization
- **StatsPanel**: Performance metrics and model status

## 🛡️ Error Handling

- Comprehensive error handling for model failures
- Graceful degradation when models are unavailable
- User-friendly error messages
- Automatic retries for API calls
- WebSocket reconnection logic

## 🚀 Performance Optimization

- **Concurrent Processing**: All models run simultaneously
- **Efficient Ensemble**: Smart result combination without re-inference
- **WebSocket Updates**: No HTTP polling overhead
- **Image Optimization**: Automatic resizing and format handling

## 📈 Future Enhancements

- [ ] Additional model integration (DETR, Detectron2)
- [ ] Batch processing for multiple images
- [ ] Model performance comparison
- [ ] Custom model training interface
- [ ] Advanced visualization options
- [ ] Export results to various formats

## 🤝 Contributing

1. Fork the repository
2. Create feature branch
3. Make changes with comprehensive comments
4. Add tests for new functionality
5. Submit pull request

## 📝 License

This project is licensed under the MIT License.

## 🔗 Resources

- [SINetV2 Paper](https://arxiv.org/abs/2007.09152)
- [YOLOv8 Documentation](https://docs.ultralytics.com/)
- [SAM Paper](https://arxiv.org/abs/2304.02643)
- [Google Gemini API](https://ai.google.dev/)

## 📧 Support

For issues, questions, or contributions, please open an issue on GitHub.

---

Built with ❤️ using FastAPI, React, and state-of-the-art AI models.
