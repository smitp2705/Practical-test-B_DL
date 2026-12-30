# Deep Learning Practical Exam – Set B
## Video - 'https://drive.google.com/file/d/1ftTO3M7LDHV_GPct1pBGIJ1XFkZl3JvJ/view?usp=drive_link'
Five basic Deep Learning mini-projects in a single notebook.

## Steps covered
1. **ANN** – breast cancer classification
2. **OpenCV** – image preprocessing, contours, histogram, flip and rotate
3. **CNN** – Fashion-MNIST clothing classification
4. **RNN (LSTM)** – IMDB review sentiment, with a SimpleRNN comparison
5. **Transformers** – sentiment analysis and Named Entity Recognition
6. **Comparison and reflection**

## Datasets and models
- [Breast Cancer Wisconsin](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data) (loaded from scikit-learn)
- Images: your own files in `images/`, or scikit-image samples if fewer than 5 are present
- [Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist) (loaded from Keras)
- [IMDB reviews](https://ai.stanford.edu/~amaas/data/sentiment/) (loaded from Keras)
- [twitter-roberta-base-sentiment-latest](https://huggingface.co/cardiffnlp/twitter-roberta-base-sentiment-latest), [distilbert-base-uncased](https://huggingface.co/distilbert-base-uncased), [bert-base-NER](https://huggingface.co/dslim/bert-base-NER)

## How to run
Use Python 3.10–3.12. Internet is needed on the first run.

```bash
pip install -r requirements.txt
jupyter notebook DeepLearning_Practical_Exam_SetB.ipynb
```
Then choose **Run All**. The notebook creates `outputs/` and the three `.h5` model files.

## Results
Fill in from the summary table in Step 6.

| Step | Metric | Result |
|---|---|---|
| ANN | Test accuracy | _to fill_ |
| OpenCV | N/A | _to fill_ |
| CNN | Test accuracy | _to fill_ |
| RNN (LSTM) | Test accuracy | _to fill_ |
| Transformer | Accuracy on 16 clear reviews | _to fill_ |

