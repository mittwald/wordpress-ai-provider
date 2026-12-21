=== AI Provider for mittwald ===
Contributors: mittwald, lukasfritzedev, mhelmich
Tags: AI, llm, gpt, artificial-intelligence, connector
Requires at least: 7.0
Tested up to: 7.1
Stable tag: trunk
Requires PHP: 7.4
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Connects WordPress AI to mittwald AI Hosting, enabling AI-powered features via an OpenAI-compatible provider integration.

== Description ==

This plugin integrates [mittwald AI Hosting](https://developer.mittwald.de/docs/v2/platform/aihosting/) with WordPress AI features, enabling AI-powered features on your WordPress site using mittwald's infrastructure.

This plugin requires WordPress 7.0 or newer.

== Supported Operations & Models ==

= Chat Completions =

Fully supported for conversational AI, content generation, and chat-based interactions.

**Available Models:**
- **GPT-OSS**: `gpt-oss-120b`
- **Qwen**: `Qwen3.5-122B-A10B-FP8`, `Qwen3.6-35B-A3B-FP8`, `Qwen3.8-27B-NVFP4` and `Qwen4-35B-A3B-NVFP4` (support vision/image input, `Qwen4-35B-A3B-NVFP4` in Testphase), `Qwen3.5-0.8B`
- **Ministral**: `Ministral-3-14B-Instruct-2512` (supports vision/image input)
- **DeepSeek**: `DeepSeek-V4.1-Flash-1214` (supports vision/image input, in Testphase)
- **Kolibri**: `Kolibri-1.1` (German and English, in Testphase)
- **GLM OCR**: `GLM-OCR`, for extracting text from an image; it takes an image with a text prompt and supports none of the capabilities below

**Capabilities:**
- Standard text chat
- Image vision (Ministral, the larger Qwen models, and DeepSeek-V4.1-Flash-1214)
- JSON output formatting
- Tool/function calling

= Embeddings =

**Available Models:**
- **Qwen Embedding**: `Qwen3-Embedding-8B`

**Capabilities:**
- Text to vector, one embedding per input
- 4096-dimensional vectors by default, up to 32,768 tokens of context per input
- A narrower vector on request, via the `dimensions` option
- Several inputs per request; embeddings are returned in input order

The `dimensions` option accepts 256, 512, 768, 1024, 1536, 2048, 3072 and 4096;
256 is the documented floor, as retrieval quality degrades below it. Any other
width is refused before a request is sent: automatic model selection finds no
suitable model, and an explicitly chosen model rejects the width and lists the
accepted ones. Pass the width through the `dimensions` option itself; as a
custom option it is refused. The endpoint L2-normalises a
projected vector, so you can use it directly for dot-product similarity without
normalising it yourself.

Vector storage is out of scope for this plugin — it returns the vectors and
never touches a database.

Embeddings need version 1.4.0 or newer of the WordPress AI client. WordPress
7.0 and 7.1 bundle an older version, but the [AI Experiments](https://wordpress.org/plugins/ai/)
plugin adds embedding support to it from version 1.3.0 on. Without either, the
embedding model is not offered, and every other model keeps working.

= Text to Speech =

**Available Models:**
- **Qwen TTS**: `Qwen3-TTS-12Hz-1.7B-CustomVoice`

**Capabilities:**
- Voices: `aiden`, `dylan`, `eric`, `ono_anna`, `ryan`, `serena`, `sohee`, `uncle_fu`, `vivian` (defaults to `aiden`)
- Output formats: `audio/mpeg` (default), `audio/wav`, `audio/flac`, `audio/ogg`
- Parameters such as `speed`, `language` and `instructions`

== Installation ==

Install this plugin:

* Install the plugin in the WordPress Dashboard or
* Download the plugin files and upload it manually to the server
* Activate the plugin

Alternatively, use the WP CLI to install this plugin:

`wp plugin install --activate mittwald-ai-provider`

= Configuration =

1. **Obtain an API Key**: Follow the [mittwald AI Hosting access guide](https://developer.mittwald.de/docs/v2/platform/aihosting/access-and-usage/access/) to get your API credentials.
2. **Store AI Client Credentials** (choose one):
    - In WordPress admin:
      - Navigate to Settings > Connectors (`/wp-admin/options-connectors.php`)
      - Fill in the mittwald API key and save
    - In `wp-config.php` via WP-CLI: `wp config set MITTWALD_API_KEY your-api-key`
    - In `wp-config.php` via direct file edit: `define( 'MITTWALD_API_KEY', 'your-api-key' );`
    - As environment variable (for example in Apache config): `SetEnv MITTWALD_API_KEY your-api-key`
3. **Enable AI experiments** (optional):
    - To actually use the connector, you need a plugin that makes use of the AI connector. The Plugin [AI Experiments](https://wordpress.org/plugins/ai/) is the official example. Install and activate the plugin.
    - Navigate to Settings > AI Experiments (`/options-general.php?page=ai-experiments`)
    - Select »Enable Experiments« and Save
    - Select the Experiments you want to use and Save

== Frequently Asked Questions ==

= How do I get a mittwald AI hosting API key? =

To obtain an API Key follow the [mittwald AI Hosting access guide](https://developer.mittwald.de/docs/v2/platform/aihosting/access-and-usage/access/) to get your API credentials.

= Does mittwald AI hosting have rate Limits or usage quotas? =

mittwald AI Hosting has usage limits based on your account tier. For details on usage limits and terms, see the [mittwald AI Hosting terms of use](https://developer.mittwald.de/docs/v2/platform/aihosting/access-and-usage/terms-of-use/).

== Screenshots ==

1. AI Connectors settings page where you can enter your mittwald AI Hosting API key.
