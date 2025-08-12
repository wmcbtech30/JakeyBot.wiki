*This can subject to change*

Jakey offers variety of models such as from Google, OpenAI, Moonshot AI, DeepSeek, Anthropic, and more models with OpenRouter proxies. Understand these models' properties such as its hosting origin, model support, and use cases.

Currently Jakey supports models that is using serverless APIs or OpenAI compatible endpoints like OLLAMA, supports caching, and lower pricing. You can also provide your own API keys within the `dev.env` file or through environment variables according to the documentation of the SDK.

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
- Best in class for web development and coding
- Analyze long and complex PDFs complete with images and retains its fidelity utilizing for the model to see, with long context
- Get specific excerpts of a certain video clip
- Transcribe or describe audio files with fraction of speed
- Chat tasks that require longer memory retention
- Creative writing tasks
- Solve complex math problems
- Understand both 2D and 3D images and utilize spatial understanding capabilities
- Roleplay and strong instruction following

Available model versions:
- `gemini-2.5-pro`
- `gemini-2.5-flash`
- `gemini-2.0-flash-001`
- `learnlm-2.0-flash-experimental`

Modalities: Text, Image, Video, Audio, PDF, Text files, Code.

### OpenAI
OpenAI offers reasoning and non-reasoning multimodal models, enabling you to get work done ranging from every day to advanced chat tasks.

Available model versions:
- `gpt-5` with medium reasoning output
- `gpt-5-mini` with medium reasoning effort
- `gpt-5-mini-high` with high reasoning effort
- `gpt-5-chat` version without reasoning
- `o4-mini` and `o4-mini-high`

### Claude models
Claude models are latest iterations of the Anthropic model family, best for coding and advanced agentic capabilities such as reliable tool use.

Claude 3.5 Sonne, 3.7 Sonnet and 4 Sonnet offers wide range of capabilities including:
- Complex coding such as writing and debugging high quality code
- Creative writing
- Superior tool use
- Tasks that require multi-step planning and understanding

Available model versions:
- `claude-3-5-sonnet-20241022`
- `claude-3-7-sonnet-latest` 

### XAI Grok
Available model versions:
- `grok-3-vision`

### OpenRouter
Access more models by setting `openrouter` as a model using `/model set:` command

If you don't provide model name `model_provider/model_id` it will fallback to `openai/gpt-4.1-mini`. However you can always get and set models from https://openrouter.ai/models