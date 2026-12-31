# LSTM-Next-Word-Prediction
Next Word Prediction using LSTM, TensorFlow, Keras and Tiny Shakespeare Dataset.

# Next Word Prediction Using LSTM

## Project Overview

This project implements a deep learning-based Next Word
Prediction model using Long Short-Term Memory (LSTM).
The model learns sequential patterns from textual data
and predicts the next word based on the input sequence.

The project demonstrates the application of Recurrent
Neural Networks in Natural Language Processing (NLP)
and autoregressive text generation.

## Objectives

- Understand sequential data processing.
- Implement text preprocessing and tokenization.
- Learn word embeddings and LSTM architecture.
- Predict the next word based on previous words.
- Generate text using iterative predictions.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Natural Language Processing (NLP)
- Google Colab

## Dataset

The project uses the Tiny Shakespeare dataset,
which contains text from William Shakespeare's works.

The dataset is used to train the model to learn
linguistic patterns and relationships between words.

## Project Workflow

1. Data collection
2. Text preprocessing
3. Tokenization
4. Integer encoding
5. Input sequence generation
6. Sequence padding
7. Creating input features and target labels
8. Word embedding
9. LSTM model development
10. Model training
11. Next word prediction
12. Text generation

## Model Architecture

Input Sequence
    |
    v
Embedding Layer
    |
    v
LSTM Layer
    |
    v
Dense Layer (Softmax)
    |
    v
Next Word Prediction

## How It Works

The input text is tokenized and converted into numerical
sequences. These sequences are padded and passed through
an embedding layer and an LSTM network.

The output layer predicts a probability distribution
over the vocabulary. The word with the highest
probability is selected and appended to the input text.

This process is repeated to generate new text.

## Installation

Install the required libraries:

```bash
pip install tensorflow numpy requests
```

## How to Run

1. Clone or download this repository.
2. Open the Jupyter notebook in Google Colab.
3. Run all cells sequentially.
4. Train the LSTM model.
5. Enter a seed text to generate subsequent words.

## Repository Structure

```text
LSTM-Next-Word-Prediction/
|-- LSTM-Next-Word-Prediction.ipynb
|-- tiny-shakespeare.txt
|-- README.md
```

## Applications

- Predictive text generation
- Text autocomplete
- Smart keyboards
- Natural Language Processing
- Language modeling
- AI-based writing assistance

## Future Improvements

- Implement stacked LSTM and GRU architectures.
- Experiment with Transformer-based models.
- Train on larger text datasets.
- Implement temperature-based sampling.
- Deploy the model using Streamlit.
- Evaluate the model using perplexity.


