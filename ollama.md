# Compare Ollama memory placement on two hosts

Use the same model digest, quantization, context length and concurrency. Keep the endpoint on loopback. Run the following on each host while the model is loaded.

```sh
ollama --version
ollama ps
curl -fsS http://127.0.0.1:11434/api/ps > snapshot.json
python3 footprint.py --file snapshot.json
```

Run the last command from [ollama-footprint](https://github.com/CrateHost-in/ollama-footprint). Keep each host's snapshot separate. The raw JSON contains the digest when supplied by the server.

## Interpret the difference

- Empty model list — repeat during inference. The idle keep-alive window may have expired.
- Different context lengths — align context first. Larger contexts can increase memory use even with identical weights.
- Extra loaded models — repeat in an isolated test process with only the target model loaded.
- Same reported size but different VRAM placement — compare free accelerator memory, device visibility and runtime logs before changing the model.

For example, a reported size of 6 GiB and 4 GiB in VRAM leaves 2 GiB outside VRAM by subtraction. This figure cannot predict system RAM requirements by itself.

For a latency comparison, separate the first cold request from warm requests. Keep prompt and generated token counts comparable. Record time to first token and output tokens per second separately.

[Running models API](https://docs.ollama.com/api/ps) · [Context length](https://docs.ollama.com/context-length)
