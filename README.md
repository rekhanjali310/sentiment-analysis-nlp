# Sentiment Analysis NLP - DistilBERT

A Natural Language Processing model for sentiment classification of movie reviews using DistilBERT transformer fine-tuned on the IMDB dataset.

## Results
- **Test Accuracy: 90%**
- **Negative F1 Score: 0.90**
- **Positive F1 Score: 0.90**
- **Macro Average F1: 0.90**

## Dataset
- IMDB Movie Reviews (Stanford NLP)
- Training samples: 5,000 (balanced)
- Test samples: 1,000 (balanced)
- Classes: Negative, Positive

## Model
- DistilBERT (distilbert-base-uncased)
- Fine-tuned for sequence classification
- 66.9M parameters
- 3 epochs, AdamW optimizer, lr=2e-5
- PyTorch + HuggingFace Transformers

## Technologies
- Python, PyTorch, HuggingFace Transformers
- Scikit-learn, Matplotlib, Seaborn
- Google Colab (T4 GPU)

## Visualizations
![Training History](sentiment_training_history.png)
![Confusion Matrix](sentiment_confusion_matrix.png)
