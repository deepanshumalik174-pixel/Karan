# Car Price Prediction Using Machine Learning 🚗💰

This project is a **Car Price Prediction Web Application** built using **Machine Learning, Flask, HTML, and CSS**.
The model predicts the estimated selling price of a used car based on different input features such as year, fuel type, kilometers driven, etc.

---

# Features ✨

* Predicts car prices using ML model
* User-friendly web interface
* Built with Flask framework
* Responsive frontend using HTML & CSS
* Uses trained machine learning model (`.pkl`)
* CSV dataset for training

---

# Technologies Used 🛠️

* Python
* Flask
* Scikit-learn
* Pandas
* NumPy
* HTML
* CSS

---

# Project Structure 📁

```text id="pxc1gb"
car_price_project/
│
├── app.py
├── car_price_model.pkl
├── Cleaned_Car_data.csv
│
├── templates/
│     └── index.html
│
└── static/
      └── style.css
```

---

# Installation & Setup ⚙️

## 1. Clone the Repository

```bash id="0e75za"
git clone <your-github-repo-link>
```

---

## 2. Open Project Folder

```bash id="zcmjwj"
cd car_price_project
```

---

## 3. Install Required Packages

```bash id="5r2l1s"
pip install flask pandas numpy scikit-learn
```

---

## 4. Run the Flask App

```bash id="xgl85v"
python app.py
```

---

## 5. Open in Browser

```text id="j1ck3n"
http://127.0.0.1:5000
```

---

# Machine Learning Model 📊

The project uses a trained Machine Learning model to predict car prices based on:

* Car Year
* Fuel Type
* Kilometers Driven
* Company
* Price
* Other car-related features

The trained model is saved using:

```python id="2lmjlwm"
pickle.dump(model, open("car_price_model.pkl", "wb"))
```

---

# Future Improvements 🚀

* Add Bootstrap UI
* Deploy on Render/Heroku
* Add car image upload
* Improve prediction accuracy
* Add login/signup system

---

# Author 👨‍💻

Karan Kumar
B.Tech CSE (AI & ML)
KARNEXA AI

---

# License 📄

This project is for educational purposes only.
