<div align="center">
  <img src="docs/sagip-banner.svg" alt="SAGIP - Smart Guard for Incident Prevention" width="100%" />
  <h1>SAGIP</h1>
  <p><b>Smart Guard for Incident Prevention</b><br />Disaster Hazard Detection System for Fire and Earthquake Preparedness</p>
  <p>
    <img src="https://img.shields.io/badge/CRITICAL-E2483F?style=for-the-badge&labelColor=1D2224" alt="Critical" />
    <img src="https://img.shields.io/badge/HIGH-F39137?style=for-the-badge&labelColor=1D2224" alt="High" />
    <img src="https://img.shields.io/badge/MEDIUM-F0C43C?style=for-the-badge&labelColor=1D2224" alt="Medium" />
    <img src="https://img.shields.io/badge/LOW-68BE74?style=for-the-badge&labelColor=1D2224" alt="Low" />
  </p>
  <p>
    <img src="https://img.shields.io/badge/Java-17%2B-2A3031?style=flat-square&labelColor=1D2224" alt="Java 17+" />
    <img src="https://img.shields.io/badge/Maven-3.8%2B-2A3031?style=flat-square&labelColor=1D2224" alt="Maven" />
    <img src="https://img.shields.io/badge/YOLOv8-ONNX_Runtime-2A3031?style=flat-square&labelColor=1D2224" alt="YOLOv8 ONNX" />
    <img src="https://img.shields.io/badge/React-TypeScript-2A3031?style=flat-square&labelColor=1D2224" alt="React TypeScript" />
  </p>
  <sub>OOP 101 Final Project &bull; Team Rocket (Team 10)<br />Batangas State University – The National Engineering University, Alangilan Campus</sub>
</div>

<p align="center">
  <a href="#overview">Overview</a> &middot;
  <a href="#features">Features</a> &middot;
  <a href="#oop-principles">OOP</a> &middot;
  <a href="#project-structure">Structure</a> &middot;
  <a href="#how-to-run">How to Run</a> &middot;
  <a href="#sample-output">Sample Output</a> &middot;
  <a href="#the-team">Team</a>
</p>

---

## Overview

<p align="justify">
SAGIP scans a room through a webcam, identifies the objects in it, and flags the ones that could become dangerous during a <b>fire</b> or an <b>earthquake</b>. Every detected object gets a color-coded box, a hazard tag, a confidence score, and a list of risks, drawn right on the live feed:
</p>

```text
[E] CHAIR (42%)
risks:
  • may fall during an earthquake
  • combustible objects
```

<p align="justify">
The workflow follows the three steps in the app's Manual page:
</p>

| 1. Start | 2. Review | 3. Respond |
| --- | --- | --- |
| Open a new assessment and point the camera at the space. | Check the detected hazards and their severity. | Follow the suggested actions and save the assessment. |

SAGIP comes in two versions:

- **Desktop application (main deliverable):** Java Swing, JavaCV, Sarxos Webcam, and YOLOv8 through ONNX Runtime. `SAGIP.java` launches it, and the classes live in `GUI/`.
- **Web application (companion):** React, TypeScript, and TensorFlow.js COCO-SSD (`src/App.tsx`).

Full details are in the [Project Proposal](docs/Project-Proposal.pdf).

---

## Problem and Objectives

<p align="justify">
<b>Problem.</b> The Philippines faces earthquakes, fires, and typhoons every year, and many injuries come from hazards that were in plain sight but unnoticed: an iron left plugged in, an overloaded extension cord, an unsecured tall shelf. Households, schools, and offices rarely have a simple, consistent way to check their spaces, and fixing a hazard beforehand costs far less than responding afterward.
</p>

<b>Objectives.</b>

1. Detect everyday objects in a live camera feed with a real YOLOv8 model.
2. Tag each object by hazard type, `[F]` fire or `[E]` earthquake, using a class hierarchy.
3. Assign each object a severity level and compute an overall risk for the scene.
4. Explain why each object is a risk and show a safety advisory.
5. Let users save an assessment and review it later.
6. Apply the core object-oriented principles in a clean code base.

