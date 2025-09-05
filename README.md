# Tiny-SD

Generates high-quality images from text prompts. It translates textual descriptions into unique visual art, giving the system a powerful creative output.

Original model: [segmind/tiny-sd](https://huggingface.co/segmind/tiny-sd)

---
## Plugin Config
```yaml
aeon_plugin:
  plugin_name: tiny-sd
  type: text-image
  model_path: ./model/
  command: /image
  parameters: <PROMPT>
  desc: Generate images with prompt
  # Custom config
  width: 512
  height: 512
  negative_prompt: ""
```

