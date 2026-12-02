# Running Akane locally

This is the starting point for running Akane on your own computer with open-source models, using [Ollama](https://ollama.com).

## 1. Install Ollama
Download it from [ollama.com](https://ollama.com) (Windows, macOS, Linux).

## 2. Pick a model
A good start that can also understand images:

```
ollama pull gemma3:12b
```

Less memory? Use `gemma3:4b`. More power? Try `gemma3:27b`.

## 3. Create Akane
Put Akane's character text in the `SYSTEM` block of the [`Modelfile`](Modelfile), then run:

```
ollama create akane -f Modelfile
ollama run akane
```

## 4. Document what you used
Record hardware, model and settings here so others can repeat it.

| Item | Value |
| --- | --- |
| Hardware |i7-7700K, 32 GB RAM|
| Model | RX 5700 XT 8 GB |
| Date tested | TODO |
