# Base Classes

Base classes provide the shared configuration and model functionality used across Optimum-Ara model families.

## Configuration classes

- [AraGenerationConfig](https://github.com/NXP/Optimum-Ara/wiki/Base-AraGenerationConfig#aragenerationconfig-apis) handles Ara-specific generation parameters.
- [AraPretrainedConfig](https://github.com/NXP/Optimum-Ara/wiki/Base-AraPretrainedConfig#arapretrainedconfig-apis) handles model and accelerator-interface configuration.

## Task-based classes

- [AraModelForCausalLM](https://github.com/NXP/Optimum-Ara/wiki/Base-AraModelForCausalLM#aramodelforcausallm-apis) is the base class for text causal language models such as Llama and Qwen.
- [AraModelForVisualCausalLM](https://github.com/NXP/Optimum-Ara/wiki/Base-AraModelForVisualCausalLM#aramodelforvisualcausallm) is the base class for image and video models such as LLaVA, Qwen2.5-VL, and Qwen3-VL.
- [AraModelForCausalLM](https://github.com/NXP/Optimum-Ara/wiki/Base-AraModelForCausalLM#aramodelforcausallm-apis) is also the base class for text causal language models such as Gemma 4.
- [AraModelForSpeechSeq2Seq](https://github.com/NXP/Optimum-Ara/wiki/Base-AraModelForSpeechSeq2Seq#aramodelforspeechseq2seq-apis) is the base class for speech models such as Whisper.
