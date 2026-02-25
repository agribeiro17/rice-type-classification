# Rice Type Classification Project

This project implements a machine learning model to classify different types of rice using a PyTorch-based neural network. The process involves data preprocessing, model building, training, and evaluation.

## Dataset

The project utilizes the "rice-type-classification" dataset, which can be downloaded from Kaggle. The dataset is expected to be in `data/riceClassification.csv` and contains various features of rice grains, with a 'Class' column indicating the rice type.

## Project Structure

```
.
├── main.ipynb              # Jupyter Notebook containing the project code
├── README.md               # Project README file
└── data/
    └── riceClassification.csv # The dataset used for classification
```

## Getting Started

### Prerequisites

To run this project, you need to have Python installed along with the following libraries:

*   `torch`
*   `torch.nn`
*   `torch.optim`
*   `torch.utils.data`
*   `torchinfo`
*   `sklearn`
*   `matplotlib`
*   `pandas`
*   `numpy`

You can install these using pip:

```bash
pip install torch scikit-learn matplotlib pandas numpy torchinfo
```

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/your-username/rice-type-classification.git
    cd rice-type-classification
    ```
2.  Ensure the dataset `riceClassification.csv` is placed in the `data/` directory. If you don't have it, you might need to download it from Kaggle (as indicated in the notebook).

## Usage

The entire project workflow is encapsulated within the `main.ipynb` Jupyter Notebook.

1.  **Open the notebook:**
    ```bash
    jupyter notebook main.ipynb
    ```
2.  **Run all cells:** Execute all cells in the notebook sequentially. The notebook will guide you through:
    *   Importing necessary libraries.
    *   Loading and preprocessing the dataset (dropping irrelevant columns, handling missing values, and normalization).
    *   Splitting the data into training, validation, and testing sets.
    *   Defining and building the PyTorch neural network model.
    *   Training the model.
    *   Evaluating the model's performance on the test set.
    *   Plotting training and validation loss/accuracy curves.

## Model Details

The model is a simple feed-forward neural network implemented using PyTorch's `nn.Module`. It consists of:

*   An input layer.
*   One hidden layer with 10 neurons.
*   An output layer with a Sigmoid activation function for binary classification.

The model is trained using `BCELoss` (Binary Cross-Entropy Loss) and the `Adam` optimizer.

## Results

The model achieves a high accuracy (approximately 98.64%) on the test set, demonstrating its effectiveness in classifying rice types based on the provided features. The training and validation loss/accuracy plots are generated within the notebook to visualize the model's learning progress.

