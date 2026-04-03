# ❤️ Stable Core-Filling Heart

A high-performance HTML5 Canvas animation featuring a self-assembling heart. Particles fly in from the screen edges and gradually fill the heart from the outer border toward the center, eventually locking into a stable, pulsing "beating" state.

## 🚀 Features

* **Dynamic Filling:** Particles spawn based on a progression logic that fills the heart's volume rather than just the outline.
* **Stability Logic:** As the heart reaches its maximum particle count (3,500), jitter decreases and friction increases to "lock" particles into a smooth, stable pulse.
* **Realistic Heartbeat:** Uses a double-exponential pulse formula to mimic a natural human heart rhythm ($S_1$ and $S_2$ sounds).
* **Pure CSS Glow:** Utilizes `drop-shadow` filters and `lighter` composite operations for a vibrant neon-red aesthetic.

## 🛠️ Built With

* **HTML5 Canvas** - High-performance rendering.
* **JavaScript (ES6)** - Particle physics and mathematical heart functions.
* **CSS3** - Layout and glow effects.

## 📝 Mathematical Core

The shape is generated using the parametric heart equation:
$$x = 16\sin^3(t)$$
$$y = -(13\cos(t) - 5\cos(2t) - 2\cos(3t) - \cos(4t))$$

## 🖥️ Usage

1. Clone this repository or download the `index.html` file.
2. Open `index.html` in any modern web browser.
3. Watch the particles assemble into a stable, beating heart.

---
*Created with ❤️ by Chitra-ai-coder*
