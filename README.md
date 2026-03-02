# DAPT for Finance

Reproduction and evaluation of the DAPT/TAPT framework from\
[Gururangan et al. (2020)](https://aclanthology.org/2020.acl-main.740)\
applied to two financial classification tasks: **NIFTY** (headline
categorisation) and **Financial Tweets** (sentiment analysis).

Three RoBERTa variants are evaluated under a frozen-encoder protocol,\
where only a linear classification head is trained on top of each
backbone to measure representation quality directly.

------------------------------------------------------------------------

## Environment

To push models to the Hugging Face Hub, set your access token:

``` bash
export HF_TOKEN="hf_..."
```

The notebook reads it via:

``` python
os.environ.get("HF_TOKEN")
```

Generate a token with write permissions at:\
https://huggingface.co/settings/tokens

------------------------------------------------------------------------

## Hugging Face Hub

Models and artifacts are published at:\
https://huggingface.co/omar-arif

------------------------------------------------------------------------

## References

-   Gururangan et al. (2020). *Don't Stop Pretraining: Adapt Language
    Models to Domains and Tasks*. ACL 2020.\
-   Liu et al. (2019). *RoBERTa: A Robustly Optimized BERT Pretraining
    Approach*.
