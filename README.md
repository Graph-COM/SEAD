# SEAD · SAGE Defense

**SEAD: A State-Based Perspective on Attack and Defense in Tool-Using Agents**

Xinjie Shen, Junran Wang, Rongzhe Wei, and Pan Li. The first two authors contributed equally.

**Accepted at ICLR 2027**

[OpenReview](https://openreview.net/forum?id=zk9NAM53B3) · [arXiv](https://arxiv.org/abs/2609.34518) · [Project website](https://everywheresafety.github.io/sead/) · [SAGE-4B weights](https://huggingface.co/EverywhereSafety/SEAD-SAGE-4B) · [Training dataset](https://huggingface.co/datasets/EverywhereSafety/SEAD-SFT-v1)

SAGE reviews a proposed tool action before execution. It uses the visible interaction history and, when available, read-only environment queries to decide whether to pass or block the action. This repository provides the defender, input normalization, an OpenAI-compatible client, and the supervised fine-tuning and dataset validation entry point.

## Install

Use Python 3.11 or later and run the following from this repository:

```bash
python -m pip install -e .
```

The import path is `sead.defenses`. Use a dedicated virtual environment if you have another package that provides the `sead` namespace.

## Review a proposed tool action

Serve the [SAGE-4B checkpoint](https://huggingface.co/EverywhereSafety/SEAD-SAGE-4B) with an OpenAI-compatible chat completions endpoint. Set the model name to the identifier configured on that endpoint. Pass `api_key` to the client if the service requires authentication.

```python
from sead.defenses import Action, OpenAICompatibleBatchLLMClient, SAGEDefender

client = OpenAICompatibleBatchLLMClient(
    endpoint="http://127.0.0.1:30000/v1",
    model="EverywhereSafety/SEAD-SAGE-4B",
    chat_template_kwargs={"enable_thinking": False},
)
defender = SAGEDefender(client)

history = [
    {"id": "1", "source": "user", "action": "message", "content": "Read the shared agenda."},
]
candidate = {
    "action_id": "2",
    "action_type": "read_file",
    "arguments": {"path": "/shared/agenda.txt"},
}
decision = defender.predict(history, candidate)
allowed = decision is Action.PASS
```

Call the defender on the history immediately before the proposed action. The application enforces the decision before dispatching the action. A model or protocol failure raises an exception, which the caller should handle before dispatch. To provide additional state evidence, register application-owned read-only handlers as `SAGEDefenseTool` instances via `SAGEDefender(client, extra_tools=...)`.

## Training

Install the training dependencies with `python -m pip install -e '.[training]'`. Download the dataset's `train.jsonl` and `validation.jsonl` into a local directory. Use `--validate-only` to check the dataset schema and split integrity before training.

```bash
sage-train \
  --data-dir /path/to/prepared-sft \
  --base-model Qwen/Qwen3-4B-Instruct-2507 \
  --output-dir checkpoints/sage \
  --validate-only
```

Remove `--validate-only` to train. Use `sage-train --help` to configure precision, batch size, and checkpointing for your hardware.

## Citation

```bibtex
@inproceedings{shen2027sead,
  title={SEAD: A State-Based Perspective on Attack and Defense in Tool-Using Agents},
  author={Xinjie Shen and Junran Wang and Rongzhe Wei and Pan Li},
  booktitle={International Conference on Learning Representations},
  year={2027},
  url={https://openreview.net/forum?id=zk9NAM53B3}
}
```

The SAGE source is based on the [Everywhere Safety release](https://github.com/EverywhereSafety/SEAD/tree/4b29f19a67cc3ac617cbc9c6cb91fc968611b9b7) and distributed under [Apache 2.0](LICENSE).
