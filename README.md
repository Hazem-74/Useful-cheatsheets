# Useful Cheatsheets

This repository, maintained by Hazem-74, is a valuable collection of "Useful Cheatsheets" designed to be a quick reference guide for various technical and data science topics. It consolidates essential information into easily digestible formats, primarily through curated links to PDF cheatsheets and visual summaries.

## Table of Contents

-   [Project Purpose](#project-purpose)
-   [Project Structure](#project-structure)
-   [Getting Started](#getting-started)
    -   [Prerequisites](#prerequisites)
    -   [Installation](#installation)
    -   [How to Run](#how-to-run)
-   [Notebook Summaries](#notebook-summaries)
    -   [awesome-data-science-cheatsheet.ipynb](#awesome-data-science-cheatsheetipynb)
-   [Contributing](#contributing)
-   [Credits](#credits)
-   [License](#license)

---

## Project Purpose

The primary goal of this repository is to centralize and organize a comprehensive set of cheatsheets for data science practitioners, students, and enthusiasts. It aims to provide quick access to key concepts, syntax, and workflows across multiple programming languages, libraries, and theoretical domains, serving as an on-the-go reference tool for daily tasks and learning.

## Project Structure

The repository contains Jupyter notebooks that act as an index and display for various cheatsheets. These notebooks primarily leverage Markdown cells to link to external PDF cheatsheet documents and embed their visual previews.

## Getting Started

To explore the cheatsheets in this repository, follow the instructions below.

### Prerequisites

You will need the following software installed on your machine:

*   **Git**: For cloning the repository.
*   **Python 3.6+**: The notebooks are written for Python environments, though they mostly contain Markdown.
*   **Jupyter Notebook** or **JupyterLab**: To open and view the `.ipynb` files.

### Installation

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/Hazem-74/Useful-cheatsheets.git
    cd Useful-cheatsheets
    ```

2.  **Install Jupyter**: If you don't have Jupyter installed, you can do so via pip:
    ```bash
    pip install jupyter
    # Or for JupyterLab:
    # pip install jupyterlab
    ```
    Alternatively, consider installing Anaconda, which includes Jupyter and many common data science libraries.

### How to Run

1.  **Navigate to the cloned directory**:
    ```bash
    cd Useful-cheatsheets
    ```

2.  **Launch Jupyter Notebook or JupyterLab**:
    ```bash
    jupyter notebook
    # Or:
    # jupyter lab
    ```

3.  Your web browser will open, displaying the Jupyter interface. Navigate to the `awesome-data-science-cheatsheet.ipynb` file and click on it to open.

## Notebook Summaries

### `awesome-data-science-cheatsheet.ipynb`

*   **Purpose**: This Jupyter notebook serves as a comprehensive, curated index of essential cheatsheets for various domains within Data Science. It aims to provide quick reference guides for common tasks, concepts, and tools in a structured, accessible manner.
*   **Main Logic/Structure**: The notebook is predominantly composed of Markdown cells. It organizes a vast collection of cheatsheets into major categories: Business Science, Python, R, Math and Calculus, Big Data, Machine Learning, Deep Learning, SQL, Data Visualization, and General Data Science. For each cheatsheet listed, it provides direct hyperlinks to external PDF documents (often hosted in the `ArunkumarRamanan/ds-cheatsheets` repository) and embeds image previews of these PDFs for convenience. The notebook's function is primarily as a directory and visual display of external resources rather than executing code for data analysis.
*   **Key Topics Covered**:
    *   **Business Science**: Business Science Problem Framework, Data Science Workflow (Python & R).
    *   **Python**: Basics, Pandas, NumPy, Data Importing, Jupyter, Scikit-learn, Keras, Matplotlib, Seaborn, Bokeh, Dask, PySpark (RDD & DataFrame).
    *   **R**: Tidyverse, data.table, xts, RStudio IDE, Base R, Data Import (readr), Data Transformation (dplyr, data.table), Apply Functions (purrr), Dates & Times (lubridate), Randomizr, Regular Expressions, Strings (stringr), Tidy Evaluation (rlang), Xplain, Syntax Comparison, Data/Variable Transformation (sjmisc), R Markdown, Package Development (devtools), sparklyr, Machine Learning (caret, estimatr, H2O, mlr), Keras, ggplot2, Leaflet, Cartography, Simple Features (sf), survminer, Shiny.
    *   **Math and Calculus**: Refreshers on Algebra, Calculus, Probabilities, and Statistics.
    *   **Machine Learning (General)**: Supervised Learning, Unsupervised Learning, Tips & Tricks, and guides for choosing the right model (e.g., Microsoft ML Algorithm Cheat Sheet, scikit-learn ML map).
    *   **Deep Learning**: Neural Network Cells/Graphs, Deep Learning Basics, Convolutional Neural Networks (CNNs), Recurrent Neural Networks (RNNs), and Deep Learning Tips & Tricks.
    *   **SQL**: Comprehensive SQL syntax and commands.
    *   **Data Visualization**: Guides for Python (Matplotlib, Seaborn, Bokeh) and R (ggplot2, Leaflet, Cartography, sf, survminer).
    *   **General Data Science**: Overall data science workflow and essential concepts.

## Contributing

While this repository primarily curates existing cheatsheets, suggestions for additional valuable resources or improvements to the notebook's organization are welcome. If you have a suggestion, please open an issue or submit a pull request with your proposed changes.

## Credits

This project largely curates and organizes excellent resources created by others. Many of the linked PDF cheatsheets and embedded images are sourced from the following repositories and authors:

*   The majority of PDF cheatsheets and their image previews are from [ArunkumarRamanan/ds-cheatsheets](https://github.com/ArunkumarRamanan/ds-cheatsheets).
*   Specific cheatsheets are credited within the notebook to sources like DataCamp, RStudio, @afshinea, @ehmatthes (Python Crash Course), Dataquest, @ml874, sqltutorial, Rebel Labs, and various infograph creators.

## License

This project's content (the Jupyter notebook itself) is released under the [Creative Commons Zero v1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) (CC0) license. This means you are free to copy, modify, distribute and perform the work, even for commercial purposes, all without asking permission. Note that the licenses of the linked external resources may vary.