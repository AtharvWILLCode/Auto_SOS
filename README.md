# AutoSOS – Automated SOS System for Quick Accident Response

**AutoSOS** is an intelligent, smartphone-based accident prevention, detection, and emergency response system designed to improve road safety and reduce delays in post-accident assistance.

The system uses smartphone sensors, machine learning, GPS, and automated emergency communication to identify risky driving behaviour, detect potential accidents, and notify emergency contacts and nearby authorities when assistance is required.

## 🚀 Key Features

- **Driver Behaviour Analysis (SafeDrive):** Uses a CNN-LSTM model to analyse driving patterns and identify risky behaviours such as drowsiness and aggressive driving.
- **Accident Detection (CrashGuard):** Analyses accelerometer and gyroscope data using machine learning to identify potential collisions.
- **False Positive Filtering:** Filters out non-accident events such as potholes, sudden braking, and phone drops to improve detection reliability.
- **Emergency Confirmation:** Provides a 30-second countdown, allowing the driver to cancel accidental alerts.
- **Automated SOS Alerts (RescueLink):** Sends emergency SMS notifications containing the accident location, timestamp, and estimated severity to hospitals, police, and emergency contacts.
- **GPS Tracking:** Uses real-time location and speed information to support accident detection and emergency assistance.
- **Privacy-Focused Processing:** Processes sensor information locally using a rolling buffer without permanently storing raw sensor data.

## 🏗️ Project Architecture

The project is organised into two main components:

```text
AutoSOS/
│
├── Frontend/
│   └── Android Application
│       ├── User Interface
│       ├── Sensor Monitoring
│       ├── Accident Detection
│       ├── GPS & Location Tracking
│       └── Emergency SOS Workflow
│
├── Backend/
│   └── Spring Boot Application
│       ├── REST APIs
│       ├── Backend Services
│       └── Emergency Data Processing
│
└── README.md
```

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Mobile Development | Kotlin, Android SDK |
| Backend Development | Java, Spring Boot |
| Machine Learning | Python, TensorFlow, Keras |
| Deep Learning | CNN-LSTM |
| Classification | Random Forest |
| On-Device ML | TensorFlow Lite |
| Location Services | GPS, FusedLocationProvider |
| Emergency Communication | Android SmsManager, SMS |
| Data Processing | NumPy, Pandas, SciPy |
| Model Evaluation | Scikit-learn, Matplotlib |
| Development Tools | Android Studio, IntelliJ IDEA, Git |

## ⚙️ How It Works

1. **Sensor Acquisition:** Collects accelerometer, gyroscope, and GPS data from the smartphone.
2. **Data Processing:** Filters sensor noise and extracts relevant features from the collected data.
3. **Risk Assessment:** SafeDrive analyses driving behaviour and generates risk predictions.
4. **Accident Detection:** CrashGuard evaluates impact events and uses machine learning with a false-positive filter to validate potential accidents.
5. **Confirmation:** A 30-second countdown is initiated, allowing the driver to cancel a false alarm.
6. **Emergency Response:** If the countdown expires without cancellation, RescueLink initiates emergency SMS notifications with the accident details and location.

## 📊 Machine Learning Performance

The models were evaluated using held-out samples from publicly available datasets.

| Model | Algorithm | Accuracy |
|---|---|---:|
| SafeDrive | CNN-LSTM | 91.88% |
| CrashGuard | Random Forest | 96.65% |

**Datasets Used:**
- **UAH-DriveSet:** Used for driver behaviour analysis and classification.
- **VZCrash:** Used for accident detection and classification.

*Note: These are dataset evaluation results, not guarantees of real-world accident detection accuracy.*

## 💻 Installation & Setup

**Prerequisites**
- Android Studio
- JDK (compatible with the Spring Boot project)
- Android smartphone (Android 8.0 or above)
- Python 3.x for machine learning components
- Git

**1. Clone the repository**

```bash
git clone <YOUR_REPOSITORY_URL>
cd AutoSOS
```

**2. Set up the Backend**

Open the Backend folder in IntelliJ IDEA or your preferred Java IDE.

Configure the required application properties and run the Spring Boot application.

**3. Set up the Frontend**

Open the Frontend folder in Android Studio.

Configure the backend API endpoint, grant the required Android permissions, and build and run the application on your Android device.

## 🔮 Future Enhancements

- Improve accident detection using larger and more diverse real-world datasets.
- Extend support to two-wheelers and other vehicle categories.
- Optimise machine learning models for better battery efficiency and on-device performance.
- Introduce multilingual emergency notifications.
- Conduct extensive real-world road testing and performance evaluation.

## 👥 Project Contributors

Developed as an academic project by students of the Department of Computer Engineering, JSPM's Rajarshi Shahu College of Engineering, Pune.

- Vijay Yevale
- Sanket Yewale
- Sanket Patil
- Atharv Zade

**Project Guide:** Prof. Vaishnavi Chitragar

---

**AutoSOS – Making Every Second Count in Emergency Response.**
