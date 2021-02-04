# Explainers

⌨️ = implemented | 💪‍‍ = trained from scratch

## Integrated Gradients

Model | SNLI | IMDb | TREC
--- | --- | --- | ---
`bert-base-cased` | ⌨️ | ⌨️
`xlnet-base-cased` | ⌨️ | ⌨️
`textattack/roberta-base-imdb` | ⌨️ | ⌨️



# Datasets

Name | Task/Domain | #Cls | Download | For Subm. | Impl.d
--- | --- | --- | --- | --- | ---
SNLI | Textual Entailment | 3 | [`snli`](https://huggingface.co/datasets/viewer/?dataset=snli) | ✅ | ❌
IMDb | Sentiment Analysis | 2 | [`imdb`](https://huggingface.co/datasets/viewer/?dataset=imdb) | ✅ | ✅
TREC | Question Classification | 6 | [`trec`](https://huggingface.co/datasets/viewer/?dataset=trec) | ✅ | ❌
X-Stance | Stance Classification | 2 | [`x_stance`](https://huggingface.co/datasets/viewer/?dataset=x_stance)
HANS | Textual Entailment | 2 | [`hans`](https://huggingface.co/datasets/viewer/?dataset=hans)
PAWS | Paraphrase Identification | 2 | [`paws`](https://huggingface.co/datasets/viewer/?dataset=paws&config=labeled_final)

---

# Heatmap Visualisation Tools

Ecco: https://github.com/jalammar/ecco  
displacy: https://nbviewer.jupyter.org/github/galtay/displacy_token_heat/blob/master/token_heat.ipynb