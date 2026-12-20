# Extractive AI question answering with Transformers

A question and a short passage go into a pipeline that selects an answer span from the supplied text.

[Read the notebook](main.ipynb)

## Try it

Check that the returned offsets slice out the answer. Remove the supporting sentence and examine the score.

## Setup

Open [main.ipynb](https://colab.research.google.com/github/stevevendaga/ai-extractive-qa-transformers/blob/main/main.ipynb) in Colab with a GPU. Add `HF_TOKEN` to Colab Secrets and grant this notebook access. Install the packages below in a new first cell, then run the notebook in order.

```python
%pip install -q "python-dotenv" "torch" "transformers>=4.53,<5" "huggingface-hub" "sentencepiece" "sacremoses" "protobuf"
```
