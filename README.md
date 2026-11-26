🛡️ Safety Surveillance System

AI-Powered Workplace Safety Monitoring Using Computer Vision

An intelligent workplace safety surveillance system designed to monitor industrial environments, detect safety violations, identify potential hazards, and improve worker safety using AI and computer vision.

📌 Project Overview

The **Safety Surveillance System** is an AI-powered monitoring application that uses YOLO-based object detection models to analyze images, videos, and live webcam streams.

The system monitors workplace safety by detecting Personal Protective Equipment (PPE) compliance, identifying fire and smoke hazards, and analyzing the proximity of workers to potentially dangerous machinery and vehicles.

It also provides a web-based interface for uploading media, processing footage, viewing detection results, monitoring alerts, and tracking safety statistics.

✨ Key Features

1. PPE Compliance Detection
- Detects workers and their protective equipment.
- Identifies missing safety helmets and safety vests.
- Classifies workers based on PPE compliance.
- Generates alerts for detected safety violations.

2. Fire and Smoke Detection
- Detects fire and smoke using a dedicated YOLO model.
- Highlights detected hazards in processed frames.
- Generates high-priority alerts for potential fire and smoke incidents.

3. Worker–Machinery Proximity Monitoring
- Identifies machinery and vehicles in the monitored environment.
- Analyzes the proximity of non-compliant workers to detected hazards.
- Generates high and critical severity alerts based on proximity thresholds.

4. Real-Time Monitoring
- Supports live webcam-based surveillance.
- Processes image and video inputs.
- Displays detection results with bounding boxes and labels.

5. Alert Management and Logging
- Generates severity-based safety alerts.
- Maintains an alert history.
- Captures event snapshots.
- Supports optional audio notifications.
- Stores monitoring statistics and session summaries.

6. Web-Based Dashboard
- Flask-powered web application.
- Image and video upload functionality.
- Processing status and progress tracking.
- Detection statistics and alert history.
- Processed media preview and results.

🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| YOLO (Ultralytics) | Object detection |
| PyTorch | Deep learning |
| OpenCV | Image and video processing |
| NumPy | Numerical computation |
| Flask | Backend and web application |
| Flask-CORS | Cross-origin resource handling |
| HTML, CSS, JavaScript | Web interface |

⚙️ System Architecture

The system follows a computer vision-based processing pipeline:

1. **Input Acquisition:** Receives images, video files, or live webcam streams.
2. **Object Detection:** Uses YOLO models to identify people, PPE items, machinery, vehicles, fire, and smoke.
3. **Safety Analysis:** Evaluates PPE compliance and worker proximity to detected hazards.
4. **Alert Generation:** Generates alerts according to the type and severity of detected safety events.
5. **Output Visualization:** Displays annotated frames, monitoring statistics, and detection results through the web interface.

📂 Project Structure

```text
Safety-Surveillance/
│
├── models/
│   ├── best.pt
│   └── fire_smoke_detection.pt
│
├── templates/
│   ├── index.html
│   ├── history.html
│   └── webcam.html
│
├── app.py
├── surveillance.py
├── requirements.txt
└── README.md
```

🚀 Installation and Setup

Prerequisites

- Python 3.10
- pip package manager
- Webcam (for live monitoring)
- Compatible trained YOLO model weights

1. Clone the Repository

```bash
git clone https://github.com/tej-art/Safety-Surveillance.git
```

2. Navigate to the Project Directory

```bash
cd Safety-Surveillance
```

3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

4. Install Dependencies

```bash
pip install -r requirements.txt
```

5. Configure Model Weights

Place the trained YOLO model weights in the `models/` directory:

- `best.pt` – PPE detection model
- `fire_smoke_detection.pt` – Fire and smoke detection model

Ensure the model files are compatible with the detection classes expected by the application.

6. Run the Application

```bash
python app.py
```

Open the following address in your browser:

```text
http://127.0.0.1:5001
```

🎯 Applications

- Industrial and manufacturing facilities
- Construction sites
- Workplace safety monitoring
- Machinery and equipment safety
- Fire and smoke hazard monitoring
- Automated PPE compliance monitoring

🔮 Future Enhancements

- Integration with IP cameras and multiple CCTV streams.
- Cloud-based monitoring and centralized reporting.
- Advanced analytics and historical safety insights.
- Email and mobile notification integration.
- Improved worker tracking and hazard prediction.
- Scalable multi-location surveillance support.

👨‍💻 Author

**Thejas**

GitHub: [@tej-art](https://github.com/tej-art)

---

*An AI-driven approach towards safer and smarter workplaces.*
