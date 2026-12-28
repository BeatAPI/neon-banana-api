# beatapi-neon-banana

Python client for developers searching for Neon Banana, powered by the canonical [Nano Banana 3 API](https://beatapi.io/nano-banana-3-api) on BeatAPI. This package calls the same Nano Banana 3 endpoint using your `BEATAPI_API_KEY`.

Read the canonical endpoint spec in the [Nano Banana 3 API Documentation](https://beatapi.io/docs/api-reference/image-api/nano-banana-3), browse working examples in the [Nano Banana 3 Prompt Gallery](https://beatapi.io/nano-banana-3-prompts), and check live unit rates on [BeatAPI Pricing](https://beatapi.io/pricing).

## Installation

```bash
python -m pip install beatapi-neon-banana
export BEATAPI_API_KEY="your-api-key"
```

## Python

Neon Banana uses the `nano-banana-3-beta` model ID.

```python
from beatapi_neon_banana import create_task, wait_for_task

task = create_task({
    "model": "nano-banana-3-beta",
    "prompt": "Brushed titanium headphones on wet basalt stone.",
    "resolution": "1K",
    "aspect_ratio": "1:1",
    "output_format": "png"
})
print(task["id"])
print(wait_for_task(task["id"]))
```

## CLI

Omit `--wait` to return the submitted task immediately.

```bash
beatapi-neon-banana --wait '{"prompt":"Brushed titanium headphones on wet basalt stone.","resolution":"1K","aspect_ratio":"1:1","output_format":"png"}'
```

## Pricing snapshot

1K and 2K images cost $0.025 each, 4K $0.035 and 8K $0.05.

## Resources

- **Canonical Model Page**: [Nano Banana 3 API](https://beatapi.io/nano-banana-3-api)
- **Pricing**: [BeatAPI Pricing](https://beatapi.io/pricing)
- **API Reference**: [Nano Banana 3 API Documentation](https://beatapi.io/docs/api-reference/image-api/nano-banana-3)
- **Prompt Examples**: [Nano Banana 3 Prompt Gallery](https://beatapi.io/nano-banana-3-prompts)
- **Repository**: [BeatAPI/neon-banana-api on GitHub](https://github.com/BeatAPI/neon-banana-api)
- **Issues**: [BeatAPI/neon-banana-api issues](https://github.com/BeatAPI/neon-banana-api/issues)
