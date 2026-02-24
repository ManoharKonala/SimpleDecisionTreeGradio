# 🍎 Simple Decision Tree with Gradio & FastAPI

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.8%2B-blue.svg)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ManoharKonala/SimpleDecisionTreeGradio/blob/main/PEP.ipynb)

Predict fruit sweetness based on weight using a simple Decision Tree Classifier. Deploy instantly with Gradio and FastAPI.

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Project Workflow](#-project-workflow)
- [Tech Stack](#-tech-stack)
- [Installation](#-installation)
- [Usage](#-usage)
- [API Reference](#-api-reference)
- [Project Structure](#-project-structure)
- [License](#-license)

---

## 🌟 Overview

This project demonstrates a streamlined machine learning pipeline:
1.  **Generate** synthetic fruit data (weight vs. sweetness).
2.  **Train** a Decision Tree Classifier to categorize sweetness into 'low', 'medium', or 'high'.
3.  **Deploy** an interactive web interface using **Gradio**.
4.  **Serve** predictions via a RESTful API using **FastAPI**.
5.  **Expose** the local server securely to the internet using **Ngrok**.

Perfect for learning the basics of ML deployment!

---

## ✨ Features

- 🎲 **Synthetic Data Generation**: Automatically creates a dataset of fruits with `weight` and `sweetness` attributes.
- 🌳 **Model Training**: Uses `scikit-learn` to train a Decision Tree Classifier.
- 🖥️ **Interactive Interface**: A user-friendly Gradio web app for real-time predictions.
- 🚀 **API Endpoint**: A robust FastAPI application for programmatic access.
- 🌐 **Public Access**: Seamlessly tunnels your local server to the web with Ngrok.

---

## 🏗️ Project Workflow

```mermaid
graph TD
    A[Start] --> B[Generate Synthetic Data]
    B --> C[Train Decision Tree Model]
    C --> D{Deployment Mode}
    D -->|Web Interface| E[Gradio App]
    D -->|API Access| F[FastAPI Endpoint]
    E --> G[User Input: Weight]
    F --> H[POST Request: Weight]
    G --> I[Predict Sweetness]
    H --> I
    I --> J[Output: Low/Medium/High]
```

---

## 🛠️ Tech Stack

- **Language:** Python 🐍
- **Data Manipulation:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Web Interface:** Gradio
- **API Framework:** FastAPI
- **Tunneling:** PyNgrok

---

## ⚙️ Installation

### Prerequisites

Ensure you have Python installed along with the following libraries:

<details>
<summary>Click to view required packages</summary>

- `pandas`
- `numpy`
- `scikit-learn`
- `gradio`
- `fastapi`
- `pydantic`
- `pyngrok`

</details>

### Install via pip

```bash
pip install pandas numpy scikit-learn gradio fastapi pydantic pyngrok
```

---

## 🚀 Usage

### Option 1: Google Colab (Recommended)

The easiest way to run this project is directly in your browser using Google Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ManoharKonala/SimpleDecisionTreeGradio/blob/main/PEP.ipynb)

1.  Click the badge above.
2.  Run all cells in the notebook.
3.  Interact with the Gradio interface or use the API endpoint provided in the output.

### Option 2: Local Execution

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/ManoharKonala/SimpleDecisionTreeGradio.git
    cd SimpleDecisionTreeGradio
    ```

2.  **Run the Notebook**:
    Open `PEP.ipynb` in Jupyter Notebook or VS Code.

3.  **Execute Cells**:
    Run the cells in order to:
    - Generate data and train the model.
    - Launch the Gradio interface.
    - Start the FastAPI server (exposed via Ngrok).

---

## 🔌 API Reference

### POST `/predict`

Predict the sweetness category of a fruit based on its weight.

**Request Body:**

```json
{
  "weight": 150.5
}
```

**Response:**

```json
{
  "predicted_sweetness": "medium"
}
```

---

## 📂 Project Structure

```plaintext
SimpleDecisionTreeGradio/
├── PEP.ipynb          # Main Jupyter Notebook (Data, Model, Gradio, FastAPI)
└── README.md          # Project Documentation
```

---

## 📝 Notes

- **Ngrok AuthToken**: The project uses `pyngrok` to tunnel the local server. You may need to sign up for [Ngrok](https://ngrok.com/) and provide your own authtoken in the code if the default one is invalid or expired.
- **Gradio Share**: The interface is launched with `share=True` automatically in Colab environments.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
