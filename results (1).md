
# Sentiment Analysis NLP - Results

## Model Performance
- Test Accuracy: 90%
- Negative F1: 0.90
- Positive F1: 0.90
- Macro Average F1: 0.90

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
