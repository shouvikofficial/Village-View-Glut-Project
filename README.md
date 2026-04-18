# Village View 2D (FreeGLUT)

A beautiful, animated 2D village scenery project built using C++ and OpenGL (FreeGLUT). The project features a fully dynamic environment with looping animations, moving elements, an interactive day-night cycle, and high-quality 2D aesthetics.

## 🌟 Features
- **Interactive Day & Night Cycle:** Press a key to seamlessly transition between bright daylight and starry nights.
- **Dynamic Sky:** Volumetric, realistically shaded clouds and flocks of birds that float across the horizon (and go to sleep at night).
- **Bustling Environment:** 
  - A traditional, hand-crafted wooden sampan boat rowed realistically by an animated boatman.
  - Vibrant fishes bobbing and swimming under the water.
  - Villagers patrolling and conversing in front of their homes.
- **Stunning Scenery:** Detailed trees, a glowing sun, a rising moon, twinkling stars, and warmly colored village houses.

## 🛠️ Prerequisites
To build and run this project, you will need:
- A **C++ Compiler** (e.g., MinGW for Windows or GCC for Linux/macOS)
- The **FreeGLUT Library** installed and configured.
- **Code::Blocks IDE** (Optional) – A Code::Blocks workspace file (`Nahid.cbp`) is included in the repository for easy immediate mounting on Windows workspaces.

## 🚀 How to Run

### Using Code::Blocks (Windows)
1. Open the `Nahid.cbp` project file inside your Code::Blocks IDE.
2. Make sure you have the FreeGLUT library correctly linked across your Compiler and Linker settings.
3. Click **Build and Run** (or press F9)!

### Using the Command Line
If you are compiling manually via terminal using `g++`:

```bash
g++ main.cpp -o VillageView -lfreeglut -lopengl32 -lglu32
./VillageView
```

## 🎮 Controls
- **[SPACEBAR]** : Instantly toggle the Day / Night cycle. 

## 📝 Usage
Feel free to use, modify, or extend this code to learn more about raw OpenGL 2D graphics, object translation, and hierarchical animations (glPushMatrix/glPopMatrix)!
