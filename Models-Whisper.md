# Whisper Model Classes

Whisper is a series of large language models (LLMs) based on encoder–decoder architecture. Whisper is designed for efficient inference, using an encoder–decoder architecture that separates audio processing from text generation.

We have added two Whisper specific classes.

- [AraWhisperConfig](#arawhisperconfig)
- [AraModelForWhisper](#aramodelforwhisper)

## AraWhisperConfig

**AraWhisperConfig** is a configuration class that extends **AraPretrainedConfig**.

```text
"model_type": "ara_whisper"
```

To know more about the AraPretrainedConfig class, refer [AraPretrainedConfig](https://github.com/NXP/Optimum-Ara/wiki/Base-AraPretrainedConfig#arapretrainedconfig-apis).

### Example:

```python
from optimum.ara import AraWhisperConfig

configuration = AraWhisperConfig.from_pretrained("./models/whisper/")
```

## AraModelForWhisper

**AraModelForWhisper** class extends **AraModelForSpeechSeq2Seq**.

Client APIs are same a parent class.
To know more about **AraModelForSpeechSeq2Seq**, refer [AraModelForSpeechSeq2Seq](https://github.com/NXP/Optimum-Ara/wiki/Base-AraModelForSpeechSeq2Seq#aramodelforspeechseq2seq-apis).

### Example:

```python
from optimum.ara import AraWhisperConfig

configuration = AraModelForWhisper.from_pretrained("./models/whisper/")
```
