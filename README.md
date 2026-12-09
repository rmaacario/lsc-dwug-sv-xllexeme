# Semantic change in Swedish newspapers with XL-Lexeme

I ran this as a first step before testing how spelling variation affects semantic change scores. It reproduces a standard baseline on the Swedish DWUG data.

## What I did

DWUG SV (version 3.0.0, Zenodo record 14028906) has 44 target words. Each word has about 200 usages from Swedish newspapers in the Kubhist archive, half from 1790–1830 and half from 1895–1903, and a human score for how much its meaning changed between the two periods.

I embedded every usage with XL-Lexeme (Cassotti et al., 2023), which marks the target word in its sentence. Then I measured the change for each word in two ways:

- APD: the average cosine distance between the usages of the two periods
- COS: the cosine distance between the average usage of each period

and compared both with the human scores.

## Results

|     | Spearman | Pearson |
|-----|----------|---------|
| APD | 0.867    | 0.846   |
| COS | 0.742    | 0.665   |

These are over all 44 words. APD follows the human ranking closely. *Uppslag* and *sittning*, which the annotators judged to have changed the most, are among the highest APD scores, and words they judged unchanged, like *bolagsstämma* and *kokärt*, are among the lowest. The full table is in the notebook.

The notebook shows a warning that some usages are longer than the model's 128-token limit. XL-Lexeme cuts long inputs around the marked target word, so the target is still inside what the model reads.

The human scores come from annotations of these same usages, which is how DWUGs are normally evaluated. So these numbers are not directly comparable to results on usages sampled from the whole corpus.

## Next

The older newspapers use spellings like *wackra* and *wäl*, where modern Swedish has *vackra* and *väl*. I want to run the same measure on the original text and on a version with these spellings normalized, and see which one agrees better with the human scores.

## Running it

Open the notebook in Google Colab, choose a T4 GPU and run all cells. It takes about ten minutes. I ran it with Python 3.13, torch 2.14.1, transformers 5.24.1 and sentence-transformers 5.7.0.
