# 📊 Matplotlib Data Visualization Practice

Welcome to my Matplotlib practice repository! This project tracks my progress in turning raw data into clean, readable, and beautiful visual charts and graphs using Python.

## 📈 Core Visualizations Covered
* **Line Plots**: Tracking trends over time.
* **Bar Charts**: Comparing categorical values.
* **Histograms**: Visualizing data distributions.
* **Scatter Plots**: Identifying correlations between variables.

## 🛠️ Code Snippets & Basic Examples

### 1. Simple Line Graph
```python
import matplotlib.pyplot.pyplot as plt

# Sample data
x = [1, 2, 3, 4, 5]
y = [10, 24, 36, 40, 52]

# Create plot
plt.plot(x, y, marker='o', color='g', linestyle='--')
plt.title("Daily Progress Trend")
plt.xlabel("Days")
plt.ylabel("Score")
plt.grid(True)
plt.show()
```

### 2. Custom Bar Chart
```python
import matplotlib.pyplot.pyplot as plt

categories = ['Python', 'ML', 'Matplotlib']
values = [85, 60, 40]

plt.bar(categories, values, color=['skyblue', 'salmon', 'lightgreen'])
plt.title("My Skill Mastery %")
plt.ylabel("Percentage")
plt.show()
```

## 🎨 Visualization Goals
* [ ] Master custom styling (colors, gridlines, fonts, and dark modes).
* [ ] Learn how to create multiple charts side-by-side using `plt.subplots()`.
* [ ] Practice plotting real-world CSV data using Pandas and Matplotlib together.

---
*Mapping out my data journey, updated straight from my mobile phone!* 📱
