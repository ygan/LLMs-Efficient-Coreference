# Low-Hallucination and Efficient Coreference Resolution with LLMs

Official code release for the EMNLP Findings 2025 paper.

The core method in this work was implemented by directly modifying Hugging Face `transformers`. To keep the release simple and faithful to the original experiments, this repository releases a reference copy of the modified `transformers/generation/utils.py`, instead of trying to reconstruct the full server environment.

## Expected Version

The released implementation is intended for:

```bash
transformers==4.45.0
```

## What Is Released

- `utils.py`: reference copy of the modified `transformers/generation/utils.py`
- `README.md`: integration notes and pointers to the modified code

## Recommended Use

The recommended way to reproduce the decoding behavior is to manually edit `transformers/generation/utils.py` in a clean `transformers==4.45.0` environment.

1. Install `transformers==4.45.0`.
2. Open `.../site-packages/transformers/generation/utils.py`.
3. Copy `template_generate(...)` and `_template_sample(...)` from `utils.py` into `GenerationMixin`.
4. Use `model.template_generate(...)` as the decoding entry point.
5. Restart Python and call `model.template_generate(...)`.

The full modified file in `utils.py` is the reference for manual replacement.

## Why `template_generate(...)` Is Included

`template_generate(...)` is not part of upstream Hugging Face `transformers`. In this release it is a copied version of `generate(...)` with the following changes:

- it adds the extra arguments `template`, `special_token_dict`, and `tokenizer`
- it keeps `tokenizer` as an explicit argument instead of reading it from `kwargs`
- in the sampling/greedy branch, it calls `self._template_sample(...)` instead of `self._sample(...)`

So if you keep the current release style and want users to call `model.template_generate(...)`, then `template_generate(...)` should be included.

If you want a smaller patch, you could skip adding `template_generate(...)` and patch `generate(...)` directly with the same changes. That is possible, but it is more invasive because it changes the standard Hugging Face entry point. For a public research release, keeping `generate(...)` untouched and adding `template_generate(...)` is the cleaner option.

## Key Modifications

In the released [utils.py](utils.py):

- `template_generate(...)` is added at [utils.py](utils.py#L2220)
- compared with `generate(...)`, the changes are mainly the extra arguments, the explicit `tokenizer` handling, and the redirect from `_sample(...)` to `_template_sample(...)`
- the sampling/greedy path is redirected to `self._template_sample(...)` at [utils.py](utils.py#L2557)
- `_template_sample(...)` is defined at [utils.py](utils.py#L3628)
- the core constrained decoding logic corresponding to Algorithm 1 is mainly in [utils.py](utils.py#L3705)
- `special_token_dict` is kept in the function signatures for compatibility with the original code path, but it is not used inside the current `utils.py`

## Special Tokens Used In The Paper

These names are part of the original implementation and should be kept unchanged:

```python
import os

os.environ["GRAMMAR_START"] = "(#"
os.environ["GRAMMAR_START-1"] = "]"
os.environ["GRAMMAR_START+0"] = "("
os.environ["GRAMMAR_START_END"] = "#"

# Set this to the closing marker used in your template notation.
# In the bracketed span notation used in the paper implementation, this is "]".
os.environ["GRAMMAR_END"] = ")"
```

Because the names contain `+` and `-`, set them in Python with `os.environ[...]` rather than shell `export`.

Replace the values above with the exact symbols used in your prompt template if your local notation differs.

## Notes

- This repository is meant to support understanding and reproduction of the paper method.
- The original experiments were developed in a server environment that is not fully reconstructed here.
- The released file is a modified derivative of Hugging Face `transformers/generation/utils.py` for `transformers==4.45.0`.

## Citation

If you use this code or build on this work, please cite:

```bibtex
@inproceedings{gan-etal-2025-low,
    title = "Low-Hallucination and Efficient Coreference Resolution with {LLM}s",
    author = "Gan, Yujian  and
      Liang, Yuan  and
      Xie, Jinxia  and
      Lin, Yanni  and
      Yu, Juntao  and
      Poesio, Massimo",
    editor = "Christodoulopoulos, Christos  and
      Chakraborty, Tanmoy  and
      Rose, Carolyn  and
      Peng, Violet",
    booktitle = "Findings of the Association for Computational Linguistics: EMNLP 2025",
    month = nov,
    year = "2025",
    address = "Suzhou, China",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.findings-emnlp.934/",
    doi = "10.18653/v1/2025.findings-emnlp.934",
    pages = "17243--17256",
    ISBN = "979-8-89176-335-7",
}
```
