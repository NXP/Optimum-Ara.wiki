# Ara Qwen Model Classes

Purpose of these classes is to run an `ara` model on `ara` device with the ease of hugging face apis.

We have added two Qwen-specific classes.

- [AraQwenConfig](#araqwenconfig)
- [AraQwenForCausalLM](#araqwenforcausallm)

## AraQwenConfig()

**AraQwenConfig** is a configuration class that extends `AraPretrainedConfig` (which extends transformers **PretrainedConfig** class) with `ara qwen` specific configuration parameters.

```python
model_type = "ara_qwen"
```

Checkout `AraPretrainedConfig` class for more info, refer [AraPretrainedConfig](https://github.com/NXP/Optimum-Ara/wiki/Base-AraPretrainedConfig#arapretrainedconfig-apis).

### Example:

```python
from optimum.ara import AraQwenConfig

config = AraQwenConfig.from_pretrained("./models/qwen2_7b/")
```

## AraQwenForCausalLM()

**AraQwenForCausalLM** is a model specific class which extends `AraModelForCausalLM`

Checkout `AraModelForCausalLM` class for more info, refer [AraModelForCausalLM](https://github.com/NXP/Optimum-Ara/wiki/Base-AraModelForCausalLM#aramodelforcausallm-apis).

### Example:

```python
from optimum.ara import AraQwenForCausalLM

model = AraQwenForCausalLM.from_pretrained("./models/qwen2_7b/")
```
