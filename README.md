# Math Coded: Interactive Educational Math Demos

[![Python Version](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org)

---

## Overview

*Interactive and animated math demonstrations in Python, made to help demystify abstract mathematical concepts.*

This repository has three Python demos:
- **Calc Demo** (`calc_demo.py`): Animated calculus techniques such as completing the square and integration by substitution.
- **Completing the Square Animation** (`completing_square_animation.py`): A symbolic demonstration showing the transformation of a quadratic expression into a perfect square.
- **Interactive Unit Circle** (`unit_circle.py`): A slider sets the angle θ and the plot updates.

Planned: demos for vector operations and other abstract math concepts.

---

## Features

- **Real-Time Equation Rendering:**  
  Dynamically animated, LaTeX-formatted equations that update in real time, guiding you step-by-step through each process.
  
- **Abstract Symbolism:**  
  Focused on conceptual understanding by using symbolic representations with minimal numerical distractions.
  
- **Visual and Intuitive Experience:**  
  For students and educators, allowing you to learn by visually exploring how equations transform and evolve.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)

---

## Requirements

- **Python 3.x**
- **Matplotlib** – for interactive animations  
  [Matplotlib Documentation](https://matplotlib.org)
- **NumPy** (used by the unit circle demo)

---

## Installation

To get started with **Math Coded**:

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/kevinmastascusa/MathCoded.git
   cd MathCoded
   ```

2. **Install the dependencies:**
   ```bash
   pip install matplotlib numpy
   ```

---

## Usage

Run any demo with Python. Each one opens a Matplotlib window:

```bash
python calc_demo.py
python completing_square_animation.py
python unit_circle.py
```
