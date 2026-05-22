# 🚀 Space Museum Odyssey

**Interactive 3D Atlas of the Solar System**

[![Unity](https://img.shields.io/badge/Unity-6-blue.svg)](https://unity.com/)
[![C#](https://img.shields.io/badge/C%23-11-green.svg)](https://docs.microsoft.com/en-us/dotnet/csharp/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 📖 About the Project

Space Museum Odyssey is an interactive application for exploring the Solar System. The project was developed as part of the academic discipline "Development of Interactive Multimedia Applications" and serves as a practical work by a 4th-year student of BSTU "VOENMEH" named after D.F. Ustinov.

The user controls a space shuttle, freely moving through outer space, approaching planets and studying their astronomical characteristics.

---

## 🎮 Features

| Feature | Description |
|---------|-------------|
| 🎮 Free Control | Movement in all directions, mouse camera rotation, boost |
| 🌍 Orbital Motion | Planets move in elliptical trajectories around the Sun |
| ⚡ Axial Rotation | Planets rotate around their own axes considering astronomical features (Earth's axial tilt, Venus retrograde rotation, Uranus rotating "on its side") |
| 🔭 Interactive Selection | Aim the crosshair and press RMB to get detailed information about a planet |
| 🪨 Asteroid Belt | Thousands of asteroids with individual rotation and hover highlighting |
| 🛰️ ISS | Realistic rotation of the International Space Station around Earth |
| ☀️ Sun Pulse | Dynamic changes in the star's glow and corona |
| ⏰ Time Control | Slow down, normalize, or speed up planetary motion |
| 🧭 Interface | Compass, speedometer, distance meter to Earth and Sun, information panel |

---

## 🕹️ Controls

| Action | Keys |
|--------|------|
| Move Forward / Backward | `W` / `S` or `↑` / `↓` |
| Move Left / Right | `A` / `D` or `←` / `→` |
| Up / Down | `Q` / `E` |
| Camera Rotation | Mouse |
| Boost | `Left Shift` |
| Select Planet / Object | `RMB` (Right Mouse Button) |
| Deselect | `RMB` on empty space or `ESC` |
| Slow Down Time | `Z` |
| Normal Speed | `X` |
| Speed Up Time | `C` |

---

## 🛠️ Technologies

| Technology | Purpose |
|------------|---------|
| **Unity 6** | Game engine |
| **C# 11** | Programming language |
| **Unity Input System** | Input handling |
| **TextMeshPro** | User interface |
| **Universal Render Pipeline (URP)** | Rendering |
| **Blender 5** | 3D modeling of planets, asteroids, ISS |

---

## 📁 Project Architecture

The project is built on Unity's component-oriented architecture. Main scripts:

| Script | Purpose |
|--------|---------|
| `SpaceshipController` | Space shuttle control |
| `EllipseOrbitAllPlanets` | Planetary orbital motion |
| `PlanetSelector` | Object selection and information display |
| `AsteroidBeltGenerator` | Asteroid belt generation |
| `AsteroidRotator` | Individual asteroid rotation |
| `ISSRotation` | ISS motion around Earth |
| `SunPulse` | Sun pulsation effect |
| `TimeManager` | Global time scale control |
| `DistanceDisplay` | Distance display to Earth and Sun |
| `SimpleCompass` | Direction display |

---

## 📥 Installation and Launch

### System Requirements

| Component | Minimum Requirements |
|-----------|----------------------|
| **OS** | Windows 10 / 11 |
| **CPU** | Intel Core i5 or equivalent |
| **RAM** | 8 GB |
| **GPU** | DX11 / DX12 compatible |
| **Storage** | 2 GB |

### Launch Instructions

1. Clone the repository:
```bash
git clone https://github.com/your-username/space-museum-odyssey.git