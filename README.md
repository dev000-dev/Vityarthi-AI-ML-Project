 AI Student Performance Predictor

 Project Overview

This project is a Machine Learning-based system that predicts a student’s final score based on various factors such as study hours, attendance, previous academic performance, and sleep hours.

The goal of this project is to demonstrate how AI and ML can be used in the education sector to analyze and improve student performance.


 Features

- Predicts student performance using Machine Learning
- Compares multiple models (Linear Regression & Decision Tree)
- Evaluates model performance using MAE and R² Score
- Provides data visualization (Study vs Score)
- Simple user input system for predictions


 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib


 Project Structure

project-folder/
│── main.py
│── README.md


 Installation & Setup

1. Clone the Repository

git clone https://github.com/your-username/student-performance-predictor.git
cd student-performance-predictor

2. Install Dependencies

Make sure Python is installed, then run:

pip install pandas numpy matplotlib scikit-learn


 How to Run the Project

Run the Python file:

python main.py


 How It Works

1. A dataset is created with student-related features:
   
   - Hours Studied
   - Attendance
   - Previous Score
   - Sleep Hours

2. The data is split into training and testing sets.

3. Two models are trained:
   
   - Linear Regression
   - Decision Tree Regressor

4. The models are evaluated using:
   
   - Mean Absolute Error (MAE)
   - R² Score

5. The best model (Decision Tree) is used to predict final score.


 Sample Output

Linear Regression
MAE: 2.5
R2 Score: 0.92

Decision Tree
MAE: 1.8
R2 Score: 0.95

Enter student details:
Hours studied: 5
Attendance: 80
Previous score: 70
Sleep hours: 7

Predicted Final Score: 75.00


 Key Concepts Used

- Machine Learning Regression
- Model Training & Evaluation
- Data Visualization
- Feature Analysis


 Limitations

- Uses a small sample dataset
- Accuracy may vary with real-world data
- Limited number of features


 Future Improvements

- Use real-world dataset
- Add more features (stress, health, etc.)
- Deploy as a web application
- Improve accuracy with advanced models


 Author

Dev
VIT Bhopal University
Registration Number: 25BAI10754


 Acknowledgment

This project was developed as part of a college AI/ML learning exercise to understand real-world applications of Machine Learning.


 Conclusion

This project shows how Machine Learning can be used to predict student performance and provide useful insights. It is a simple yet effective example of AI in education.
