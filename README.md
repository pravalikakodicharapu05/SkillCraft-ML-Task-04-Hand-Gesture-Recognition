# ✋ Hand Gesture Recognition — Landmark-Based Classification

### SkillCraft Technology | Machine Learning Internship — Task 4

## 📌 Overview
This project implements a **hand gesture recognition model** that classifies different hand gestures based on 21-point hand landmark coordinates (x, y, z), enabling gesture-based human-computer interaction. This landmark-based approach mirrors real-world systems like MediaPipe, which extract hand skeleton keypoints rather than classifying raw pixels.

## 🛠️ Tools & Libraries
- Python
- Google Colab
- Scikit-learn (Random Forest classifier)
- Matplotlib, Seaborn
- NumPy, Pandas
- Joblib (model persistence)

## 📊 Workflow
1. Generated a synthetic dataset of hand landmark coordinates for 5 gesture classes
2. Encoded gesture labels and visualized class distribution
3. Split data into training (80%) and testing (20%) sets
4. Scaled features using `StandardScaler`
5. Trained a **Random Forest** classifier on landmark data
6. Evaluated using accuracy, precision, recall, F1-score
7. Visualized results with a confusion matrix and landmark skeleton plot
8. Analyzed feature importance
9. Saved the trained model for reuse

## 📈 Results
- **Accuracy:** *(add your value)*
- **Gesture classes:** Fist, Open Palm, Peace, Thumbs Up, Point
- **Feature approach:** 21 hand landmarks × (x, y, z) = 63 features per sample

## 📊 Class Distribution
![Class Distribution](class_distribution.png)

## ✋ Sample Hand Landmark Skeleton
![Landmark Visualization](landmark_visualization.png)

## 📈 Feature Importance
![Feature Importance](feature_importance.png)

## 📁 Repository Contents
| File | Description |
|------|-------------|
| `hand_gesture_recognition.ipynb` | Main Colab notebook with full code and outputs |
| `class_distribution.png` | Distribution of gesture classes |
| `landmark_visualization.png` | Sample hand landmark skeleton plot |
| `confusion_matrix.png` | Model evaluation - confusion matrix |
| `feature_importance.png` | Top contributing landmark features |
| `gesture_model.pkl` | Saved trained Random Forest model |
| `scaler.pkl` | Saved feature scaler |
| `label_encoder.pkl` | Saved label encoder |

## 🔍 What I Learned
- Landmark-based feature engineering for gesture recognition
- Training and evaluating a Random Forest classifier
- Interpreting feature importance in tree-based models
- Saving and persisting trained models with `joblib`

## 🔗 About This Internship
This task is part of my **Machine Learning Internship at SkillCraft Technology**.
