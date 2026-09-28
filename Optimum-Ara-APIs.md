# Optimum-Ara APIs

Optimum-Ara extends Hugging Face Transformers with support for the Ara accelerator and high-performance edge AI.

![Optimum-Ara APIs architecture](https://raw.githubusercontent.com/wiki/NXP/Optimum-Ara/assets/optimum-ara-apis-architecture.png)

## Enabled classes

### Task-based classes

- [AutoModelForCausalLM](#automodelforcausallm)
- [AutoModelForImageTextToText](#automodelforimagetexttotext)
- [AutoModelForVision2Seq](#automodelforvision2seq)
- [AutoModelForSpeechSeq2Seq](#automodelforspeechseq2seq)

### Other classes

- [AutoConfig](#autoconfig)
- [AraGenerationConfig](#aragenerationconfig)

## AutoModelForCausalLM

`AutoModelForCausalLM` is provided by Transformers. Importing `optimum.ara` registers Ara model classes so the class selects the correct implementation from the `model_type` in `config.json`.

- [AraLlamaForCausalLM](https://github.com/NXP/Optimum-Ara/wiki/Models-Llama#arallamaforcausallm)
- [AraQwenForCausalLM](https://github.com/NXP/Optimum-Ara/wiki/Models-Qwen#araqwenforcausallm)

See [AutoModelForCausalLM](https://github.com/NXP/Optimum-Ara/wiki/Models-Auto-Classes#automodelforcausallm) for API details.

## AutoModelForImageTextToText

`AutoModelForImageTextToText` is provided by Transformers. Importing `optimum.ara` registers the supported image-text-to-text model classes.

- [AraLlavaForConditionalGeneration](https://github.com/NXP/Optimum-Ara/wiki/Models-LLaVA#arallavaforconditionalgeneration)
- [AraQwen2_5_VLForConditionalGeneration](https://github.com/NXP/Optimum-Ara/wiki/Models-Qwen2-5-VL#araqwen2_5_vlforconditionalgeneration)
- [AraQwen2_5_ImageForConditionalGeneration](https://github.com/NXP/Optimum-Ara/wiki/Models-Qwen2-5-VL#araqwen2_5_imageforconditionalgeneration)
- [AraQwen3VLForConditionalGeneration](https://github.com/NXP/Optimum-Ara/wiki/Models-Qwen3-VL#araqwen3vlforconditionalgeneration)
- [AraQwen3ImageForConditionalGeneration](https://github.com/NXP/Optimum-Ara/wiki/Models-Qwen3-VL#araqwen3imageforconditionalgeneration)
- [AraQwen3MultiModalForConditionalGeneration](https://github.com/NXP/Optimum-Ara/wiki/Models-Qwen3-VL#araqwen3multimodalforconditionalgeneration)

See [AutoModelForImageTextToText](https://github.com/NXP/Optimum-Ara/wiki/Models-Auto-Classes#automodelforimagetexttotext) for API details.

## AutoModelForVision2Seq

`AutoModelForVision2Seq` is provided by Transformers. Importing `optimum.ara` registers the supported vision-to-sequence model classes.

- [AraLlavaForConditionalGeneration](https://github.com/NXP/Optimum-Ara/wiki/Models-LLaVA#arallavaforconditionalgeneration)
- [AraQwen2_5_VLForConditionalGeneration](https://github.com/NXP/Optimum-Ara/wiki/Models-Qwen2-5-VL#araqwen2_5_vlforconditionalgeneration)
- [AraQwen3VLForConditionalGeneration](https://github.com/NXP/Optimum-Ara/wiki/Models-Qwen3-VL#araqwen3vlforconditionalgeneration)
- [AraQwen3MultiModalForConditionalGeneration](https://github.com/NXP/Optimum-Ara/wiki/Models-Qwen3-VL#araqwen3multimodalforconditionalgeneration)

See [AutoModelForVision2Seq](https://github.com/NXP/Optimum-Ara/wiki/Models-Auto-Classes#automodelforvision2seq) for API details.

## AutoModelForSpeechSeq2Seq

`AutoModelForSpeechSeq2Seq` is provided by Transformers. Importing `optimum.ara` registers the supported speech-to-text model classes.

- [AraModelForWhisper](https://github.com/NXP/Optimum-Ara/wiki/Models-Whisper#aramodelforwhisper)

See [AutoModelForSpeechSeq2Seq](https://github.com/NXP/Optimum-Ara/wiki/Models-Auto-Classes#automodelforspeechseq2seq) for API details.

## AutoConfig

`AutoConfig` is provided by Transformers. Importing `optimum.ara` registers Ara configuration classes so `AutoConfig` selects the correct configuration from the `model_type` in `config.json`.

- [AraLlamaConfig](https://github.com/NXP/Optimum-Ara/wiki/Models-Llama#arallamaconfig)
- [AraQwenConfig](https://github.com/NXP/Optimum-Ara/wiki/Models-Qwen#araqwenconfig)
- [AraLlavaConfig](https://github.com/NXP/Optimum-Ara/wiki/Models-LLaVA#arallavaconfig)
- [AraQwen2_5VLConfig](https://github.com/NXP/Optimum-Ara/wiki/Models-Qwen2-5-VL#araqwen2_5vlconfig)
- [AraQwen2_5ImageConfig](https://github.com/NXP/Optimum-Ara/wiki/Models-Qwen2-5-VL#araqwen2_5imageconfig)
- [AraQwen3VLConfig](https://github.com/NXP/Optimum-Ara/wiki/Models-Qwen3-VL#araqwen3vlconfig)
- [AraQwen3ImageConfig](https://github.com/NXP/Optimum-Ara/wiki/Models-Qwen3-VL#araqwen3imageconfig)
- [AraQwen3MultiModalConfig](https://github.com/NXP/Optimum-Ara/wiki/Models-Qwen3-VL#araqwen3multimodalconfig)
- [AraWhisperConfig](https://github.com/NXP/Optimum-Ara/wiki/Models-Whisper#arawhisperconfig)

See [AutoConfig](https://github.com/NXP/Optimum-Ara/wiki/Models-Auto-Classes#autoconfig) for API details.

## AraGenerationConfig

`AraGenerationConfig` extends the Transformers `GenerationConfig` with Ara-specific generation parameters. See the [AraGenerationConfig API](https://github.com/NXP/Optimum-Ara/wiki/Base-AraGenerationConfig) for details.
