# LLM prompts for vascular radiology report extraction

Prompts from two studies that used a locally hosted open-weight model, **Llama 3.3 70B Instruct**, to extract structured data from free-text reports.

> **Papers in preparation.** Citations for the aortic dissection and osteomyelitis studies will be added here on publication. Until then, please cite this repository (see `CITATION.cff`).

No patient data is included in this repository.

## Prompts

| Study | Prompt | Input | Extracts | max_tokens |
|---|---|---|---|---|
| Aortic dissection | `prompts/dissection/prompt_classification.txt` | CTA report | dissection (y/n), Stanford type, prior repair | 600 |
| | `prompts/dissection/prompt_zones.txt` | CTA report | proximal / distal aortic zone (0–11), malperfusion zones | 800 |
| | `prompts/dissection/prompt_diameters.txt` | CTA report | ~30 aortic and iliofemoral diameters (mm) | 2500 |
| Osteomyelitis | `prompts/osteo/osteo_classification_prompt.txt` | foot X-ray / MRI report | class (1 negative, 2 uncertain, 3 positive), laterality, bone | 256 |

Every output field, and the rules applied to the model's answers, are described in **[docs/output_schema.md](docs/output_schema.md)**.

## Model

- Model used in the studies: **[ibnzterrell/Meta-Llama-3.3-70B-Instruct-AWQ-INT4](https://huggingface.co/ibnzterrell/Meta-Llama-3.3-70B-Instruct-AWQ-INT4)** (AWQ INT4 quantization, about 40 GB)
- Original model from Meta: [meta-llama/Llama-3.3-70B-Instruct](https://huggingface.co/meta-llama/Llama-3.3-70B-Instruct). This is gated: request access on the page, then run `huggingface-cli login`.
- Use is governed by the [Llama 3.3 Community License](https://www.llama.com/llama3_3/license/). The model is not distributed here.

The studies served the model with [vLLM](https://docs.vllm.ai/) (2026 releases) on 2 × NVIDIA RTX 6000 Ada (48 GB each), using vLLM's OpenAI-compatible server:

```bash
pip install vllm
python -m vllm.entrypoints.openai.api_server \
    --model ibnzterrell/Meta-Llama-3.3-70B-Instruct-AWQ-INT4 \
    --host 127.0.0.1 --port 8001 \
    --tensor-parallel-size 2 --max-model-len 16384 \
    --gpu-memory-utilization 0.60 --quantization awq --dtype half --enforce-eager
```

## How the prompts were used

Each report was sent as a single chat request:

- **System message:** the prompt file, unchanged
- **User message:** the report text. Before sending, runs of 5 or more digits were replaced with `[ID]`, and numeric dates (e.g. `3/14/2024`) with `[DATE]`. For osteomyelitis radiology, up to three report fields per patient were joined with a blank line.
- **Settings:** `temperature = 0`, `top_p = 1`, and `max_tokens` as listed in the table above
- **Output:** each prompt asks for a single JSON object. Code fences or extra text around it were stripped before parsing.
- **Dissection:** each report went through all three prompts. Classification ran first, then zones and diameters, and the three answers were merged.

Minimal example (Python, `pip install requests`):

```python
import json, requests

prompt = open("prompts/osteo/osteo_classification_prompt.txt", encoding="utf-8").read()
report = "MRI left foot ... IMPRESSION: Osteomyelitis of the first metatarsal head."

resp = requests.post("http://127.0.0.1:8001/v1/chat/completions", json={
    "model": "ibnzterrell/Meta-Llama-3.3-70B-Instruct-AWQ-INT4",
    "messages": [{"role": "system", "content": prompt},
                 {"role": "user", "content": report}],
    "temperature": 0.0, "top_p": 1.0, "max_tokens": 256,
})
answer = resp.json()["choices"][0]["message"]["content"]
print(json.loads(answer[answer.find("{"): answer.rfind("}") + 1]))
```

The same request works with any OpenAI-compatible server; only the model above was evaluated.

The dissection results also depend on a few deterministic rules applied after the model answers: a keyword gate, cm-to-mm correction, and the overall maximum diameter. These are described in [docs/output_schema.md](docs/output_schema.md#post-processing-applied-after-the-model). The study code is available from the authors on reasonable request.

## Limitations

- **Research use only.** Not a medical device. Do not use for clinical decisions.
- **Validate locally.** The prompts were developed on reports from a single institution and contain rules tuned to its reporting style. Before relying on the output, check it against manual review on a sample of your own reports.
- **De-identification.** The digit and date masking above is not de-identification. Follow your institution's IRB and data-governance requirements, and keep the model server on an approved network.
- **Exact prompts.** To compare with the published results, use the prompts exactly as released (tag `v1.0`).

## License

The prompts and documentation are licensed under [CC BY 4.0](LICENSE).
