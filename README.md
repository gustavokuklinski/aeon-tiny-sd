# Tiny-SD

This Plugin is a Stable Diffusion Image generator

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

## Plugin Structure

The plugin is organized into a single directory that contains its configuration and main script.

```
plugins/
└── tiny-sd/
    ├── model/
    ├── config.yml
    ├── requirements.txt
    └── main.py

```


