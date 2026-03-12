# Autocomplete System

## Description
Trie-based autocomplete system that suggests words based on prefix matching with frequency ranking.

## Features
- Fast prefix-based search
- Frequency-based ranking
- Top-K suggestions

## Usage
```python
system = AutocompleteSystem()
system.insert("word", frequency=1)
suggestions = system.autocomplete("pre", top_k=5)
```

## Run
```bash
python autocomplete.py
```
