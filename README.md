# Matplotlib Learning Project 📊

## Overview
This project serves as a practical exploration of **Matplotlib**, Python's foundational data visualization library. The goal of this repository is to document my learning process, moving from basic line charts to more complex, customized visualizations using real-world (or generated) data.

## 🧠 What I Learned

Through building this project, I gained a deeper understanding of the following Matplotlib concepts:

### 1. The Anatomy of a Plot
*   **Figure vs. Axes:** Learned the distinction between the `Figure` (the canvas) and the `Axes` (the specific plot area).
*   **Object-Oriented Interface:** Moved beyond simple `plt.plot()` calls to using the object-oriented approach (`fig, ax = plt.subplots()`) for finer control over elements.

### 2. Data Visualization Techniques
*   **Basic Plotting:** Created Line plots, Scatter plots, and Bar charts to represent different data types.
*   **Histograms:** Visualized data distributions and frequency.
*   **Subplots:** Learned how to display multiple plots in a single grid layout using `plt.subplots(nrows, ncols)`.

### 3. Customization & Styling
*   **Labels & Titles:** Adding informative titles, x-labels, and y-labels with custom font sizes.
*   **Legends:** Positioning and styling legends to identify data series.
*   **Colors & Markers:** Utilizing hex codes, colormaps (`cmap`), and custom markers to improve visual appeal.
*   **Grid & Ticks:** Adjusting axis ticks and enabling gridlines for better readability.

### 4. Output Management
*   **Saving Figures:** Exporting plots programmatically using `plt.savefig()` in various formats (PNG, SVG) and controlling DPI (dots per inch) for high-resolution output.

## 🛠️ Technologies Used
*   **Python 3.x**
*   **Matplotlib** (Visualization)
*   **NumPy** (Data generation/math)
*   **Pandas** (Data manipulation - *if applicable*)

## 💻 Code Example

Here is a snippet demonstrating the Object-Oriented approach I implemented:

```python
import matplotlib.pyplot as plt
import numpy as np

# Data generation
x = np.linspace(0, 10, 100)
y = np.sin(x)

# Creating the plot using the OO interface
fig, ax = plt.subplots(figsize=(10, 6))

# Plotting data
ax.plot(x, y, label='Sine Wave', color='teal', linestyle='--')

# Customization
ax.set_title('Sine Wave Visualization', fontsize=16)
ax.set_xlabel('Time (s)')
ax.set_ylabel('Amplitude')
ax.legend()
ax.grid(True, alpha=0.3)

# Save the result
plt.savefig('output/sine_wave.png', dpi=300)
plt.show()

<img width="900" height="532" alt="image" src="https://github.com/user-attachments/assets/331c8237-e13d-42bb-aa97-cc05fb49d849" />

