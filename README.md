# LiteLLM Demo Project

A comprehensive demonstration of LiteLLM capabilities showcasing multi-provider support, streaming, function calling, and cost tracking.

## Features

This demo project showcases:

- **Multi-Provider Support**: Call OpenAI, Anthropic, Google, and 100+ LLM providers using a unified interface
- **Streaming Responses**: Real-time token streaming for better user experience
- **Function Calling/Tools**: Demonstrate tool usage across different providers
- **Cost Tracking**: Automatic tracking of API costs and budget management
- **Model Comparison**: Side-by-side comparison of different models

## Prerequisites

- Python 3.8 or higher
- API keys for the providers you want to use (OpenAI, Anthropic, Google, etc.)

## Installation

1. Clone this repository:
```bash
git clone <your-repo-url>
cd litellm-demo
```

2. Create a virtual environment (recommended):
```bash
python -m venv venv

# On Windows
venv\Scripts\activate

# On macOS/Linux
source venv/bin/activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Set up your environment variables:
```bash
# Copy the example env file
cp .env.example .env

# Edit .env and add your API keys
```

## Configuration

Edit the `.env` file and add your API keys:

```env
OPENAI_API_KEY=your_openai_api_key_here
ANTHROPIC_API_KEY=your_anthropic_api_key_here
GOOGLE_API_KEY=your_google_api_key_here
```

You only need to set API keys for the providers you plan to use.

## Usage

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `litellm_demo.ipynb` and run the cells to explore different LiteLLM features.

## Notebook Contents

The notebook is organized into sections:

1. **Setup**: Import libraries and load environment variables
2. **Multi-Provider Support**: Call different LLM providers using the same interface
3. **Streaming Responses**: Stream tokens in real-time
4. **Function Calling**: Use tools/functions with LLMs
5. **Cost Tracking**: Track API usage and costs
6. **Budget Management**: Set spending limits
7. **Model Comparison**: Compare responses from multiple models

## Supported Providers

LiteLLM supports 100+ LLM providers including:

- OpenAI (GPT-4, GPT-3.5, etc.)
- Anthropic (Claude)
- Google (Gemini)
- Cohere
- Replicate
- Hugging Face
- Azure OpenAI
- AWS Bedrock
- And many more...

See the [full list of supported providers](https://docs.litellm.ai/docs/providers).

## Cost Information

Each provider has different pricing. The notebook includes cost tracking to help you monitor spending. Always check the latest pricing on each provider's website.

## Contributing

Contributions are welcome! Feel free to:

- Open issues for bugs or feature requests
- Submit pull requests with improvements
- Add examples for new LiteLLM features
- Improve documentation

## Resources

- [LiteLLM Documentation](https://docs.litellm.ai/)
- [LiteLLM GitHub](https://github.com/BerriAI/litellm)
- [Supported Models](https://docs.litellm.ai/docs/providers)

## License

MIT License - feel free to use this project for learning and development.

## Troubleshooting

### API Key Errors
If you get authentication errors, double-check that:
- Your `.env` file exists and contains valid API keys
- The environment variables are properly loaded
- Your API keys have sufficient credits/quota

### Module Not Found
If you get import errors, make sure you've installed all dependencies:
```bash
pip install -r requirements.txt
```

### Rate Limits
If you hit rate limits, consider:
- Using different models with higher limits
- Adding delays between requests
- Upgrading your API plan

## Questions?

Open an issue in this repository or check the [LiteLLM documentation](https://docs.litellm.ai/).
