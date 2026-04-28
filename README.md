Deepfake Detection with ResNet50 + BiLSTM + Attention
This repository contains a functional Streamlit prototype for detecting deepfake videos. The project utilizes a hybrid spatial-temporal architecture, combining ResNet50 for feature extraction and BiLSTM with an Attention Mechanism to identify manipulated frames with high accuracy.

🚀 Features
Face-focused Preprocessing: Uses MTCNN for precise face cropping.
Hybrid Architecture: Leverages ResNet50 (Transfer Learning) + BiLSTM for temporal analysis.
High Accuracy: Achieved 93.62% accuracy on the FaceForensics++ (C23) dataset.
User-Friendly Interface: Built with Streamlit for easy video uploading and real-time verification.

🛠️ Tech Stack
Language: Python
Deep Learning: TensorFlow/Keras
Computer Vision: OpenCV, MTCNN
Frontend: Streamlit

Repository Structure
requirements.txt : List of required Python libraries.
streamlit_app.py : The main Streamlit application script.

📥 Model Download
Due to GitHub's file size restrictions, the trained model file (.h5) is hosted externally.
- https://drive.google.com/file/d/1CvnHJoCy60Z8J3KOTrcmT7dlTYhXWmJ1/view?usp=sharing
- Note: Please place the downloaded .h5 file into a folder named models/ in the root directory before running the app.

💻 How to Run
Clone the repository: git clone https://github.com/Leticia0403/Deepfake-detection-streamlit-app.git
Install dependencies: pip install -r requirements.txt
Run the Streamlit app: streamlit run app.py
