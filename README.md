# Talking Translator for Raspberry Pi 5

Translates English text from a string to another language using [SmolLM3](https://huggingface.co/HuggingFaceTB/SmolLM3-3B), then speaks the translations using [Piper1-gpl](https://github.com/OHF-Voice/piper1-gpl/)

## Installation

Install Ollama by following instructions here: https://ollama.com/download

Create local Ollama LLM instance for SmolLM3 with this command:
```
ollama create translator-smollm3 -f SmolLM3.modelfile
```

Create and activate a python virtual environment with:
```shell
python -m venv translator_venv
source translator_venv/bin/activate
```

Install python dependencies
```shell
pip install -r requirements.txt
```

Download the voices using the helper script
```shell
./download_voices.sh
```


## Usage

usage: Translator [-h] [-l LANGUAGE] [-r] [-t] [input]

Translates a word or phrase from english to another language and then speak the translation.

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  -l LANGUAGE, --language LANGUAGE
  -r, --replay
  -t, --history

Made with: SmolLM3 & Piper1-gpl