# Hi, I'm Tvishaa Prabhu

IB Diploma student at Dhirubhai Ambani International School, Mumbai. I build AI and computer vision tools for healthcare and the environment, mostly for communities that don't usually get them.

- 🧠 Building **NeuroScan AI**, a brain tumor MRI diagnostic tool, at Swastome with Boston Children's Hospital
- 🌱 Founder & Lead of **[Galli-Glow](https://www.galliglow.com)**: solar power and classroom air quality for underserved schools in Mumbai
- 🤖 Construction Captain, FRC Team Elev8 #7539 (Excellence in Engineering at the Ankara and Başkent Regionals, FIRST Championship in Houston)

---

## Featured projects

### 🧠 NeuroScan AI: brain tumor detection and classification
[`neuro_scan_ai`](https://github.com/tvishaaprabhu/neuro_scan_ai) · [`neuro_scan_ai_backend`](https://github.com/tvishaaprabhu/neuro_scan_ai_backend)

- Custom PyTorch CNN (4 conv blocks, BatchNorm, Dropout) that classifies MRI scans as glioma, meningioma, pituitary tumor or no tumor
- **98.96% accuracy** on a held-out test set of 3,180 images (21,492 images total, balanced classes)
- Grad-CAM heatmaps show where the model is looking, and MedSAM segments the tumor from a box the user draws
- Reports tumor area, width, height and max diameter, in mm when the DICOM has pixel spacing
- Reads JPG, PNG, DICOM and NIfTI with a multi-slice scroller; Streamlit frontend, MedSAM on a separate backend service

### 🌫️ Galli-Glow: predicting classroom air quality from satellites
[`air_quality_project`](https://github.com/tvishaaprabhu/air_quality_project) · [`galli-glow`](https://github.com/tvishaaprabhu/galli-glow) · [site](https://tvishaaprabhu.github.io/galli-glow/)

- Sensors in 10 Mumbai schools logged PM2.5, PM10, CO₂, temperature and humidity every hour from June to August 2026
- XGBoost models trained on Google Earth Engine data (CAMS, MAIAC AOD, Sentinel-5P, ERA5-Land) predict indoor air for schools with no sensor
- Leave-one-classroom-out validation: daily indoor PM2.5 **R² 0.62–0.76, RMSE 1.1–1.5 µg/m³**
- Combines all five readings into a Healthy Classroom Environmental Index (HCEI)
- Published in IJSDR

### 🪸 Reef Check: coral health from reef photos and video
[`reef_check`](https://github.com/tvishaaprabhu/reef_check)

- Finds coral colonies, tracks each one across video frames and gives it a 0–100% health score (healthy, stressed, bleached, dead)
- Labels growth form (branching, massive, plate, cup, soft, fire coral) from shape and texture
- No pretrained weights: every step is classical computer vision or a model fit on the input itself
- Runs in Google Colab

### 🗣️ ENGin Conversational AI: English speaking practice
[`ENGin_Conversational_AI`](https://github.com/tvishaaprabhu/ENGin_Conversational_AI) · [`BPES_Spoken_AI_Agent`](https://github.com/tvishaaprabhu/BPES_Spoken_AI_Agent)

- Started from volunteering with ENGin since March 2024, teaching conversational English to Ukrainian students every week
- First version, SpeakUp, runs at the Bombay Presidency Education Society (BPES) in Mumbai, where there aren't enough teachers for the number of students: 14 conversation topics, spoken feedback on grammar and vocabulary, and a teacher dashboard with progress reports
- Rebuilt for ENGin as a peer conversation partner for intermediate and advanced learners at CEFR levels; a version is now being implemented at ENGin
- Built with Whisper, GPT and text-to-speech on Streamlit
- Received a Bronze Award from ENGin

### Other projects
- [`MRI-Image-Viewer`](https://github.com/tvishaaprabhu/MRI-Image-Viewer): Streamlit MRI viewer with DICOM support, denoising and K-Means segmentation
- [`bully_alert`](https://github.com/tvishaaprabhu/bully_alert): Flutter anti-bullying app with anonymous reporting and a distress alert that notifies parents and teachers; 1st place at my school's coding competition
- [`tvishaas-travels`](https://github.com/tvishaaprabhu/tvishaas-travels): photo site with a shuffle grid and a world map of polaroids

---

## Tools I use

- **Languages:** Python, JavaScript, C++, Dart, Swift
- **ML and vision:** PyTorch, TensorFlow/Keras, scikit-learn, XGBoost, OpenCV, Grad-CAM, MedSAM
- **Data:** Google Earth Engine, pandas, pydicom, Jupyter
- **Apps:** Streamlit, Firebase, Flutter, GitHub Pages, OpenAI API (GPT, Whisper, TTS)
- **Hardware and CAD:** ESP32 air quality sensors, Onshape, FRC robot mechanisms

---

## Contact

📫 tvishaaprabhu@gmail.com · 🌐 [galliglow.com](https://www.galliglow.com)
