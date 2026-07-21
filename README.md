# chat_template_fix.jinja

Replacement `chat_template.jinja` for `HauhauCS/Qwen3.6-27B-Uncensored-HauhauCS-Aggressive` (and anything else shipping Qwen3.6's stock template). Stops `'System message must be at the beginning.'` from being raised when a `system` role lands on a non-first turn.

## What's wrong with the stock template

Qwen3.6's main render loop hard-fails any conversation that has a `system` message anywhere except the very first slot:

```jinja
{%- if message.role == "system" %}
    {%- if not loop.first %}
        {{- raise_exception('System message must be at the beginning.') }}
    {%- endif %}
```

The first system message is already rendered by the dedicated early block (`messages[0].role == 'system'`), so the main loop only reaches the `system` branch when there's a *second* system message somewhere downstream. UIs that inject depth prompts, author's notes, or mid-conversation system reminders (SillyTavern, agent frameworks, etc.) trip this constantly.

## The fix

Same `if not loop.first` guard, but render instead of raise — extra system messages become their own `<|im_start|>system ... <|im_end|>` block:

```jinja
{%- if message.role == "system" %}
    {%- if not loop.first %}
        {{- '<|im_start|>system\n' + content + '<|im_end|>\n' }}
    {%- endif %}
```

Single-line diff, nothing else touched.

## Use

```bash
# vLLM
vllm serve HauhauCS/Qwen3.6-27B-Uncensored-HauhauCS-Aggressive \
  --chat-template chat_template_fix.jinja
```

```python
# transformers
from transformers import AutoTokenizer
tok = AutoTokenizer.from_pretrained("HauhauCS/Qwen3.6-27B-Uncensored-HauhauCS-Aggressive")
tok.chat_template = open("chat_template_fix.jinja").read()
```

Or drop the file into the model directory, overwrite the original `chat_template.jinja`, and (if it's inlined there) the `chat_template` field in `tokenizer_config.json`.

## Compatibility

Written against Qwen3.6-27B-Aggressive. The same template is shared across the HauhauCS Aggressive/Balanced Qwen3.5/3.6 line and the upstream Qwen3.5/3.6 instruct models, so it should drop in anywhere those are used. The bug is upstream Qwen, not the merge.
