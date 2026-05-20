# 🌌 Relativity Playground

**Author:** Suyong Choi (Korea University)

Welcome to the **Relativity Playground**! This is a premium, interactive, dark-mode web application designed to visualize the counter-intuitive physics of Albert Einstein's **Special Relativity**. 

---

## 🚀 Active Workspace Recommendation
To interact with, run, and modify this project efficiently, please set this directory as your active workspace:
👉 **`C:\Users\Alesi\.gemini\antigravity\scratch\relativity-playground`**

---

## 🛠️ Modules Included

### 1. **The Warp Drive (Relativistic Flight Simulator)**
Fly through a starfield approaching the speed of light ($v \to c$). Adjust your velocity $\beta = v/c$ and watch three crucial relativistic phenomena occur in real-time:
* **Relativistic Aberration:** Light rays concentrate towards your direction of travel. Stars in front of you compress into a small circular cone of light, while the sky behind becomes a dark void.
* **Relativistic Doppler Effect:** Wavelengths shift depending on your relative velocity and angle of observation. Ahead, stars shift from warm yellow/white to blue, violet, and ultraviolet (UV), eventually fading into the invisible spectrum. Behind, they redshift into the infrared and radio bands.
* **Relativistic Beaming (Searchlight Effect):** Photon emission becomes highly directional. Stars in front grow incredibly bright, while stars behind dim and disappear.
* **UV/IR Spectral Vision Filter:** An overlay that maps invisible UV and IR bands into the visible spectrum, allowing you to see what stars "reveal" themselves as you speed up.

### 2. **The Minkowski Lab (Interactive Spacetime Diagram)**
Interact directly with the math of spacetime:
* Drag your velocity slider to see the coordinate axes of the moving frame ($x', t'$) rotate and squeeze towards the $45^\circ$ light cone.
* Witness **The Relativity of Simultaneity** by placing custom events on the diagram and watching their temporal order swap depending on your frame of reference.

### 3. **The Light Clock Lab (Time Dilation)**
Visualize time dilation in its classic thought-experiment form:
* Compare a stationary light clock to a moving one.
* Observe the diagonal, elongated path a photon must travel between mirrors in the moving frame.
* Watch the Lorentz factor $\gamma = \frac{1}{\sqrt{1-\beta^2}}$ calculate live, showing exactly how many times slower the moving clock ticks.

---

## 📐 Mathematical Formulas Applied

### 1. Relativistic Aberration
$$\cos\theta' = \frac{\cos\theta + \beta}{1 + \beta \cos\theta}$$
where:
* $\theta$ is the angle of a star in the rest frame.
* $\theta'$ is the apparent angle in the moving frame.
* $\beta = v/c$ is the velocity ratio.

### 2. Relativistic Doppler Effect
$$\lambda' = \lambda \cdot \gamma (1 - \beta \cos\theta)$$
where:
* $\lambda$ is the emitted wavelength.
* $\lambda'$ is the observed wavelength.
* $\gamma = \frac{1}{\sqrt{1-\beta^2}}$ is the Lorentz factor.

### 3. Relativistic Beaming (Searchlight Effect)
$$I' = I \cdot D^4$$
where:
* $I$ is the original star intensity.
* $I'$ is the observed intensity.
* $D = \frac{1}{\gamma (1 - \beta \cos\theta)}$ is the relativistic Doppler factor.

---

## 🏃 How to Run
The entire application has been compiled and consolidated into a **fully standalone, self-contained `index.html` file**. 

To run the playground:
* **Double-click `index.html`** in this directory to open it instantly in any modern web browser.
* No local development server or external assets are required, though you can still host it locally if desired using `python -m http.server 8000` or `npx serve .`.

*Note: The standalone nature makes it perfect for sharing, distributing, or embedding in presentations and educational platforms.*