**Target users.**

| User | How they use SAGIP |
| --- | --- |
| Homeowners and household members | Scan the kitchen, bedroom, and living room for fire and earthquake hazards. |
| School and office safety officers | Check classrooms, offices, and storage areas, and keep saved scans for audits and drills. |
| Barangay DRRM personnel | Review scans from community spaces and decide which areas need attention first. |

---

## Features

- **Live hazard detection** with YOLOv8, an on-screen detection counter, and a legend that explains the colors and tags.
- **Scenario-based risk rules** with separate Earthquake, Fire, and Flood scenario classes.
- **Overall scene risk** computed from every detection.
- **Storage page** to browse saved scans, open one with **VIEW**, remove it with **DELETE**, or wipe the list with **CLEAR ALL**.
- **Light and dark themes** on every page, plus an animated neighborhood main menu.

**Risk levels (box color)**

| Level | Meaning |
| --- | --- |
| ![Critical](https://img.shields.io/badge/CRITICAL-E2483F?style=flat-square) | Immediate danger. Fix or remove this hazard first. |
| ![High](https://img.shields.io/badge/HIGH-F39137?style=flat-square) | Serious hazard likely to cause injury or damage. Address as soon as possible. |
| ![Medium](https://img.shields.io/badge/MEDIUM-F0C43C?style=flat-square) | Moderate risk. Schedule a fix and keep monitoring. |
| ![Low](https://img.shields.io/badge/LOW-68BE74?style=flat-square) | Minor risk. Keep it in mind during routine safety checks. |

**Hazard types (label tag)**

| Tag | Meaning |
| --- | --- |
| `[F]` | Fire hazard: objects that can start or spread a fire. |
| `[E]` | Earthquake hazard: objects that can fall or topple during shaking. |

---

## Technologies

| Layer | Tools |
| --- | --- |
| Desktop app | Java 17+, Java Swing, Maven |
| Camera and detection | JavaCV (OpenCV), Sarxos Webcam Capture, YOLOv8n through Microsoft ONNX Runtime |
| Web app | React, TypeScript, Vite, Tailwind CSS, TensorFlow.js COCO-SSD |
| Storage | Local JSON (`scans.json`) and PNG snapshots |

---

## OOP Principles

| Principle | Where it appears in SAGIP |
| --- | --- |
| **Encapsulation** | `HazardItem` keeps the label, confidence, bounding box, and per-scenario risks in private fields with accessors. `CameraDetectionEngine` hides webcam resources, capture threads, and frame buffers behind `startCameraStream()`, `stopCameraStream()`, and `toggleCamera()`. `YoloOnnxDetector` isolates ONNX tensor preparation, inference, and non-maximum suppression. `ScanStorageManager` owns all reading and writing of `scans.json` and PNG files. `SagipTheme` groups the light and dark palettes. |
| **Abstraction** | `DisasterScenario` is an abstract class that defines `evaluateOverallRisk()`, `getAdvisoryWarning()`, `getHazardRisk()`, and `getHazardExplanation()`. The interfaces `DetectionListener` and `ScreenNavigator` decouple camera updates from the UI and define navigation between screens. |
| **Inheritance** | `EarthquakeScenario`, `FireScenario`, and `FloodScenario` extend `DisasterScenario`. `CameraPage`, `CameraViewportPanel`, `MenuBackground`, and `ContrastPanel` extend `JPanel`. |
| **Polymorphism** | The camera viewport works with a `DisasterScenario` reference, so each scenario's own rules run at runtime with no hardcoded scenario branches. |

Also used: collections (`List<HazardItem>`, `List<SavedScanRecord>`), `try-catch` exception handling around the camera, model, and file access, an `enum` for `RiskLevel`, and a unit test for `ScanStorageManager`.

---

## Project Structure

```text
SAGIP/
├── SAGIP.java                  Entry point (main method)
├── GUI/                        Desktop application classes
│   ├── CameraPage, CameraViewportPanel, MenuBackground, ContrastPanel      interface
│   ├── CameraDetectionEngine, YoloOnnxDetector, DetectionListener          detection
│   ├── DisasterScenario, EarthquakeScenario, FireScenario, FloodScenario   risk rules
│   ├── HazardItem, RiskLevel                                               hazard data
│   ├── ScanStorageManager, SavedScanRecord, SavedDetectionEntry            storage
│   └── DisasterHazardSystemApp, ScreenNavigator, SagipTheme                app shell, theme
├── src/                        Web app (App.tsx, hazards.ts, components/) and Java tests
├── docs/                       Banner, proposal, UML diagram, screenshots
├── FrontEnd/Documentary/       Team development log
├── pom.xml  run.bat  run.sh  yolov8n.onnx
└── package.json  index.html  vite.config.ts  .env.example
```

<details>
<summary><b>View the UML / system diagram</b></summary>
<br />
<img src="docs/UML-Diagram.png" alt="SAGIP UML and system architecture diagram" width="100%" />
</details>

---

## How to Run

```bash
git clone https://github.com/jacobcornejo74/SAGIP.git
cd SAGIP
```

**Desktop app**

- Requirements: JDK 17+, Maven 3.8+, a webcam, and `yolov8n.onnx` in the project root. If the file is missing, the app tries to download it on first run, which needs internet.
- VS Code: open the folder, install the *Extension Pack for Java*, open `SAGIP.java`, select the **SAGIP** configuration in Run and Debug, and press `F5`.
- Windows: run `run.bat` or `mvn clean compile exec:java`.
- macOS / Linux: `chmod +x run.sh && ./run.sh`.

Then click **START**, click **START CAMERA**, point the camera at a space, and click **SAVE SCAN** to keep the result. Saved scans go to `sagip-storage/scans.json` and `sagip-storage/captures/scan_<id>.png`, and appear on the **STORAGE** page.

**Web app** (Node.js 20+ and npm)

```bash
npm install
npm run dev
```
Then open `http://localhost:3000`.

---

## Sample Output

Every screen supports both themes, so each one is shown in light and dark mode.

### Live hazard detection

The main output of SAGIP. Each detected object gets a color-coded box, a `[F]` or `[E]` tag, its confidence, and its risk list. The legend on the right explains the colors and tags, and the counter shows the number of detections.

<div align="center">
  <img src="screenshots/CameraPage_light.png" alt="Live hazard detection with bounding boxes, tags, and risk lists (light mode)" width="100%" />
  <br />
  <sub><b>Light mode, camera live:</b> five detections with their hazard tags and risk lists</sub>
</div>

<br />

<div align="center">
  <img src="screenshots/CameraPage_dark.png" alt="Camera page on standby with the legend (dark mode)" width="100%" />
  <br />
  <sub><b>Dark mode, camera on standby:</b> the legend explains risk levels and hazard types before scanning</sub>
</div>

### Main menu

<table>
  <tr>
    <th width="50%">Light mode</th>
    <th width="50%">Dark mode</th>
  </tr>
  <tr>
    <td><img src="screenshots/MainPage_light.png" alt="Main menu, light mode" width="100%" /></td>
    <td><img src="screenshots/MainPage_dark.png" alt="Main menu, dark mode" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Daytime neighborhood scene with START, STORAGE, THEME, and MANUAL</sub></td>
    <td align="center"><sub>The same scene at night; the saved-assessment count updates in STORAGE</sub></td>
  </tr>
</table>

### Storage

Saved scans appear as a list with a thumbnail, risk level, detection count, timestamp, file path, and the detected objects, plus **VIEW** and **DELETE** buttons.

<table>
  <tr>
    <th width="50%">Light mode</th>
    <th width="50%">Dark mode</th>
  </tr>
  <tr>
    <td><img src="screenshots/Files_light.png" alt="Storage page, light mode" width="100%" /></td>
    <td><img src="screenshots/Files_dark.png" alt="Storage page, dark mode" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Two saved assessments</sub></td>
    <td align="center"><sub>Six saved assessments with different risk levels</sub></td>
  </tr>
</table>

<div align="center">
  <img src="screenshots/Filesshowcase_dark.png" alt="Saved capture opened with VIEW" width="85%" />
  <br />
  <sub><b>VIEW:</b> opens the saved capture with its boxes and risk cards at full size</sub>
</div>

### Manual

<table>
  <tr>
    <th width="50%">Light mode</th>
    <th width="50%">Dark mode</th>
  </tr>
  <tr>
    <td><img src="screenshots/Manual_light.png" alt="Manual page, light mode" width="100%" /></td>
    <td><img src="screenshots/Manual_dark.png" alt="Manual page, dark mode" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Start, Review, Respond</sub></td>
    <td align="center"><sub>Start, Review, Respond</sub></td>
  </tr>
</table>

## Known Limitations

- **Hazards are inferred from object types.** YOLOv8n recognizes 80 general COCO classes. It cannot see flames, smoke, standing water, or structural cracks, so risk levels come from programmed rules and not from sensing the hazard itself.
- **Pre-trained model only.** SAGIP does not train or learn, and the same object gets the same rating in every room.
- **Camera-dependent.** Poor lighting, clutter, and partly hidden objects lower accuracy.
- **Indoor, one room at a time, desktop only.** Saved scans stay on the same computer.
- **Not a prediction or response system.** SAGIP does not predict disasters, sound alarms, or contact emergency services.
- **Not a professional inspection.** Results are for education and prevention, not a certified safety assessment.

## Future Improvements

- Train a model that detects fire, smoke, and standing water directly.
- Add corrective-action recommendations for each hazard.
- Make risk context-aware, for example a flammable item near a heat source.
- Export reports as PDF or JSON, and add alerts for `CRITICAL` findings.
- Add Filipino-language support.

---

## The Team

**Team Rocket**, Team 10 &bull; Section: CS-2101

<table>
  <tr>
    <th align="left" width="20%">Member</th>
    <th align="left" width="16%">SR-Code</th>
    <th align="left" width="40%">Role</th>
    <th align="left" width="24%">GitHub</th>
  </tr>
  <tr>
    <td><b>Camantigue, Martin Joshua S.</b></td>
    <td nowrap>25-02203</td>
    <td>Programmer / Documentation Lead: supporting modules, README, screenshots, testing</td>
    <td><a href="https://github.com/Darblight">@Darblight</a></td>
  </tr>
  <tr>
    <td><b>Cornejo, Jacob L.</b></td>
    <td nowrap>25-08037</td>
    <td>Project Leader / System Design Lead: requirements, class design, UML, code review</td>
    <td><a href="https://github.com/jacobcornejo74">@jacobcornejo74</a></td>
  </tr>
  <tr>
    <td><b>Eslit, John Dan Racel C.</b></td>
    <td nowrap>25-00250</td>
    <td>Lead Programmer: core classes, OOP features, repository and merges, exception handling</td>
    <td><a href="https://github.com/danElsit">@danElsit</a></td>
  </tr>
</table>

---

## Acknowledgment

<p align="justify">
We sincerely thank our OOP 101 professor, Ms. Fatima Marie Agdon, for her guidance, patience, and encouragement. Her feedback helped us move from our first idea to a project that fits the course, and it pushed us to apply object-oriented principles properly.
</p>

<p align="justify">
We also thank the open-source projects behind SAGIP: Ultralytics YOLOv8, ONNX Runtime, JavaCV and OpenCV, Sarxos Webcam Capture, TensorFlow.js, React, Vite, and Tailwind CSS.

## Thank You!

<p align="justify">
Thank you for reading about SAGIP. We built it so that a hazard check is as simple as pointing a camera, and we hope it helps more people prepare for a fire or an earthquake before it happens.
</p>
</p>

<div align="center">
  <sub>SAGIP &bull; Fire &amp; Earthquake Preparedness</sub>
</div>
