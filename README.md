# psg_3d-1
This is the 3d desing for the psg itech view for the yuva intern.
# 3D Interactive Campus Map (Exterior & Interior)

An interactive 3D web-based campus map built with **Three.js** that lets users explore a full college campus exterior and step inside academic blocks to inspect detailed multi-floor interiors.

## Features

### Exterior Campus View
- **8 Academic Blocks (Blocks A–H):** 6-story buildings featuring sandstone walls, white portal frames, windows, lift shafts, and connecting skybridges.
- **Campus Facilities:** Includes a domed Main Auditorium, Campus Canteen, Common Restrooms, Boys & Girls Hostels, Solar Parking sheds, roads, walkways, and greenery.
- **Interactive HUD:** Click any building or facility to view its details. Floating 3D labels identify each structure.

### Interior Floor View
- **Enterable Blocks:** Select any Academic Block (A–H) and click **Enter Block Interior** to switch to the indoor view.
- **Floor Switcher (Floors 1–6):** Seamlessly switch between all 6 floors of the selected block.
- **Detailed Room Layouts:** Each floor features a central corridor, Lift Lobby, and 12 rooms:
  - **Classrooms:** Equipped with green boards and rows of wooden desks/benches.
  - **Computer & AI Labs:** Furnished with dual-monitor workstations.
  - **Admin Cabins & Restrooms:** Clearly labeled and clickable for room IDs (e.g., `C-101`).

## Tech Stack
- **HTML5 & CSS3** (Single-file setup with responsive HUD overlay)
- **JavaScript (ES6)**
- **Three.js (r128)** & **OrbitControls** (loaded via CDN)

## Controls
| Action | Control |
| :--- | :--- |
| **Rotate Camera** | Left Click + Drag |
| **Zoom In / Out** | Mouse Scroll |
| **Pan Camera** | Right Click + Drag |
| **Inspect Building / Room** | Left Click on any structure or room |

## Getting Started

No installation, build tools, or local server required.

1. Download or clone the repository.
2. Open `index.html` in any modern web browser (Chrome, Edge, Firefox, or Safari).
   > **Note:** An active internet connection is required
