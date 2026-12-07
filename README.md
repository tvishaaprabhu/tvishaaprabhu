# Hi, I'm Tvishaa Prabhu

IB Diploma student at Dhirubhai Ambani International School, Mumbai. I build AI and computer vision tools for healthcare and the environment, mostly for schools, hospitals and communities that don't usually get them.

- 🧠 Built **NeuroScan AI**, a brain tumor MRI classifier, during my research internship with Dr. Deeptarup Biswas at Boston Children's Hospital (CREST Gold Award)
- 🌱 Founder & Lead of **[Galli-Glow](https://tvishaaprabhu.github.io/galli-glow/)**: solar power and classroom air quality for underserved schools in Mumbai
- 📄 Published research on predicting classroom air quality from satellite data ([IJSDR](https://ijsdr.org/viewpaperforall.php?paper=IJSDR2610077))
- 🤖 Construction Captain, FRC Team Elev8 #7539: won the Ankara and Başkent Regionals, Excellence in Engineering at both, FIRST Championship in Houston

---

## Featured projects

### 🧠 NeuroScan AI: brain tumor detection and classification
[`neuro_scan_ai`](https://github.com/tvishaaprabhu/neuro_scan_ai) · [`neuro_scan_ai_backend`](https://github.com/tvishaaprabhu/neuro_scan_ai_backend) · [live app](https://neuro-scan-ai-final.streamlit.app/)

- Custom PyTorch CNN that classifies brain MRI scans as glioma, meningioma, pituitary tumor or no tumor
- **98.27% test accuracy**, trained on over 21,000 scans
- Grad-CAM heatmaps show which part of the scan the model based its prediction on, and MedSAM segments the tumor from a box the user draws
- Reports tumor area, width, height and max diameter, in mm when the DICOM has pixel spacing
- Reads JPG, PNG, DICOM and NIfTI; Streamlit frontend, with MedSAM on its own backend (Otsu thresholding as a fallback) after it hit Streamlit Cloud's memory limit
- Built during my internship with Dr. Deeptarup Biswas at Boston Children's Hospital; earned a CREST Gold Award

### 🌫️ Galli-Glow: solar power and clean air for Mumbai classrooms
[`air_quality_project`](https://github.com/tvishaaprabhu/air_quality_project) · [`galli-glow`](https://github.com/tvishaaprabhu/galli-glow) · [site](https://tvishaaprabhu.github.io/galli-glow/) · [paper](https://ijsdr.org/viewpaperforall.php?paper=IJSDR2610077)

- Audited 12 classrooms, secured donated solar panels and installed 16 solar light and fan units for 230 students
- Raised INR 120,000 from 20 donors for air quality sensors at 10 underserved sites across Mumbai
- XGBoost models trained on Google Earth Engine data (CAMS, MAIAC AOD, Sentinel-5P, ERA5-Land) predict indoor air quality for classrooms without sensors
- Leave-one-classroom-out validation: daily indoor PM2.5 **R² 0.62–0.76**
- Combines PM2.5, PM10, CO₂, temperature and humidity into one Healthy Classroom Environmental Index (HCEI), shown on a dashboard for teachers
- Created Clean Air Missions, a game that teaches students simple clean-air fixes; presented the project to the BMC
- Research supervised by Dr. Vivek Agarwal; published in IJSDR

### 🪸 Reef Check: coral health from reef photos and video
[`reef_check`](https://github.com/tvishaaprabhu/reef_check)

- Finds coral colonies, tracks each one across video frames and gives it a 0–100% health score (healthy, stressed, bleached, dead)
- Labels growth form (branching, massive, plate, cup, soft, fire coral) from shape and GLCM texture
- Classical computer vision (SLIC superpixels, KMeans, HSV health scoring) plus a small super-resolution CNN trained on the uploaded footage itself
- Mentored by Ms. Latifa Zaman; runs in Google Colab

### 👓 Track My Things: finding misplaced objects with smart glasses
[`track_my_things`](https://github.com/tvishaaprabhu/track_my_things) · [demo](https://www.youtube.com/watch?v=kNHpeTdgJZ8) · [Sundai Club](https://www.sundai.club/projects/f257d069-35c9-4fbb-8291-ddf01882b531)

- Built at the AI Fellowship for Young Global Leaders (MIT, 2025) for neurodivergent users and people with memory impairments
- YOLOv8 detects everyday objects, ByteTrack follows them across frames, and ResNet features re-identify each object and the room it was last seen in
- Saves the clearest image of each object and where it was last seen to Firebase, for a companion mobile app
- Pitched as a startup at the program's demo day

### 🗣️ SpeakUp and ENGin Conversational AI: English speaking practice
[`BPES_Spoken_AI_Agent`](https://github.com/tvishaaprabhu/BPES_Spoken_AI_Agent) · [`ENGin_Conversational_AI`](https://github.com/tvishaaprabhu/ENGin_Conversational_AI)

- Started from volunteering with ENGin since March 2024, teaching conversational English to Ukrainian students every week (ENGin Bronze Award, 50+ service hours)
- SpeakUp runs at the Bombay Presidency Education Society (BPES) in Mumbai: 14 conversation topics, spoken feedback on grammar and vocabulary, and a teacher dashboard
- Rebuilt for ENGin as a peer conversation partner leveled by CEFR
- Built with Whisper, GPT and text-to-speech on Streamlit

### Other projects
- [`bully_alert`](https://github.com/tvishaaprabhu/bully_alert): Flutter anti-bullying app with anonymous reporting and a distress alert to parents and teachers; 1st place at my school's coding competition
- [`MRI-Image-Viewer`](https://github.com/tvishaaprabhu/MRI-Image-Viewer): Streamlit MRI viewer with DICOM support, denoising and K-Means segmentation
- [`tvishaas-travels`](https://github.com/tvishaaprabhu/tvishaas-travels): photo site with a shuffle grid and a world map of polaroids

---

## Research and organizing

- **Publication:** "Machine Learning Prediction of Classroom Air Quality in Underserved Schools" ([IJSDR](https://ijsdr.org/viewpaperforall.php?paper=IJSDR2610077))
- **Organizing:** co-organizer of [DAIS HackED](https://dais-hacked.netlify.app), a 24-hour AI-encouraged hackathon for UN SDG problems; Head of Tech at TEDxYouth@DAIS; Head of Digital Outreach at DAIMUN

---

## Tools I use

- **Languages:** Python, JavaScript, C, Dart, Swift
- **ML and vision:** PyTorch, TensorFlow/Keras, scikit-learn, XGBoost, OpenCV, YOLOv8, ByteTrack, Grad-CAM, MedSAM
- **Data:** Google Earth Engine, pandas, pydicom, Jupyter
- **Apps:** Streamlit, FastAPI, Firebase, Flutter, GitHub Pages, OpenAI API (GPT, Whisper, TTS)
- **Hardware and CAD:** air quality sensors, Onshape, FRC robot mechanisms

---

## Contact

📫 tvishaaprabhu@gmail.com · 🌐 [Galli-Glow](https://tvishaaprabhu.github.io/galli-glow/)
