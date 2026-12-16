================================================================================
AUTONOMOUS COUNTER-UAS: DUAL-VISION AI INTERCEPTOR & GROUND EARLY-WARNING SYSTEM
================================================================================

An advanced, multi-stage Counter-Unmanned Aerial Systems (C-UAS) architecture designed 
to detect, classify, range, and neutralize low-radar-cross-section (RCS) aerial threats 
using a hybrid computer vision pipeline and real-time kinetic guidance.


--------------------------------------------------------------------------------
1. SYSTEM ARCHITECTURE & WORKFLOW
--------------------------------------------------------------------------------

The system operates across two cohesive operational phases to bridge long-range 
surveillance with autonomous terminal interception:

[Phase 1: Ground Early-Warning Station]
 Wide-Angle Optical Camera ──> YOLO Target Detection ──> Swin Transformer Classification ──> Pinhole Ranging Geometry
                                                                                                    │
                                                                                                    ▼
[Phase 2: Interceptor Seeker]                                                          [Mission Dashboard HUD]
 Thermal/IR Seeker ──> Onboard YOLO Tracking ──> Pixel-Error Computation ──> Real-Time Yaw/Pitch Fin Actuation


--- Phase 1: Ground-Based Early Warning & Ranging ---
* Optical Scanning & Detection: A wide-angle ground-based camera continuously 
  monitors the airspace, leveraging YOLO for instant bounding-box localization 
  of aerial targets.
* Fine-Grained Classification: Target crops are passed through a Vision Transformer 
  (Swin Transformer / ViT) trained on specialized tactical UAS profiles 
  (e.g., Shahed-136/238, MQ-9 Reaper, Mohajer-6, DJI-class platforms).
* Passive Distance Estimation: By cross-referencing the identified target class 
  with its known physical dimensions and the optical camera's calibrated focal 
  length (f), the system computes real-time distance and trajectory without active 
  RF emissions, ensuring complete electronic counter-countermeasures (ECCM) resilience.


--- Phase 2: Interceptor Launch & Terminal IR Guidance ---
* Scramble & Thermal Lock: Upon threat verification, the interceptor scrambles, 
  utilizing an onboard Infrared (IR) / Thermal camera seeker.
* Autonomous Tracking: The interceptor's embedded YOLO model locks onto the thermal 
  signature of the target in flight.
* Dynamic Fin Guidance: The seeker computes pixel deviation from the optical center 
  crosshair, translating errors into real-time Yaw and Pitch fin actuation commands 
  for terminal interception.


--------------------------------------------------------------------------------
2. KEY TECHNICAL HIGHLIGHTS
--------------------------------------------------------------------------------
* Dual-Camera Architecture: Seamless integration of wide-field ground optical 
  surveillance with high-refresh airborne IR thermal tracking.
* Hybrid AI Pipeline: Fast object localization via YOLO coupled with robust 
  fine-grained classification via Vision Transformers.
* Passive Ranging Geometry: Pinhole camera math utilizing categorical dimension 
  lookup databases.
* Mission Control Dashboard: Custom-built CustomTkinter GUI providing real-time 
  telemetry, live video feeds, target classification badges, calculated standoff 
  distances, and actuator command logs.


--------------------------------------------------------------------------------
3. TECH STACK
--------------------------------------------------------------------------------
* Core Language: Python (3.10+)
* Deep Learning Frameworks: PyTorch, Torchvision
* Object Detection & Classification: Ultralytics YOLO, Vision Transformers (Swin / ViT)
* GUI & Telemetry: CustomTkinter, OpenCV
* Hardware Interfacing: Serial communication / telemetry parsing for flight 
  controllers and actuator PWM drivers


--------------------------------------------------------------------------------
4. INSTALLATION & SETUP
--------------------------------------------------------------------------------
1. Clone the repository:
   git clone https://github.com/your-username/autonomous-counter-uas.git
   cd autonomous-counter-uas

2. Create a virtual environment & install dependencies:
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   pip install -r requirements.txt

3. Configure Weights & Models:
   * Place your trained YOLO weights (yolov11.pt / custom weights) and Vision 
     Transformer checkpoints inside the weights/ directory.

4. Run the Mission Control Dashboard:
   python main.py


--------------------------------------------------------------------------------
5. DASHBOARD PREVIEW
--------------------------------------------------------------------------------
The CustomTkinter mission dashboard provides operators with live situational awareness:
* Airspace Feed: Bounding boxes, confidence scores, and classification tags.
* Telemetry HUD: Real-time altitude, calculated slant range, target bearing, 
  and interceptor lock status.
* Actuator Telemetry: Live feedback loops for pitch/yaw fin servo commands.


--------------------------------------------------------------------------------
6. APPLICATIONS & DOMAIN
--------------------------------------------------------------------------------
* Asymmetrical Air Defense: Mitigating low-altitude, low-RCS loitering munitions 
  and small commercial drones modified for reconnaissance or payload delivery.
* Critical Infrastructure Protection: Autonomous perimeter defense for high-value 
  strategic assets.



--------------------------------------------------------------------------------
9. Expected hardware
--------------------------------------------------------------------------------
* Fiber-glass/3d-print  missile body.
* Micro processor(brain).
* 90mm EDF / esc / battery.
* servo motors metal gear.
