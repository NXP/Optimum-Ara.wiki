# Ara Gemma4 Model Classes

Purpose of these classes is to run an `ara` model on `ara` device with the ease of hugging face apis.

We have added two Gemma4-specific classes.

- [AraGemma4Config](#aragemma4config)
- [AraGemma4ForCausalLM](#aragemma4forcausallm)

## AraGemma4Config()

**AraGemma4Config** is a configuration class that extends `AraPretrainedConfig` (which extends transformers **PretrainedConfig** class) with `ara gemma4` specific configuration parameters.

```python
model_type = "ara_gemma4"
```

Checkout `AraPretrainedConfig` class for more info, refer [AraPretrainedConfig](https://github.com/NXP/Optimum-Ara/wiki/Base-AraPretrainedConfig#arapretrainedconfig-apis).

### Example:

```python
from optimum.ara import AraGemma4Config

config = AraGemma4Config.from_pretrained("./models/gemma4/")
```

## AraGemma4ForCausalLM()

**AraGemma4ForCausalLM** is a model specific class which extends `AraModelForCausalLM`

Checkout `AraModelForCausalLM` class for more info, refer [AraModelForCausalLM](https://github.com/NXP/Optimum-Ara/wiki/Base-AraModelForCausalLM#aramodelforcausallm-apis).

### Example:

```python
from optimum.ara import AraGemma4ForCausalLM

model = AraGemma4ForCausalLM.from_pretrained("./models/gemma4/")
```

### Full usage example (from `examples/gemma4.py`):

```python
import os
import sys

from transformers import AutoTokenizer, AutoModelForCausalLM, AutoConfig, TextStreamer
import optimum.ara
from optimum.ara import AraGenerationConfig

MODEL_PATH = "./models/gemma4/"
TOKENIZER_PATH = "<path to gemma4 tokenizer>"

config = AutoConfig.from_pretrained(MODEL_PATH)
tokenizer = AutoTokenizer.from_pretrained(TOKENIZER_PATH)
streamer = TextStreamer(tokenizer, stream=sys.stdout)

INPUT_PROMPT = "tell me a joke"

messages = [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": INPUT_PROMPT},
]

inputs = tokenizer.apply_chat_template(
    conversation=messages, tokenize=False, add_generation_prompt=True
)
inputs = tokenizer(inputs)

generation_config = AraGenerationConfig.from_pretrained(MODEL_PATH)
model = AutoModelForCausalLM.from_pretrained(MODEL_PATH)

output = model.generate(**inputs, streamer=streamer, generation_config=generation_config)
generated_text = tokenizer.decode(output[0])

del model
```
