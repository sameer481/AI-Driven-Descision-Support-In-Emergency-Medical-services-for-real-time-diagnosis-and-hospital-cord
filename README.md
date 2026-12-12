# 🏥 AI-Driven Decision Support System for Emergency Medical Services

## 📌 Project Overview

The **AI-Driven Decision Support System for Emergency Medical Services** is a Python-based machine learning project designed to support healthcare professionals through data-driven health risk prediction.

The system uses machine learning algorithms to analyze patient health information and predict health conditions such as hypertension and diabetes status.

It provides a desktop-based interface, machine learning prediction capabilities, performance evaluation, and client-server communication through a Flask API.

The main objective is to explore how artificial intelligence and machine learning can support faster preliminary health assessment and informed medical decision-making.

## 🎯 Problem Statement

Traditional healthcare assessment can involve time-consuming manual analysis of patient information.

Some challenges include:

- Difficulty analyzing large amounts of patient health data.
- Delays in preliminary risk assessment.
- Manual evaluation of health-related information.
- Difficulty comparing the performance of different machine learning algorithms.
- Need for better data-driven support in emergency medical environments.

## 💡 Proposed Solution

This project uses machine learning techniques to analyze patient datasets and generate predictions for selected health conditions.

The system provides:

- Patient health data processing.
- Machine learning-based prediction.
- Hypertension category prediction.
- Diabetes status prediction.
- Performance evaluation of machine learning models.
- Graphical representation of evaluation results.
- Client-server communication using Flask.

## 🚀 Key Features

### 1. User Authentication
- User registration.
- User login.
- Role-based registration flow.
- User information storage using LMDB.
- Password hashing.

### 2. Patient Data Processing
- Accept patient information through CSV files.
- Handle missing values.
- Process categorical data.
- Encode categorical features before prediction.

### 3. Machine Learning Predictions
- Predict hypertension categories.
- Predict diabetes status.
- Process patient records individually.
- Generate prediction results using trained machine learning models.

### 4. Machine Learning Algorithms

The project includes different algorithms for model development and comparison, including:

- Naive Bayes Classifiers.
- Multinomial Naive Bayes.
- Complement Naive Bayes.
- Perceptron.
- TAO Tree Classifier.

### 5. Model Evaluation

The system evaluates machine learning models using:

- Accuracy
- Precision
- Recall
- F1-Score

These metrics help compare the performance of different algorithms.

### 6. Data Visualization
- Graphical representation of model performance.
- Comparison of machine learning algorithms.
- Visualization of classification metrics.
- Separate performance analysis for prediction targets.

### 7. Client-Server Communication
- Flask-based backend API.
- HTTP POST requests.
- CSV file upload through the prediction endpoint.
- JSON-based prediction responses.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Machine Learning | Patient health risk prediction |
| Scikit-learn | Machine learning algorithms |
| Imbalanced-learn | Handling imbalanced datasets |
| TAO Tree (imodels) | Interpretable machine learning |
| Pandas | Data processing |
| NumPy | Numerical operations |
| Tkinter | Desktop user interface |
| Flask | Backend API |
| LMDB | User data storage |
| Joblib | Saving and loading trained models |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Git & GitHub | Version control |

## 🏗️ System Architecture

The project uses a combination of desktop application architecture and client-server communication.

### 1. User Interface Layer
- Developed using Tkinter.
- Provides user interaction.
- Allows users to access application functionality.
- Displays prediction and evaluation information.

### 2. Machine Learning Layer
- Processes patient datasets.
- Performs preprocessing and encoding.
- Trains and loads machine learning models.
- Generates predictions for hypertension and diabetes.

### 3. Evaluation Layer
- Calculates model performance metrics.
- Compares different algorithms.
- Generates graphical representations of results.

### 4. Backend API Layer
- Developed using Flask.
- Receives CSV files through HTTP POST requests.
- Processes patient records.
- Returns prediction results in JSON format.

### 5. Data Storage Layer
- Uses LMDB for user information.
- Uses Joblib to store trained machine learning models.

## 🔄 Application Workflow

1. Start the application.
2. Register a user account or log in.
3. Access the application interface.
4. Load or process the required patient dataset.
5. Preprocess the patient information.
6. Handle missing values and encode categorical data.
7. Train or load the machine learning models.
8. Generate hypertension and diabetes predictions.
9. Evaluate model performance using classification metrics.
10. Display prediction results and performance graphs.

## 📂 Project Structure

```text
AI-Driven-Decision-Support/
│
├── Client/
│
├── Main_Sever.py
│
├── graphs.py
│
├── metrics_calculator.py
│
├── requirements.txt
│
├── run3120.bat
│
└── README.md
```

**File descriptions:**

- `Main_Sever.py` – Main application containing the Tkinter interface, machine learning implementation, Flask API, and authentication logic.
- `graphs.py` – Handles graphical visualization of model performance.
- `metrics_calculator.py` – Calculates and organizes machine learning evaluation metrics.
- `Client/` – Contains the client-side project files.
- `requirements.txt` – Lists Python package dependencies.
- `run3120.bat` – Windows batch script included in the repository.

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/sameer481/AI-Driven-Descision-Support-In-Emergency-Medical-services-for-real-time-diagnosis-and-hospital-cord.git
```

### Step 2: Navigate to the Project Directory

```bash
cd AI-Driven-Descision-Support-In-Emergency-Medical-services-for-real-time-diagnosis-and-hospital-cord
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate the Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

### Step 5: Install Required Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Run the Application

```bash
python Main_Sever.py
```

**Note:** The project uses Tkinter for its desktop interface. Make sure Tkinter is available in your Python installation. The application also requires its expected dataset, model files or training inputs, and client files to be present in their configured locations.

## 📊 Model Evaluation Metrics

The project uses the following evaluation metrics:

| Metric | Description |
|---|---|
| Accuracy | Measures overall prediction correctness |
| Precision | Measures how many positive predictions are correct |
| Recall | Measures how many actual positive cases are identified |
| F1-Score | Balances precision and recall |

## 🔮 Future Enhancements

The following features could improve the system:

1. **Hospital Coordination:** Integrate hospital availability and emergency response information.
2. **Real-Time Patient Monitoring:** Connect medical monitoring devices to collect patient information.
3. **Advanced Machine Learning:** Experiment with additional algorithms and improve prediction reliability.
4. **Doctor Dashboard:** Provide a dedicated dashboard for healthcare professionals.
5. **Emergency Notifications:** Notify relevant medical teams when urgent cases are identified.
6. **Location-Based Hospital Search:** Help users identify nearby healthcare facilities.
7. **Cloud Deployment:** Deploy the application for remote accessibility.
8. **Enhanced Security:** Implement stronger password hashing, access controls, and secure patient-data handling.

## 📚 Learning Outcomes

Through this project, I gained exposure to:

- Python application development.
- Machine learning fundamentals.
- Data preprocessing using Pandas and NumPy.
- Classification algorithms.
- Model evaluation techniques.
- Data visualization.
- Flask API development.
- Client-server communication.
- User authentication and data storage.
- Integration of machine learning with a Python application.

## ⚠️ Disclaimer

This project is an educational and research-oriented decision-support prototype. Its predictions are not medical diagnoses and must not be used as a substitute for professional medical evaluation or emergency treatment.

## 👨‍💻 Author

**Sameer Mohammed**

GitHub: https://github.com/sameer481

Project Repository:

https://github.com/sameer481/AI-Driven-Descision-Support-In-Emergency-Medical-services-for-real-time-diagnosis-and-hospital-cord

---

⭐ If you find this project interesting, explore the repository and share your feedback.
