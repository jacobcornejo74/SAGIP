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
    <a href="#1-running-the-java-desktop-application">Desktop App (Java Swing)</a> &bull;
    <a href="#2-running-the-web-application">Web App (React)</a> &bull;
    <a href="#3-local-storage-and-json-archive">JSON &amp; Capture Storage</a> &bull;
    <a href="#4-object-oriented-programming-oop-architecture">OOP Architecture</a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Java-17%2B-F39137?style=for-the-badge&labelColor=1D2224" alt="Java 17+" />
    <img src="https://img.shields.io/badge/Maven-3.8%2B-2A3031?style=for-the-badge&labelColor=1D2224" alt="Maven" />
    <img src="https://img.shields.io/badge/YOLOv8-ONNX_Runtime-E2483F?style=for-the-badge&labelColor=1D2224" alt="YOLOv8 ONNX" />
    <img src="https://img.shields.io/badge/React-TypeScript-68BE74?style=for-the-badge&labelColor=1D2224" alt="React TypeScript" />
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

## 1. Running the Java Desktop Application

### Prerequisites
- Java Development Kit (JDK) 17 or higher
- Apache Maven 3.8 or higher
- Built-in webcam or external USB camera

### Running in VS Code
1. Open the project root folder in VS Code.
2. Install the **Extension Pack for Java** if not already installed.
3. Open `SAGIP.java`.
4. Press `F5` or click **Run**.

### Running via Terminal
- **Windows**:
  Run `run.bat` or execute:
  ```cmd
  mvn clean compile exec:java
  ```

- **macOS / Linux**:
  Run `run.sh` or execute:
  ```bash
  chmod +x run.sh
  ./run.sh
  ```

---

## 2. Running the Web Application

### Prerequisites
- Node.js 18 or higher
- npm

### Commands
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
