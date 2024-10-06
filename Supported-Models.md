*This can subject to change*

Jakey offers variety of models from Google, as well as other providers such as OpenAI, Mistral, Anthropic, and more. Understand these models properties such as its hosting origin, model support, and use cases.

Currently Jakey supports models that is using commercially managed APIs, supports caching, and lower pricing. You can also provide your own API keys within the `dev.env` file or through environment variables according to the documentation of the SDK.

Jakey models are hosted from Gemini API, OpenAI, and others are from OpenRouter APIs to simplify the usage and billing management to access models without the need to maintain multiple API keys at once.

Keep in mind that some models may not be available without its respective client SDKs installed and will throw an `AttributeError` if trying to use the model that isn't yet available.

## History and model usage
Because the APIs are different and doesn't use a unified solution like LangChain, conversation history are separated and branched while function calling name and prompt count remains shared. 

For example, telling Gemini your name is John Smith would only make Gemini remember it as you use that model while GPT-4o doesn't remember what you've discussed with Gemini. Tool results, image inputs are also separated. Running `/sweep` command wipes all conversation across models.

## Available Jakey Models
The following models are available for use with Jakey, keep in mind that some models have its own limitations so choose what's best for your needs.

### Gemini 1.5
Gemini 1.5 Pro and Flash offers the longest context window with balanced intelligence and speed with 1-2 million input tokens. This is the default model Jakey uses due to versatility. Here you can use Jakey with the following use cases:
- Analyze long and complex PDFs complete with images and retains its fidelity utilizing for the model to see, with long context
- Get specific excerpts of a certain video clip
- Transcribe or describe audio files with fraction of speed
- Chat tasks that require attention and memory retention
- Creative writing tasks

Available model versions:
- `gemini-1.5-pro-002`
- `gemini-1.5-flash-002`
- `gemini-1.5-flash-8b`
- `gemini-1.5-pro-001`
- `gemini-1.5-flash-001`

Input token limit: 1,000,000 tokens (for flash) and 2,000,000 (for pro)

Capabilities:  
**Supports file attachments and multimodality:** Yes (through files api) \
**Supports tools:** Yes \
**Hosted at:** Gemini API

It supports variety of data inputs such as images, audio, video, and PDF documents with its fidelity retained, as well as other types like HTML, Python, JavaScript, Markdown, CSV, and other common text files.

### GPT-4o
GPT-4o offers the intelligence of GPT-4 and GPT-4 turbo (on par with Gemini 1.5 Flash May 2024 version for mini) with multimodal capabilities with a fraction of a price, in this version as opposed to the ChatGPT version of these models, it supports full 128K context window with multimodalities for both models, unlike the Free and Plus versions of ChatGPT where it is downscaled to 32K soft limit for input tokens. You can use this model with certain use cases such as:
- Get help with questions such as math and coding
- Extract text from images
- Draft certain types of data such as for content creation
- Summarize and get insights of a certain topic

Available model versions:
- `gpt-4o-2024-08-06`
- `gpt-4o-mini-2024-07-18`

Input token limit: 128,000

Capabilities:  
**Supports file attachments and multimodality:** Yes (only images) \
**Supports tools:** No (but natively supported by the model) \
**Hosted at:** OpenAI API

Currently GPT-4o only supports image inputs, with audio input and output coming soon.

### OpenAI O1
O1 models are killer models that spends more time reasoning before it could answer. Historically, LLMs generates responses based on the nearest probability or likelihood of the relationship between words or meanings... They don't actually think and can fruitfully answer based on the semantics of the user prompt or context and the model's training data; it can overlook with crucial details such as words, substrings, and other specifics

With O1 models, it can excel at tasks that requires overlooking and logical reasoning, while imperfect, it shows to surpass most models in most benchmarks but still outclassed by some LLMs without "reasoning capabilities"
- Answer complex topics that requires logical thinking and prior decision making based on user's intent
- Debug and analyze code and write code
- Answer math questions
- Extract insights of a particular information that requires multi-step understanding

Available model versions:
- `o1-preview`
- `o1-mini`

Input token limit: N/A

Capabilities:  
**Supports file attachments and multimodality:** No \
**Supports tools:** No \
**Hosted at:** OpenRouter

Caching is enabled for these models to substantially save costs \
System instructions are not supported for this model, therefore, you can experience pure O1 models

### Claude 3.5 and Claude 3 models
Claude 3 and 3.5 models are latest iterations of the Anthropic model family. Ranging from intelligence and speed from Claude 3 Haiku to Claude 3.5 Sonnet, it surpasses most LLMs in terms of coding capabilities, creative human-like writing, and can tackle complex questions

Assuming Claude 3 Opus and 3.5 Sonnet used, you can use Claude to tackle questions such as
- Complex coding such as writing and debugging high quality code
- Creative writing
- Tasks that require multi-step planning and understanding
- Advanced vision analysis

Available model versions:
- `claude-3.5-sonnet`
- `claude-3-opus`
- `claude-3-haiku`

Input token limit: 200,000

Capabilities:  
**Supports file attachments and multimodality:** Yes (only images) \
**Supports tools:** No (but natively supported by the model) \
**Hosted at:** OpenRouter

System instructions is the only cached prompt when using these models.

### Mistral
Jakey offers mistral models and its superior for language and coding specific tasks as well of its reasoning capabilities but it remains on-par with other commercial models like GPT-4o and outclassed by Claude 3.5 sonnet
- Gather insights of specific information
- Assist with natural language tasks that involves multilingual capabilities
- Get help with coding and draft code

Available model versions:
- `mistral-large-latest` (Large 2407)
- `codestral-latest` \*

Input token limit: 128,000 (for Large 2407) and 32,000 (for Codestral)

Capabilities:  
**Supports file attachments and multimodality:** No \
**Supports tools:** No (but natively supported by the model)

\*Codestral does not support system instructions by default to optimize context length for code