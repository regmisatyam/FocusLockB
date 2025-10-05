# 🎯 FocusScoreApp - AI-Powered Exam Monitoring System

![Python](https://img.shields.io/badge/python-v3.8+-blue.svg)
![PyQt5](https://img.shields.io/badge/PyQt5-GUI-green.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-red.svg)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Face%20Detection-orange.svg)
![YOLO](https://img.shields.io/badge/YOLO-Object%20Detection-purple.svg)

A comprehensive AI-powered exam monitoring system that uses computer vision and machine learning to track student focus, detect distractions, and ensure academic integrity during online examinations.

## 🌟 Features

### 👨‍🏫 **Teacher Portal**
- **Modern Dashboard**: Beautiful, intuitive interface with gradient designs
- **Session Management**: Create and manage exam sessions with custom settings
- **Student Management**: Add, edit, and monitor student accounts
- **Real-time Monitoring**: Live tracking of student focus scores
- **Report Generation**: Automated PDF reports with detailed analytics
- **Website Control**: Restrict access to specific websites during exams

### 👨‍🎓 **Student Portal**
- **Easy Login**: Simple session-based authentication
- **Live Focus Tracking**: Real-time focus score display
- **Webcam Integration**: Seamless camera feed with privacy controls
- **Exam Interface**: Clean, distraction-free exam environment

### 🤖 **AI-Powered Detection**
- **Face Recognition**: Advanced facial landmark detection using MediaPipe
- **Eye Tracking**: Monitor eye movement and blink patterns
- **Head Pose Analysis**: Detect head turns and tilts
- **Phone Detection**: YOLO-based smartphone detection
- **Gaze Direction**: Track where students are looking
- **Focus Scoring**: Intelligent algorithm for attention assessment

### 🔒 **Security Features**
- **Screenshot Capture**: Automatic screenshots during violations
- **Process Monitoring**: Detect forbidden applications
- **Keyboard Lock**: Prevent unauthorized keyboard shortcuts
- **Window Monitoring**: Track active applications
- **Secure Authentication**: SHA-256 password hashing

## 🚀 Quick Start

### Prerequisites
- Python 3.8 or higher
- Webcam/Camera
- Windows 10/11 (recommended)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/sirjankhadka25/FocusScoreApp.git
   cd FocusScoreApp
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**
   ```bash
   python main.py
   ```

## 📋 Requirements

```
PyQt5==5.15.9
opencv-python==4.8.1.78
mediapipe==0.10.7
ultralytics==8.0.196
numpy==1.24.3
pandas==2.0.3
reportlab==4.0.4
psutil==5.9.5
pyautogui==0.9.54
```

## 🎮 Usage Guide

### For Teachers

1. **Login**: Use your teacher credentials to access the dashboard
2. **Create Session**: Set exam duration, allowed websites, and retake policies
3. **Add Students**: Register students with unique IDs and credentials
4. **Monitor**: Watch real-time focus scores and violation alerts
5. **Generate Reports**: Download detailed PDF reports after exams

### For Students

1. **Join Session**: Enter the session code provided by your teacher
2. **Start Monitoring**: Click "Start Monitoring" when ready to begin
3. **Take Exam**: Focus on the allowed website while being monitored
4. **View Score**: Check your real-time focus score during the exam
5. **Download Report**: Get your detailed performance report

## 🔧 Configuration

### Detection Settings
- **Eye Aspect Ratio**: `0.12` (adjustable for sensitivity)
- **Phone Detection**: `70%` confidence threshold
- **Gaze Threshold**: `0.08` (tolerance for eye movement)
- **Head Pose**: Customizable penalty ranges

### Performance Optimization
- **Frame Skipping**: YOLO detection every 5th frame
- **Drawing Optimization**: MediaPipe landmarks every 5th frame
- **Thread Management**: Efficient QThread implementation

## 📊 Focus Scoring Algorithm

The system uses a sophisticated algorithm to calculate focus scores:

```
Base Score: 100 points

Penalties:
- Eyes Closed: -100 points (immediate)
- Phone Detected: -100 points (immediate)
- Eyes Off Screen: -8 points per frame
- Gaze Deviation: -20 to -80 points (variable)
- Head Pose: -5 to -25 points (variable)

Final Score: max(0, Base Score - Total Penalties)
```

## 🎨 UI Features

### Modern Design Elements
- **Gradient Backgrounds**: Beautiful color transitions
- **Glassmorphism Effects**: Semi-transparent containers
- **Emoji Integration**: Intuitive visual cues
- **Responsive Layout**: Adaptive to different screen sizes
- **Professional Typography**: Clean, readable fonts

### Color Scheme
- **Primary**: Blue gradients (`#1e3c72` to `#2a5298`)
- **Secondary**: Purple gradients (`#667eea` to `#764ba2`)
- **Accent**: Pink gradients (`#f093fb` to `#f5576c`)
- **Success**: Green (`#4CAF50`)
- **Warning**: Orange (`#FF9800`)
- **Error**: Red (`#F44336`)

## 📁 Project Structure

```
FocusScoreApp/
├── main.py                 # Main application file
├── requirements.txt        # Python dependencies
├── README.md              # This file
├── database.db            # SQLite database
├── yolov5su.pt           # YOLO model weights
└── screenshots/          # Captured screenshots
    └── teacher/          # Teacher-specific screenshots
```

## 🔍 Technical Details

### Computer Vision Pipeline
1. **Frame Capture**: Real-time webcam feed processing
2. **Face Detection**: MediaPipe Face Mesh for facial landmarks
3. **Eye Tracking**: Calculate Eye Aspect Ratio (EAR)
4. **Gaze Analysis**: Determine iris position and direction
5. **Object Detection**: YOLO for phone and device detection
6. **Pose Estimation**: Head orientation and movement tracking

### Database Schema
- **Users**: Teacher and student accounts
- **Sessions**: Exam session configurations
- **Focus Scores**: Real-time monitoring data
- **Exam Attempts**: Student participation tracking

### Thread Architecture
- **Main Thread**: UI updates and user interactions
- **Monitor Thread**: Background computer vision processing
- **Database Thread**: Safe data persistence
- **Timer Thread**: Periodic UI updates

## 🛠️ Troubleshooting

### Common Issues

**Webcam not detected**
- Check camera permissions
- Ensure no other applications are using the camera
- Try different camera indices (0, 1, 2)

**YOLO model not loading**
- Download `yolov8n.pt` from Ultralytics
- Place in project root directory
- Check internet connection for model download

**Performance issues**
- Reduce camera resolution
- Close unnecessary applications
- Ensure adequate lighting for face detection

**Database errors**
- Check file permissions
- Ensure sufficient disk space
- Verify SQLite installation

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Sirjan Khadka**
- GitHub: [@sirjankhadka25](https://github.com/sirjankhadka25)
- Portfolio: Machine Learning & Computer Vision Enthusiast

## 🙏 Acknowledgments

- **MediaPipe**: Google's framework for face detection
- **YOLO**: Ultralytics for object detection
- **PyQt5**: Cross-platform GUI framework
- **OpenCV**: Computer vision library
- **ReportLab**: PDF generation capabilities

## 📈 Future Enhancements

- [ ] Multi-language support
- [ ] Mobile app integration
- [ ] Cloud-based monitoring
- [ ] Advanced analytics dashboard
- [ ] Machine learning model improvements
- [ ] Cross-platform compatibility (macOS, Linux)

## 📞 Support

If you encounter any issues or have questions:

1. Check the [Issues](https://github.com/sirjankhadka25/FocusScoreApp/issues) page
2. Create a new issue with detailed description
3. Include system information and error logs

---

⭐ **Star this repository if you find it helpful!**

Made with ❤️ by [Sirjan Khadka](https://github.com/sirjankhadka25)