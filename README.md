# 🚀 OpenRouter Workshop Guide

> A beginner-friendly guide to getting started with OpenRouter API

Welcome to the OpenRouter workshop! This guide will help you understand and use OpenRouter's powerful API to integrate multiple AI models into your applications. 🎯

## 📋 Table of Contents

- [What is OpenRouter?](#-what-is-openrouter)
- [Prerequisites](#-prerequisites)
- [Quick Start](#-quick-start)
- [Sample Code](#-sample-code)
- [Hands-on Exercises](#-hands-on-exercises)
- [Tips & Tricks](#-tips--tricks)
- [Next Steps](#-next-steps)
- [Resources](#-resources)
- [Contributing](#-contributing)
- [License](#-license)

## 🤖 What is OpenRouter?

OpenRouter is a unified API that gives you access to multiple AI models from different providers through a single interface. Think of it as a "one-stop shop" for AI models! 🛍️

**Key Benefits:**
- 🔄 **Unified Interface**: One API for multiple models
- 💰 **Cost-Effective**: Compare prices across providers
- ⚡ **Easy Integration**: Simple REST API calls
- 🎯 **Model Flexibility**: Switch between models easily

## 📋 Prerequisites

Before diving in, make sure you have:

- ✅ **Basic programming knowledge** (Python or JavaScript recommended)
- ✅ **API key** from [OpenRouter](https://openrouter.ai/)
- ✅ **Code editor** (VS Code, PyCharm, etc.)
- ✅ **Terminal/Command Prompt** access
- ✅ **Internet connection** for API calls

**Optional but helpful:**
- 📚 Basic understanding of REST APIs
- 🐍 Python 3.7+ or Node.js 14+
- 📦 Package manager (pip, npm, yarn)

## 🚀 Quick Start

1. **Get your API key** from [OpenRouter Dashboard](https://openrouter.ai/keys)
2. **Clone this repository**:
   ```bash
   git clone https://github.com/geomathewjoseph/openrouter-workshop.git
   cd openrouter-workshop
   ```
3. **Install dependencies**:
   ```bash
   # For Python
   pip install -r requirements.txt
   
   # For Node.js
   npm install
   ```
4. **Set up your API key**:
   ```bash
   # Create .env file
   echo "OPENROUTER_API_KEY=your_api_key_here" > .env
   ```

## 💻 Sample Code

### Python Example
```python
import requests
import os
from dotenv import load_dotenv

load_dotenv()

def chat_with_openrouter(message):
    response = requests.post(
        "https://openrouter.ai/api/v1/chat/completions",
        headers={
            "Authorization": f"Bearer {os.getenv('OPENROUTER_API_KEY')}",
            "Content-Type": "application/json"
        },
        json={
            "model": "openai/gpt-3.5-turbo",
            "messages": [{"role": "user", "content": message}]
        }
    )
    return response.json()

# Usage
result = chat_with_openrouter("Hello, OpenRouter!")
print(result['choices'][0]['message']['content'])
```

### JavaScript Example
```javascript
const axios = require('axios');
require('dotenv').config();

async function chatWithOpenRouter(message) {
    try {
        const response = await axios.post(
            'https://openrouter.ai/api/v1/chat/completions',
            {
                model: 'openai/gpt-3.5-turbo',
                messages: [{ role: 'user', content: message }]
            },
            {
                headers: {
                    'Authorization': `Bearer ${process.env.OPENROUTER_API_KEY}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        return response.data;
    } catch (error) {
        console.error('Error:', error.response?.data || error.message);
    }
}

// Usage
chatWithOpenRouter("Hello, OpenRouter!")
    .then(result => console.log(result.choices[0].message.content));
```

**📁 See complete examples:**
- [`examples/python_basic.py`](examples/python_basic.py)
- [`examples/javascript_basic.js`](examples/javascript_basic.js)

## 🎯 Hands-on Exercises

### Exercise 1: Your First API Call (5 minutes)
**Goal**: Make your first successful API call to OpenRouter

**Steps**:
1. Open [`exercises/exercise_1.py`](exercises/exercise_1.py)
2. Add your API key to the `.env` file
3. Run the script and see the response
4. Modify the message and run again

**Expected Output**: A response from the AI model

### Exercise 2: Model Comparison (10 minutes)
**Goal**: Compare responses from different AI models

**Steps**:
1. Open [`exercises/exercise_2.py`](exercises/exercise_2.py)
2. Run the script to see responses from different models
3. Notice the differences in response style and quality
4. Try adding your own prompt

**Expected Output**: Side-by-side comparison of model responses

### Exercise 3: Custom Chat Application (15 minutes)
**Goal**: Build a simple interactive chat application

**Steps**:
1. Open [`exercises/exercise_3.py`](exercises/exercise_3.py)
2. Run the script to start an interactive chat
3. Have a conversation with the AI
4. Try different models by changing the model parameter

**Expected Output**: An interactive chat interface in your terminal

## 💡 Tips & Tricks

### 🔑 API Key Management
- **Never commit your API key** to version control
- Use environment variables or `.env` files
- Consider using different keys for development and production

### 🎯 Model Selection
- **GPT-3.5-turbo**: Good balance of speed and quality
- **GPT-4**: Higher quality but slower and more expensive
- **Claude**: Great for creative writing and analysis
- **Llama**: Open-source alternative with good performance

### ⚡ Performance Optimization
- **Batch requests** when possible
- **Cache responses** for repeated queries
- **Set appropriate timeouts** for your use case
- **Monitor your usage** to avoid unexpected costs

### 🛠️ Error Handling
- Always check for API errors
- Implement retry logic for transient failures
- Log errors for debugging
- Handle rate limits gracefully

## 🎯 Next Steps

Ready to take your OpenRouter skills further? Here's what you can explore:

### 🚀 Advanced Features
- **Streaming responses** for real-time chat
- **Function calling** for tool integration
- **Fine-tuning** custom models
- **Multi-modal inputs** (text + images)

### 🏗️ Project Ideas
- **Chatbot application** with custom personality
- **Content generation tool** for blogs/social media
- **Code assistant** for your development workflow
- **Language learning app** with AI tutor

### 📚 Learning Resources
- [OpenRouter Documentation](https://openrouter.ai/docs)
- [API Reference](https://openrouter.ai/docs/api)
- [Model Comparison](https://openrouter.ai/models)
- [Community Discord](https://discord.gg/openrouter)

## 📚 Resources

### 📖 Official Documentation
- [OpenRouter Docs](https://openrouter.ai/docs) - Complete API documentation
- [API Reference](https://openrouter.ai/docs/api) - Detailed endpoint information
- [Model List](https://openrouter.ai/models) - Available models and pricing

### 🎓 Tutorials & Guides
- [Getting Started Guide](https://openrouter.ai/docs/quickstart) - Official quickstart
- [Best Practices](https://openrouter.ai/docs/best-practices) - Production tips
- [Rate Limits](https://openrouter.ai/docs/rate-limits) - Understanding limits

### 🛠️ Tools & Libraries
- [OpenRouter Python SDK](https://github.com/openrouter-ai/openrouter-python) - Official Python library
- [OpenRouter JavaScript SDK](https://github.com/openrouter-ai/openrouter-js) - Official JavaScript library
- [Postman Collection](https://openrouter.ai/docs/postman) - API testing

### 💬 Community
- [Discord Server](https://discord.gg/openrouter) - Get help and share projects
- [GitHub Discussions](https://github.com/openrouter-ai/openrouter/discussions) - Technical discussions
- [Twitter](https://twitter.com/openrouter_ai) - Latest updates and announcements

## 🤝 Contributing

We welcome contributions to make this workshop guide even better! Here's how you can help:

### 🐛 Reporting Issues
- Found a bug or error? [Open an issue](https://github.com/your-username/openrouter-workshop/issues)
- Include steps to reproduce and expected vs actual behavior

### 💡 Suggesting Improvements
- Have ideas for new exercises or examples?
- Want to improve existing content?
- [Start a discussion](https://github.com/geomathewjoseph/openrouter-workshop/discussions)

### 🔧 Making Changes
1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Make your changes** and test them
4. **Commit your changes**: `git commit -m 'Add amazing feature'`
5. **Push to the branch**: `git push origin feature/amazing-feature`
6. **Open a Pull Request**

### 📝 Content Guidelines
- Keep explanations beginner-friendly
- Use clear, concise language
- Include practical examples
- Test all code snippets
- Follow the existing emoji and formatting style

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

**MIT License Summary:**
- ✅ Commercial use allowed
- ✅ Modification allowed
- ✅ Distribution allowed
- ✅ Private use allowed
- ❌ No warranty provided
- ❌ No liability assumed

---

## 🎉 Thank You!

Thanks for participating in the OpenRouter workshop! We hope this guide helps you build amazing AI-powered applications.

**Happy coding!** 🚀✨

---

*Made with ❤️ for the OpenRouter community*


