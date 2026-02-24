# Simple Decision Tree with Gradio & FastAPI

This repository demonstrates a simple machine learning project that predicts fruit sweetness based on weight using a Decision Tree Classifier. The project includes a web interface built with Gradio and an API endpoint built with FastAPI.

## Features

- **Synthetic Data Generation**: Creates a dataset of fruits with `weight` and `sweetness` attributes.
- **Model Training**: Trains a Decision Tree Classifier to categorize fruit sweetness into 'low', 'medium', or 'high' based on weight.
- **Interactive Interface**: A Gradio web app allows users to input a weight and get a prediction.
- **API Endpoint**: A FastAPI application provides a `/predict` endpoint for programmatic access.
- **Public Access**: Uses Ngrok to expose the local server to the internet.

## Prerequisites

To run this project, you need Python installed along with the following libraries:

- pandas
- numpy
- scikit-learn
- gradio
- fastapi
- pydantic
- pyngrok

You can install them using pip:

```bash
pip install pandas numpy scikit-learn gradio fastapi pydantic pyngrok
```

## Usage

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/ManoharKonala/SimpleDecisionTreeGradio.git
    cd SimpleDecisionTreeGradio
    ```

2.  **Run the Notebook**:
    Open `PEP.ipynb` in Jupyter Notebook or Google Colab.

3.  **Execute Cells**:
    Run the cells in order to:
    - Generate data and train the model.
    - Define the prediction function.
    - Launch the Gradio interface.
    - Start the FastAPI server and expose it via Ngrok.

## Project Structure

- `PEP.ipynb`: The main Jupyter Notebook containing all the code for data generation, model training, and deployment.
- `README.md`: This file.

## Notes

- The project uses `pyngrok` to tunnel the local server, which requires an authtoken. You may need to sign up for Ngrok and provide your own authtoken in the code.
- The Gradio interface is launched with `share=True` (implied by Ngrok usage in Colab context) or via Ngrok directly.

## License

This project is open-source and available under the MIT License.

