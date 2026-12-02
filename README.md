# 🤖 Warehouse AI: Q-Learning Path Optimizer

A delivery robot that **learns** the shortest route through a warehouse. The learning happens in **C** using Q-Learning (reinforcement learning), and the result is shown as an interactive simulation in the **browser**.

![Warehouse AI screenshot]<img width="584" height="584" alt="image" src="https://github.com/user-attachments/assets/ae5c4d4d-6481-4939-9fea-e0adf5225cf2" />


## 🧠 How it works

1. `train_robot.c` trains a robot on an 8x8 warehouse map for 2,000 episodes.
2. The robot learns by trial and error. It gets a small penalty for every step, a big penalty for crashing into a shelf or wall, and a big reward for reaching the package.
3. The trained Q-table is exported to `web/js/brain.js`.
4. The web page reads that file, and when you click a floor tile, the robot follows the learned policy to the drop zone.

### ⚙️ Q-Learning settings

| Parameter | Value | Meaning |
|-----------|-------|---------|
| `EPISODES` | 2000 | Number of training runs |
| `ALPHA` | 0.1 | Learning rate |
| `GAMMA` | 0.9 | Discount factor (value of future rewards) |
| `EPSILON` | 0.2 | Exploration rate (20% random moves) |

### 🏆 Rewards

| Event | Reward |
|-------|--------|
| Each step | -1 |
| Hitting a shelf or wall | -100 |
| Reaching the package | +100 |

## ✨ Features

- Q-Learning engine written from scratch in C
- Auto-generated `brain.js` that connects the C trainer to the web UI
- Click any open tile to deploy the robot
- Arrows on each tile show the best learned move
- Animated step-by-step path

## 📁 Project structure

```
Warehouse AI/
├── .dist/                   # Distribution folder (not tracked by Git)
├── .vscode/
│   └── c_cpp_properties.json  # Editor settings (not tracked by Git)
├── build/
│   └── train_robot.exe      # Compiled output (not tracked by Git)
├── src/
│   └── c/
│       └── train_robot.c    # Q-Learning trainer
├── web/
│   ├── brain.js             # Auto-generated Q-table
│   ├── index.html           # Simulation page
│   └── style.css
├── .gitignore
├── brain.js                 # Generated when the trainer runs from the root folder
└── LICENSE
```

## 🚀 Getting started

### 📋 Requirements

- A C compiler such as [GCC](https://gcc.gnu.org/) (on Windows, install it with [MSYS2](https://www.msys2.org/))
- Any modern web browser

### 1️⃣ Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/warehouse-ai.git
cd warehouse-ai
```

### 2️⃣ Build the trainer

```bash
mkdir build
gcc src/c/train_robot.c -o build/train_robot.exe
```

### 3️⃣ Train the robot

Run it from the project root so `brain.js` is written to the right folder:

```bash
build/train_robot.exe
```

This regenerates `web/js/brain.js`.

### 4️⃣ Open the simulation

Open `web/index.html` in your browser and click any open floor tile.

## 🗺️ Legend

| Tile | Meaning |
|------|---------|
| Open floor (arrow) | Robot can move here; the arrow is the best learned move |
| 📦 | Storage shelf (obstacle) |
| 🎯 | Drop zone (target) |
| Highlighted tile | Path the robot took |

## 🛠️ Customize

- **Change the map:** edit the `grid` array in `src/c/train_robot.c` (`0` = floor, `1` = shelf, `2` = target), then rebuild and retrain.
- **Train longer or differently:** change `EPISODES`, `ALPHA`, `GAMMA`, or `EPSILON` at the top of `train_robot.c`.

## 💻 Tech used

- C (Q-Learning engine)
- JavaScript, HTML, CSS (visualization)

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
