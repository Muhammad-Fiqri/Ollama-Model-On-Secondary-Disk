# This repo is made to make you able to download ollama models to secondary disk in Linux

# Install Ollama Models to 2nd Disk:
```
echo 'export OLLAMA_MODELS="/mnt/secondary_disk/ollama-models"' >> ~/.zshrc
source ~/.zshrc
```
```
ollama serve
ollama pull model_name
```
Change .zshrc to .bashrc if you use Bash instead of ZShell

# Moving Ollama Models from Primary Disk to 2nd Disk:
```
rsync -a ~/.ollama/models/ /mnt/secondary_disk/ollama-models/
rm -rf ~/.ollama/models/*
```
