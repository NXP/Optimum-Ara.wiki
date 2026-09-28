# Ara Llama Model Classes

Purpose of these classes is to run an `ara` model on `ara` device with the ease of hugging face apis.

We have added two LlaMA specific classes.

- [AraLlamaConfig](#arallamaconfig)
- [AraLlamaForCausalLM](#arallamaforcausallm)

## AraLlamaConfig()

**AraLlamaConfig** is a configuration class that extends `AraPretrainedConfig` (which extends transformers **PretrainedConfig** class) with `ara llama` specific configuration parameters.

```python
model_type = "ara_llama"
```

Checkout `AraPretrainedConfig` class for more info, refer [AraPretrainedConfig](https://github.com/NXP/Optimum-Ara/wiki/Base-AraPretrainedConfig#arapretrainedconfig-apis).

### Example:

```python
from optimum.ara import AraLlamaConfig

config = AraLlamaConfig.from_pretrained("./models/llama2-7b/")
```

## AraLlamaForCausalLM()

**AraLlamaForCausalLM** is a model specific class which extends `AraModelForCausalLM`

Checkout `AraModelForCausalLM` class for more info, refer [AraModelForCausalLM](https://github.com/NXP/Optimum-Ara/wiki/Base-AraModelForCausalLM#aramodelforcausallm-apis).

### Example:

```python
from optimum.ara import AraLlamaForCausalLM

model = AraLlamaForCausalLM.from_pretrained("./models/llama2-7b/")
```
