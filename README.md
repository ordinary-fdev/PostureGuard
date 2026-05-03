# Posture Guard

An ergonomic analysis engine that monitors your posture and provides real-time feedback to help maintain proper sitting habits and prevent slouching.

## Features

- **Real-time Posture Monitoring**: Uses advanced computer vision to analyze your posture from webcam feed
- **Squat Detection**: Tracks and counts squats during exercise sessions
- **Calibration System**: Personalized baseline calibration for accurate posture assessment
- **Visual Feedback**: Color-coded status indicators and posture visualization
- **Statistics Tracking**: Monitors sitting time, posture scores, and exercise progress
- **Customizable Sensitivity**: Adjustable strictness settings for posture detection

### First Time Setup
1. Launch the application
2. Grant camera permissions when prompted
3. Perform calibration by sitting in your ideal posture position
4. The system will establish your baseline and begin monitoring

### Interface Overview
- **Status Indicator**: Shows current posture status (Ready, Monitoring, Slouching, etc.)
- **Posture Visualization**: Real-time display of detected body landmarks
- **Calibration View**: Guided calibration process
- **Squat Counter**: Tracks exercise repetitions
- **Settings**: Adjust detection sensitivity

### Calibration
Proper calibration is essential for accurate posture detection:
1. Sit in your ideal posture position
2. Click "Start Calibration"
3. Hold the position while the system captures baseline data
4. Calibration completes automatically

### Troubleshooting
- **Camera Access Error**: Ensure no other applications are using the camera
- **Poor Detection**: Adjust lighting and positioning for better visibility
- **Calibration Issues**: Ensure you're in a stable, well-lit environment during calibration

## Privacy

This application processes video data locally on your device. No data is transmitted or stored externally. Camera access is required only for posture analysis and is used solely within the application.

## License

MIT License - see package.json for details

## Author

Ordinary Fdev