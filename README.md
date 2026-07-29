# makemore-notes

This repository contains my implementation and learning notes based on Andrej Karpathy's [makemore](https://github.com/karpathy/makemore) lecture series.

部分注释与文章内容使用 AI 辅助整理。

## Overview

makemore takes one text file as input, where each line is assumed to be one training thing, and generates more things like it. Under the hood, it is an autoregressive character-level language model, with a wide choice of models from bigrams all the way to a Transformer (exactly as seen in GPT).

Current implementation follows a few key papers:

- Bigram (one character predicts the next one with a lookup table of counts)
- MLP, following [Bengio et al. 2003](https://www.jmlr.org/papers/volume3/bengio03a/bengio03a.pdf)
- CNN, following [DeepMind WaveNet 2016](https://arxiv.org/abs/1609.03499)
- RNN, following [Mikolov et al. 2010](https://www.fit.vutbr.cz/research/groups/speech/publi/2010/mikolov_interspeech2010_IS100722.pdf)
- LSTM, following [Graves et al. 2014](https://arxiv.org/abs/1308.0850)
- GRU, following [Kyunghyun Cho et al. 2014](https://arxiv.org/abs/1409.1259)
- Transformer, following [Vaswani et al. 2017](https://arxiv.org/abs/1706.03762)

## Usage

The included `names.txt` dataset has the most common 32K names from [ssa.gov](https://www.ssa.gov/oact/babynames/) for the year 2018:

```
emma
olivia
ava
isabella
sophia
charlotte
...
```

Start training:

```bash
$ python makemore.py -i names.txt -o names
```

Training progress, logs, and model checkpoints will be saved to `names/`. The default model is a tiny ~200K parameter Transformer. For more training configurations, see the argparse section in the code.

To sample from the best checkpoint during or after training:

```bash
$ python makemore.py -i names.txt -o names --sample-only
```

Example generated names:

```
dontell
khylum
camatena
aeriline
najlah
sherrith
ryel
irmi
taislee
mortaz
akarli
maxfelynn
biolett
zendy
laisa
halliliana
goralynn
brodynn
romima
chiyomin
loghlyn
melichae
mahmed
irot
helicha
besdy
ebokun
lucianno
```

## Requirements

[PyTorch](https://pytorch.org) is the only requirement.

## License

MIT
