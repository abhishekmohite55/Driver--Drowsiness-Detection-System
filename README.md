# Driver Drowsiness Detection System  
> Prevent accidents with real-time eye monitoring  

## Overview  
This application detects driver drowsiness by analyzing eye blinking patterns using a webcam feed and a trained CNN model. It combines facial landmark detection with neural network predictions to alert drowsy drivers through audio notifications and visual feedback.  

## Features  
- Real-time eye tracking using Haar cascade classifiers  
- Blink detection through grayscale frame processing  
- CNN-based eye state classification (Open/Closed)  
- Audio alarm system with Pygame library  
- Visual drowsiness score visualization  
- Customizable sensitivity thresholds  
- Cross-platform compatibility  

## Tech Stack  
Python 3.9+, OpenCV 4.x, TensorFlow/Keras, Pygame 2.x, NumPy  

## Installation  
1. Install dependencies:  
   ```bash  
   pip install opencv-python tensorflow pygame numpy  
   ```  
2. Download Haar cascade files and place in `haar cascade files/` directory  
3. Run the script:  
   ```bash  
   python drowsinessdetection.py  
   ```  

## Usage  
- Webcam activates automatically  
- Eyes are tracked in real-time with bounding boxes  
- Drowsiness score updates at the bottom-left  
- Alarm triggers when eyes remain closed >15 frames  
- Press 'q' to exit program  

## Contributing  
1. Fork the repository  
2. Create a feature branch: `git checkout -b feature/your-feature`  
3. Commit changes and submit a pull request  
4. For bug fixes, include test cases and update documentation  

## License  
MIT License (default unless otherwise specified)