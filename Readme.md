# Seaborn Data Visualization Guide

Seaborn is a Python data visualization library built on top of Matplotlib. It provides a high-level interface for drawing attractive and informative statistical graphics.

## Overview

This folder contains comprehensive tutorials and examples covering various Seaborn visualization techniques using the built-in 'tips' and 'flights' datasets.

---

## 📚 Contents

### 1. **intro.ipynb**
Introduction to Seaborn with basic setup and data loading.
- Loading datasets from Seaborn
- Dataset information and exploration
- Basic histogram plots with KDE (Kernel Density Estimation)
- Dataset description and statistics

### 2. **boxPlot.ipynb**
Box plots for comparing distributions across categories.
- Relationship between categorical and continuous variables
- Using box plots with color palettes (e.g., 'plasma')
- Visualizing data spread and outliers by category

### 3. **boxPlotRelativePlot.ipynb**
Advanced box plot visualizations and relative comparisons.
- Multiple categorical comparisons
- Custom styling and color palettes
- Relationship visualization techniques

### 4. **categoricalPlot.ipynb**
Categorical data visualizations.
- **Count plots**: Distribution of categorical variables (countplot)
- **Bar plots**: Average values across categories (barplot)
- **Hue parameter**: Adding multiple dimensions with colors
- **Estimators**: Aggregating data (count, sum, mean, etc.)
- Customizing labels and titles

### 5. **kde.ipynb**
Kernel Density Estimation plots.
- **KDE in histplots**: Smooth density curves over histograms
- **kdeplot()**: Standalone KDE visualization
- Distribution analysis
- Smoothing continuous data

### 6. **relation2Columns.ipynb**
Visualizing relationships between two columns.
- **Pairplot**: Matrix of scatter plots showing relationships
- Multiple variable comparisons
- Using 'kind' parameter for different plot types (scatter, reg)
- Color coding with 'hue' parameter
- Custom color palettes ('plasma', etc.)

### 7. **heatMap.ipynb**
Heatmaps for correlation and matrix data visualization.
- **Correlation matrices**: Displaying numerical correlations
- **Heatmap annotations**: Adding values to heatmap cells
- **Pivot tables**: Reshaping data for heatmap visualization
- **Custom colormaps**: Using different color schemes ('coolwarm', etc.)
- **Styling**: Line colors, line widths, and customization

### 8. **gribPlot.ipynb**
Grid-based multi-subplot visualizations.
- **PairGrid**: Creating scatter plots with multiple plot types
  - `grid.map()`: Apply plot to all subplots
  - `grid.map_diag()`: Diagonal plots (histograms)
  - `grid.map_lower()`: Lower triangle plots (KDE)
  - `grid.map_upper()`: Upper triangle plots (KDE)
  - `hue` parameter: Grouping by categorical variable
  
- **FacetGrid**: Subplots based on categorical variables
  - `row` parameter: Creating subplot rows
  - `col` parameter: Creating subplot columns
  - `grid.map()`: Apply plots to each facet

---

## 🎨 Key Concepts

### Color Palettes
Seaborn offers various color palettes:
- `'plasma'` - Vibrant, perceptually uniform colors
- `'coolwarm'` - Temperature-based color scheme
- `'rocket'` - Diverging colors
- Use `sns.set_palette()` to set default palette

### Plot Types

| Plot Type | Use Case |
|-----------|----------|
| **histplot** | Distribution of single variable |
| **kdeplot** | Smooth density estimation |
| **boxplot** | Compare distributions across categories |
| **countplot** | Count occurrences of categories |
| **barplot** | Average values across categories |
| **scatterplot** | Relationship between two continuous variables |
| **heatmap** | Correlation matrices and 2D data |
| **pairplot** | Relationships between all pairs of variables |

### Important Parameters
- `data`: DataFrame to plot
- `x`, `y`: Column names for axes
- `hue`: Categorical variable for color coding
- `palette`: Color palette to use
- `annot`: Add annotations to heatmaps
- `kind`: Type of plot ('scatter', 'reg', 'kde', etc.)
- `fill`: Fill area under KDE curve
- `estimator`: Aggregation function for bar plots (np.sum, np.mean)

---

## 📊 Datasets Used

### Tips Dataset
- Real restaurant tipping data
- Columns: total_bill, tip, sex, smoker, day, time, size
- Ideal for categorical and continuous variable relationships

### Flights Dataset
- Airline passenger data over time
- Useful for time-series heatmaps and pivot table visualizations

---

## 🚀 Quick Start

```python
import seaborn as sns
from matplotlib import pyplot as plt

# Load dataset
data = sns.load_dataset('tips')

# Set color palette
sns.set_palette('plasma')

# Create visualization
sns.boxplot(data=data, x='day', y='total_bill')
plt.show()
```

---

## 📖 Learning Path

1. Start with **intro.ipynb** - Basic setup and data exploration
2. Move to **kde.ipynb** - Understanding distributions
3. Learn categorical plots: **categoricalPlot.ipynb**
4. Explore relationships: **relation2Columns.ipynb**
5. Master grid-based plots: **gribPlot.ipynb**
6. Advanced visualizations: **heatMap.ipynb**, **boxPlot.ipynb**

---

## 🔗 Resources

- [Seaborn Official Documentation](https://seaborn.pydata.org/)
- [Matplotlib Documentation](https://matplotlib.org/)
- [Pandas Documentation](https://pandas.pydata.org/)

---

## ✅ Summary

This comprehensive collection covers:
- ✓ Data exploration and visualization
- ✓ Single variable distributions (histograms, KDE)
- ✓ Categorical comparisons (box plots, bar plots, count plots)
- ✓ Relationship analysis (scatter plots, pair plots)
- ✓ Correlation analysis (heatmaps)
- ✓ Multi-dimensional visualizations (FacetGrid, PairGrid)
- ✓ Styling and customization (palettes, colors, annotations)

By working through these notebooks, you'll master Seaborn's most powerful visualization techniques for exploratory data analysis and presentation!
