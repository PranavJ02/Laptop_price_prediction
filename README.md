💻 Laptop Price Prediction using Machine Learning

📌 Project Overview

The Laptop Price Prediction project is a Machine Learning application that predicts the price of a laptop based on its specifications such as brand, processor, RAM, storage, GPU, screen size, and other hardware features.

This project demonstrates an end-to-end ML workflow — from data preprocessing to model deployment — helping users estimate laptop prices and understand how different features influence cost.

---

🎯 Objective

To build a regression model that can accurately predict laptop prices using real-world dataset features and apply data science techniques to solve a practical business problem.

---

📊 Dataset Features

The dataset includes the following attributes:

- Company – Laptop brand (Dell, HP, Apple, etc.)
- TypeName – Laptop type (Gaming, Ultrabook, Notebook)
- RAM – Memory size (GB)
- Weight – Laptop weight
- CPU – Processor details
- GPU – Graphics card information
- Storage – HDD/SSD configuration
- ScreenResolution – Display quality
- Operating System
- Price – Target variable (to predict)

---

⚙️ Technologies Used

- Python
- Pandas & NumPy – Data preprocessing
- Matplotlib & Seaborn – Data visualization
- Scikit-learn – Model building
- Joblib / Pickle – Model saving
- FastAPI / Flask (Optional) – Model deployment

---

🔍 Machine Learning Workflow

1️⃣ Data Cleaning

- Removed irrelevant columns
- Handled missing values
- Converted categorical data into numerical form

2️⃣ Feature Engineering

- Extracted meaningful information from CPU, GPU, and Storage
- Applied encoding techniques (One-Hot Encoding / Label Encoding)

3️⃣ Exploratory Data Analysis (EDA)

- Analyzed how features like RAM, GPU, and SSD affect price
- Identified strong correlations with price

4️⃣ Model Training

Trained multiple regression models:

- Linear Regression
- Random Forest Regressor
- Decision Tree Regressor

5️⃣ Model Evaluation

Used:

- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

Random Forest performed best due to its ability to capture non-linear relationships.

---

📈 Results

The final model successfully predicts laptop prices with high accuracy and captures real-world pricing trends based on hardware configuration.

---

🚀 How to Run the Project

# Clone repository
git clone https://

# Navigate to folder
cd laptop-price-prediction

# Install dependencies
pip install -r requirements.txt

# Run the model / app
python app.py

---

💡 Example Use Case

Users can input laptop specifications like:

- 16GB RAM
- i7 Processor
- 512GB SSD
- Gaming Laptop

➡️ The model predicts the expected market price instantly.

---

📌 Future Improvements

- Add deep learning models for better accuracy
- Deploy using cloud platforms (AWS / Render)
- Build a user-friendly web interface
- Integrate real-time market data

---

👨‍💻 Author

Pranav Jambhale
B.Sc. Computer Science | Aspiring AI/ML Engineer
Focused on building real-world Machine Learning solutions.

---

⭐ If You Like This Project

Give it a ⭐ on GitHub and feel free to contribute!
