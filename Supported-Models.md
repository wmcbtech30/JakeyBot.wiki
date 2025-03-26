*This can subject to change*

Jakey offers variety of models from Google, as well as other providers such as OpenAI, Mistral, Anthropic, and more models with OpenRouter proxies. Understand these models' properties such as its hosting origin, model support, and use cases.

Currently Jakey supports models that is using serverless APIs, supports caching, and lower pricing. You can also provide your own API keys within the `dev.env` file or through environment variables according to the documentation of the SDK.

It uses LiteLLM for simplified model management and unified inferencing without the need of installing per-model SDKs, while Gemini uses the official SDK.

To see the models live, use `/model list` command and set the default model with `/model set` command when using the Jakey @ experience

## History and model usage
Because the APIs are different and doesn't use a unified solution like LangChain, conversation history are separated and branched while function calling name and prompt count remains shared. 

For example, telling Gemini your name is John Smith would only make Gemini remember it as you use that model while GPT-4o doesn't remember what you've discussed with Gemini. Tool results, image inputs are also separated. Running `/sweep` command wipes all conversation across models.

Please see the [table comparison](#table_comparison) below to see the breakthroughs
## Available Jakey Models
The following models are available for use with Jakey, keep in mind that some models have its own limitations so choose what's best for your needs.

### Gemini
Gemini models offer the longest context window with balanced intelligence and speed with 1-2 million input tokens. This is the default model Jakey uses due to versatility. Here you can use Jakey with the following use cases:
- Analyze long and complex PDFs complete with images and retains its fidelity utilizing for the model to see, with long context
- Get specific excerpts of a certain video clip
- Transcribe or describe audio files with fraction of speed
- Chat tasks that require longer memory retention
- Creative writing tasks
- Solve complex math problems
- Understand both 2D and 3D images and utilize spatial understanding capabilities
- Roleplay and strong instruction following

Available model versions:
- `gemini-2.0-flash-thinking-exp-01-21`
- `gemini-2.0-flash-001`
` `gemini-2.0-flash-lite-001`
- `gemini-2.5-pro-exp-03-25`
- `learnlm-1.5-pro-experimental`

### OpenAI
OpenAI offers reasoning and non-reasoning multimodal models, enabling you to get work done ranging from every day to advanced chat tasks.

Available model versions:
- `gpt-4o` - points to `gpt-4o-2024-08-06`
- `gpt-4o-mini` - `gpt-4o-mini-2024-07-18`
- `o3-mini` (with medium reasoning effort)
- `o1` (with medium reasoning effort)

Currently GPT-4o only supports image inputs, with audio input and output coming soon.

### Claude 3 models
Claude 3 models are latest iterations of the Anthropic model family. Ranging from intelligence and speed from Claude 3 Haiku to Claude 3.5 Sonnet, it surpasses most LLMs in terms of coding capabilities, creative human-like writing, and can tackle complex questions

Claude 3.5 Sonnet and 3.5 Sonnet (New) offers wide range of capabilities including:
- Complex coding such as writing and debugging high quality code surpasses all LLMs
- Creative writing
- Detailed responses
- Tasks that require multi-step planning and understanding
- Image analysis tasks

Available model versions:
- `claude-3-5-sonnet-20241022` - Latest upgraded version of the 3.5 Sonnet also known as Claude 3.5 Sonnet v2.
- `claude-3-7-sonnet-latest` - Anthropic's first and latest hybrid reasoning LLM, with slider controls to determine the number of tokens needed to be used for thinking responses.

### XAI Grok
As of today writing 03/26/2025. Grok 3 is still not available on the API, for now, we offer latest multimodal Grok model.

Available model versions:
- `grok-2-vision-1212`

### Mistral
Jakey offers mistral models and its superior for language and coding specific tasks as well of its reasoning capabilities, but it remains on-par with other commercial models like GPT-4o and outclassed by Claude 3.5 sonnet
- Gather insights of specific information
- Assist with natural language tasks that involves multilingual capabilities
- Get help with coding and draft code

Available model versions:
- `pixtral-large-latest`

### OpenRouter
Access more models by setting `openrouter` as a model using `/model set:` command

If you don't provide model name `model_provider/model_id` it will fallback to `openai/gpt-4o-mini`. However you can always get and set models from https://openrouter.ai/models

Vision models are also supported natively such as Grok 2, Gemini 1.5, GPT-4o, Pixtral, and more.