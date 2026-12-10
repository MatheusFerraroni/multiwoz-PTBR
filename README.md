# MultiWOZ 2.2 in Brazilian Portuguese

MultiWOZ-PTBR adapts the English [MultiWOZ](https://github.com/budzianowski/multiwoz) task-oriented dialogue corpus for research in Brazilian Portuguese. The team used Google Cloud Translate to translate utterances and slot values. The main contribution of this fork is the translated data and the notebooks for checking how annotations align with the new wording.

The original domains and task structure remain visible in the [schema](data/MultiWOZ_2.2/schema.json). Treat the model code at the repository root as inherited from the upstream project when deciding what to reuse.

## Read a dialogue

The translated files live under [data/MultiWOZ_2.2](data/MultiWOZ_2.2/). There are 17 [training files](data/MultiWOZ_2.2/train/), two [development files](data/MultiWOZ_2.2/dev/) and two [test files](data/MultiWOZ_2.2/test/).

From the repository root, this example prints the first exchange in the development set using only the Python standard library.

```python
import json
from pathlib import Path

path = Path("data/MultiWOZ_2.2/dev/dialogues_001.json")
dialogue = json.loads(path.read_text(encoding="utf-8"))[0]
for turn in dialogue["turns"][:2]:
    print(turn["speaker"], turn["utterance"])
```

Inspect `turn["frames"]` alongside the text to see the annotations. The [format notes](data/MultiWOZ_2.2/README.md) describe the MultiWOZ 2.2 fields and ontology.

## Why alignment needs review

A value translated in isolation can differ from the wording chosen in context. For example, a restaurant request might say *no centro* while a separately translated area label reads *centro da cidade*. The meaning is close, but an exact span lookup will fail. Translation can also move the start and end of a matching phrase.

The project originally reported **23,530 matches and 2,358 inconsistencies**. That is about 9.1% of the 25,888 checks. This historical figure describes annotation alignment. It does not measure overall translation quality or the share of dialogues with errors.

For span-sensitive tasks, check the annotations against the exact files you use. Two notebooks support that work.

- [Inspect recurring mismatches](improve_multiwoz_ptbr.ipynb) and add handling for specific translation patterns.
- [Review start and end offsets](data/MultiWOZ_2.2/corrigir_start_end_multiwoz_ptbr.ipynb) in the translated utterances.

Read the notebook cells before running them. They can fetch files and recreate the relative `new/` directory, deleting previous contents. Use a separate working directory and keep a copy of any manual corrections.

## Contributors and attribution

The Brazilian Portuguese adaptation was a collaborative project.

| Role | Contributors |
| --- | --- |
| Project coordinator | Júlio César dos Reis |
| Associate researcher | Leandro A. Villas |
| Postdoctoral researchers | Allan M. de Souza and Rafael Roque |
| Doctoral researcher | Matheus Ferraroni Sanches |
| Master's students | Jader and Paula Jeniffer dos Santos |
| Undergraduate students | Andreis and Henrique |

When using the adaptation, credit the translation team and the [original MultiWOZ project](https://github.com/budzianowski/multiwoz). Consult the [repository license](LICENSE) and the applicable upstream dataset terms for your use case.
