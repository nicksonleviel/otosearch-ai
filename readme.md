# 🚗 Otosearch - Auto Lens AI

<div align="center">
  <img src="logo_otosearch.png" alt="Otosearch Logo" width="200"/>

  ### AI-Powered Car Recognition System

  [![Python](https://img.shields.io/badge/Python-3.9--3.12-blue.svg)](https://www.python.org/)
  [![Streamlit](https://img.shields.io/badge/Streamlit-1.52-FF4B4B.svg)](https://streamlit.io/)
  [![TensorFlow](https://img.shields.io/badge/TensorFlow-2.16+-FF6F00.svg)](https://www.tensorflow.org/)
  [![Keras](https://img.shields.io/badge/Keras-3-D00000.svg)](https://keras.io/)
</div>

---

## 📋 Overview

**Otosearch** is a Streamlit web app that identifies a car's make, model, and year from a photo. An EfficientNetV2B0 image classifier, trained on the 196 classes of the Stanford Cars Dataset, predicts the car. The app then looks up that car's specifications in a Firebase Firestore database.

### ✨ Key Features

- 🎯 **Car recognition**: EfficientNetV2B0 classifier covering 196 Stanford Cars classes (e.g. `Acura TL Sedan 2012`)
- 📊 **Confidence scores**: Shows the top prediction's confidence and the top 3 matches
- 🔥 **Firestore specs**: Horsepower, 0-60 mph time, fuel type, and country of origin for each class
- 🛟 **Works without Firebase**: If no credentials are found, the app still predicts and parses make/model/year from the class name
- 🖼️ **Image formats**: JPG, JPEG, PNG, and WEBP
- ⚡ **Model warm-up**: The model and class names are cached and warmed up once at startup

---

## 🛠️ Technology Stack

- **Frontend**: Streamlit
- **Deep Learning**: TensorFlow / Keras 3 (EfficientNetV2B0)
- **Database**: Firebase Firestore (`firebase-admin`)
- **Image Processing**: Pillow, NumPy
- **Data seeding**: pandas
- **Language**: Python

---

## 📦 Installation

### Prerequisites

- Python 3.9 to 3.12 (developed on 3.12)
- pip
- A Firebase project with Firestore enabled (optional, only needed for specifications)

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Nicksonleviel/otosearch-ai.git
   cd otosearch-ai
   ```

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Check that the model files are present** (they are tracked in the repo)
   - `api/cars_effnetv2b0_best.keras`: trained model, saved with Keras 3.10 (about 75 MB)
   - `api/class_names.json`: list of the 196 class names, in the model's output order

5. **Set up Firebase (optional)**: see [Configuration](#-configuration) and [Seeding the Database](#-seeding-the-database).

---

## 🚀 Usage

### Running Locally

```bash
streamlit run streamlit_app.py
```

The app opens in your browser at `http://localhost:8501`.

### Using the Application

1. **Upload an image**: Click "Choose an image..." and select a car photo
2. **Analyze**: Click the "🔍 Analyze Car" button
3. **View results**:
   - Year, make, and model
   - Confidence percentage with a progress bar
   - Specifications (HP, 0-60, fuel, origin)
   - A note saying whether the specs came from the database or the name was parsed from the prediction
   - "See Alternative Matches": the top 3 predictions with their scores

---

## 📂 Project Structure

```
otosearch-ai/
├── api/
│   ├── cars_effnetv2b0_best.keras        # Trained EfficientNetV2B0 model (Keras 3)
│   ├── class_names.json                  # 196 class labels in model output order
│   ├── Stanford Cars Dataset Specs.csv   # Specs for each class (source for Firestore)
│   └── seed_from_csv.py                  # Uploads the CSV to Firestore
├── streamlit_app.py                      # Main application
├── requirements.txt                      # Python dependencies
├── logo_otosearch.png                    # Application logo
├── .gitignore
└── serviceAccountKey.json                # Firebase credentials (not tracked)
```

---

## 🔧 Configuration

### Firebase Credentials

The app looks for credentials in this order:

1. **Streamlit secrets** (`[firebase]` section in `.streamlit/secrets.toml`, or the Secrets setting on Streamlit Community Cloud)
2. **Local file**: `serviceAccountKey.json` in the project root

If neither is found, the app shows a warning and runs without specifications.

To get a key: Firebase Console → Project settings → Service accounts → **Generate new private key**.

**Streamlit secrets example**

```toml
# .streamlit/secrets.toml
[firebase]
type = "service_account"
project_id = "your-project-id"
private_key_id = "your-private-key-id"
private_key = "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
client_email = "your-service-account@your-project-id.iam.gserviceaccount.com"
client_id = "your-client-id"
auth_uri = "https://accounts.google.com/o/oauth2/auth"
token_uri = "https://oauth2.googleapis.com/token"
auth_provider_x509_cert_url = "https://www.googleapis.com/oauth2/v1/certs"
client_x509_cert_url = "your-client-x509-cert-url"
```

Copy the values from your downloaded service account JSON. Keep the `\n` line breaks in `private_key`.

---

## 🌱 Seeding the Database

`api/seed_from_csv.py` reads `api/Stanford Cars Dataset Specs.csv` and writes one document per car to the Firestore `cars` collection, in batches of 400.

1. Install pandas (it is not in `requirements.txt`):
   ```bash
   pip install pandas
   ```
2. Place a copy of your service account key at `api/serviceAccountKey.json`. The seed script reads it from `api/`, while the app reads it from the project root.
3. Run the script **from the project root** (it uses paths relative to the root):
   ```bash
   python api/seed_from_csv.py
   ```

### Document format

The document ID is the class name with `/` replaced by `_` (for example `Acura TL Sedan 2012`). The app uses the same rule to look up a prediction.

```json
{
  "id": "Acura TL Sedan 2012",
  "original_name": "Acura TL Sedan 2012",
  "name": "Acura TL",
  "make": "Acura",
  "model": "TL",
  "year": "2012",
  "bodyType": "Sedan",
  "specs": {
    "horsepower": "280 hp",
    "acceleration": "6.2 sec",
    "fuelType": "Gasoline",
    "origin": "Japan"
  },
  "search_keywords": ["acura", "tl", "2012", "sedan", "japan"]
}
```

---

## 🤖 Model Information

- **Architecture**: EfficientNetV2B0 (`api/cars_effnetv2b0_best.keras`)
- **Framework**: Keras 3 (needs TensorFlow 2.16 or newer)
- **Input**: 224×224 RGB image, pixel values 0-255 (the app converts to RGB and resizes)
- **Training data**: Stanford Cars Dataset
- **Classes**: 196, listed in `api/class_names.json`
- **Output**: Softmax over the 196 classes. The app shows the top 3.

---

## 🔒 Privacy & Security

- Uploaded images are processed in memory and are not saved or uploaded to Firebase
- `serviceAccountKey.json` and `.streamlit/secrets.toml` are listed in `.gitignore`. Never commit them.

---

## 🐛 Troubleshooting

### Model not found / error loading model
- Make sure `api/cars_effnetv2b0_best.keras` exists
- The model was saved with Keras 3. With TensorFlow older than 2.16 (Keras 2), loading fails. Upgrade TensorFlow.

### "No Firebase credentials found"
- Add `serviceAccountKey.json` to the project root, or add a `[firebase]` section to Streamlit secrets

### "Specifications unavailable"
- The Firestore database has no document for that class. Run the [seed script](#-seeding-the-database).
- Check that the collection is named `cars`

### Seed script can't find files
- Run it from the project root, and make sure `api/serviceAccountKey.json` exists

### Image upload issues
- Supported formats: JPG, JPEG, PNG, WEBP

---

## 🤝 Contributing

Contributions are welcome. Please open a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 👤 Author

**Nicksonleviel**
- GitHub: [@Nicksonleviel](https://github.com/Nicksonleviel)

---

## 🙏 Acknowledgments

- [Stanford Cars Dataset](https://www.kaggle.com/datasets/jessicali9530/stanford-cars-dataset) for training data
- TensorFlow / Keras team for EfficientNetV2
- Streamlit for the framework
- Firebase for backend services

---

## 📞 Support

If you run into problems or have questions, open an [issue](https://github.com/Nicksonleviel/otosearch-ai/issues).
