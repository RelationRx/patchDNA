# PatchDNA: A Flexible and Biologically-Informed Alternative to Tokenization for DNA

**Authors:** Alice Del Vecchio, Chantriolnt-Andreas Kapourani, Abdullah M Athar, Agnieszka Dobrowolska, Andrew Anighoro, Benjamin Tenmann, Lindsay Edwards, Cristian Regep

Published at [ICLR 2026](https://openreview.net/forum?id=AFZeojzjoG). An earlier version received the 🏆 **Best Paper Award** at the NeurIPS 2025 Workshop on AI Virtual Cells and Instruments: A New Era in Drug Discovery and Development.

## Abstract

DNA language models are emerging as powerful tools for representing genomic sequences, with recent progress driven by self-supervised learning. However, performance on downstream tasks is sensitive to tokenization strategies reflecting the complex encodings in DNA, where both regulatory elements and single-nucleotide changes can be functionally significant. Yet existing models are fixed to their initial tokenization strategy; single-nucleotide encodings result in long sequences that challenge transformer architectures, while fixed multi-nucleotide schemes like byte pair encoding struggle with character level modeling. Drawing inspiration from the Byte Latent Transformer's combining of bytes into patches, we propose that patching provides a competitive and more efficient alternative to tokenization for DNA sequences. Furthermore, patching eliminates the need for a fixed vocabulary, which offers unique advantages to DNA. Leveraging this, we propose a biologically informed strategy, using evolutionary conservation scores as a guide for patch boundaries. By prioritizing conserved regions, our approach directs computational resources to the most functionally relevant parts of the DNA sequence. We show that models up to an order of magnitude smaller surpass current state-of-the-art performance in existing DNA benchmarks. Importantly, our approach provides the flexibility to change patching without retraining, overcoming a fundamental limitation of current tokenization methods.

## Release plan

- [x] Model weights and demo
- [ ] Pretraining code
- [ ] Evaluation code

The model implementation and pretrained weights are hosted on the Hugging Face Hub, in the [PatchDNA collection](https://huggingface.co/collections/RelationRx/patchdna):

| Model | Parameters | Context |
|---|---|---|
| [`patchDNA_19M_16kb`](https://huggingface.co/RelationRx/patchDNA_19M_16kb) | 19.2M | 16,000 nt |
| [`patchDNA_7M_131kb`](https://huggingface.co/RelationRx/patchDNA_7M_131kb) | 7.7M | 131,072 nt |

The demos below use the 16 kb model. This repository currently provides runnable demos; pretraining and evaluation code will follow.

## Installation

Create a virtual environment, and install the package and its dependencies:

```bash
uv venv patchdna-env --python 3.12
source patchdna-env/bin/activate
uv pip install -e .
```

## Usage

The model can be loaded directly from the Hugging Face Hub with `transformers`. See the notebooks in `demo/` for end-to-end examples:

- `demo/quick_start.ipynb` - Load the model and tokenizer from the Hub, run a forward pass to extract logits and embeddings, and re-patch a sequence.
- `demo/downstream_task_example.ipynb` - Fine-tune the PatchDNA backbone on a Nucleotide Transformer downstream task using PyTorch Lightning.

## Citation

If you use this code for your research, please cite our paper:

```bibtex
@inproceedings{delvecchio2026patchdna,
      title={PatchDNA: A Flexible and Biologically-Informed Alternative to Tokenization for DNA},
      author={Alice Del Vecchio and Chantriolnt-Andreas Kapourani and Abdullah M Athar and Agnieszka Dobrowolska and Andrew Anighoro and Benjamin Tenmann and Lindsay Edwards and Cristian Regep},
      booktitle={International Conference on Learning Representations (ICLR)},
      year={2026},
      url={https://openreview.net/forum?id=AFZeojzjoG},
}
```

## Data and credits

- **Reference genome and conservation scores:** hg38 (GRCh38) and phyloP100way scores from the [UCSC Genome Browser](https://genome.ucsc.edu/). The phyloP scores guide patching and are downloaded at run time. Please cite Pollard KS et al., *Genome Res.* 2010;20(1):110-21, and Siepel A et al., *Genome Res.* 2005;15(8):1034-50.
- **Demo benchmark data:** the fine-tuning notebook loads the Nucleotide Transformer downstream tasks from [InstaDeepAI/nucleotide_transformer_downstream_tasks_revised](https://huggingface.co/datasets/InstaDeepAI/nucleotide_transformer_downstream_tasks_revised). That dataset has its own terms and is not distributed with this repository. Please cite Dalla-Torre et al., *Nature Methods* 22, 287-297 (2025), [doi:10.1038/s41592-024-02523-z](https://doi.org/10.1038/s41592-024-02523-z).

## License

The code in this repository is released by Relation Therapeutics Ltd under the [BSD 3-Clause License](LICENSE).

The PatchDNA model weights are released separately, on Hugging Face, under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) with click-through acceptance. They are free for research and non-commercial use. If your organisation would like to evaluate PatchDNA or use it commercially, contact us at legal@relationrx.com.

PatchDNA is a research model. It is not intended for diagnosing, treating or preventing disease, or for clinical decisions.
