# AI Agent with Tool Selection

An intelligent AI assistant that can perform calculations, reverse strings, and answer general questions using either Ollama (for local LLMs) or OpenAI models. The agent automatically selects the appropriate tool based on user queries.

## Features

- 🧮 **Basic Calculator**: 
  - Performs arithmetic operations (add, subtract, multiply, divide)
  - Handles decimal numbers
  - Error handling for division by zero
  - Supports alternative operation words (plus/add, minus/subtract, etc.)

- 🔄 **String Reversal**: 
  - Reverses any given string
  - Input validation
  - Clean output formatting

- 💬 **General Q&A**: 
  - Handles general questions with direct responses
  - Provides informative responses about capabilities
  - Friendly conversational interface

- 🔄 **Model Flexibility**: 
  - Local LLM support via Ollama (llama3, mistral, etc.)
  - Cloud-based support via OpenAI models
  - Temperature and stop token configuration

## Prerequisites

### 1. Python Environment Setup

#### Windows:
1. Download Python from [python.org](https://www.python.org/downloads/)
2. During installation:
   - ✅ Check "Add Python to PATH"
   - Click "Install Now"
3. Verify installation:
   ```bash
   python --version
   pip --version
   ```

#### macOS/Linux:
Python usually comes pre-installed. If not:
```bash
# macOS (using Homebrew)
brew install python

# Ubuntu/Debian
sudo apt-get update
sudo apt-get install python3 python3-pip
```

### 2. Ollama Setup (for Local LLMs)

#### Installation:

```bash
# macOS/Linux
curl https://ollama.ai/install.sh | sh

# Windows (WSL2 required)
# 1. Install WSL2 first:
wsl --install

# 2. Then install Ollama:
curl https://ollama.ai/install.sh | sh

# 3. Or download Windows native version (beta) from:
# https://ollama.ai/download/windows
```

#### Pull and Run Models:
```bash
# Start Ollama server
ollama serve

# Pull the llama3 model
ollama pull llama3

# Verify installation
ollama list
```

### 3. OpenAI Setup (Optional)
If you want to use OpenAI models:

1. Create an account at [OpenAI](https://platform.openai.com/)
2. Get your API key
3. Create a `.env` file in this folder (`build-agent-from-scratch`):
   ```
   OPENAI_API_KEY=your_api_key_here
   ```

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/ai-agent-tools.git
   cd ai-agent-tools
   ```

2. Set up a virtual environment:
   ```bash
   # Create virtual environment
   python -m venv venv

   # Activate virtual environment
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate

   # Verify activation - should show virtual environment path
   which python  # on macOS/Linux
   where python  # on Windows
   ```

3. Install dependencies:
   ```bash
   # Install from requirements.txt
   pip install -r requirements.txt
   ```

4. Verify installation:
   ```bash
   # Check installed packages
   pip list

   # Expected output should show:
   certifi==2025.1.31
   charset-normalizer==3.4.1
   idna==3.10
   python-dotenv==1.0.1
   requests==2.32.3
   termcolor==2.5.0
   urllib3==2.3.0
   ```

Note: 
- Always activate the virtual environment before running the project
- To deactivate the virtual environment when done:
  ```bash
  deactivate
  ```

## Virtual Environment Management

### Creating a New Environment
```bash
# Remove existing environment if needed
rm -rf venv  # on macOS/Linux
rmdir /s /q venv  # on Windows

# Create fresh environment
python -m venv venv
```

### Common Virtual Environment Commands
```bash
# List installed packages
pip list

# Export requirements
pip freeze > requirements.txt

# Update pip
python -m pip install --upgrade pip

# Install specific package version
pip install package_name==version
```

## Development Setup (Optional)

1. Manual package installation:
   ```bash
   # Core packages
   pip install python-dotenv==1.0.1
   pip install requests==2.32.3
   pip install termcolor==2.5.0

   # Dependencies will be installed automatically:
   # - certifi
   # - charset-normalizer
   # - idna
   # - urllib3
   ```

2. Generate requirements.txt:
   ```bash
   # Using pip freeze (captures all dependencies)
   pip freeze > requirements.txt

   # Or using pipreqs (only project imports)
   pip install pipreqs
   pipreqs . --force
   ```

### Troubleshooting Virtual Environment

1. **Environment not activating:**
   ```bash
   # Check Python version
   python --version
   
   # Recreate environment with specific Python
   python3.8 -m venv venv
   ```

2. **Package installation issues:**
   ```bash
   # Upgrade pip
   python -m pip install --upgrade pip
   
   # Install with verbose output
   pip install -r requirements.txt -v
   ```

3. **Path issues:**
   ```bash
   # Show environment Python
   which python  # macOS/Linux
   where python  # Windows
   
   # Show installed packages location
   pip show requests
   ```

## Usage

### Example Queries:

1. **Calculator Operations:**
   ```
   Ask me anything: Calculate 15 plus 7
   Ask me anything: What is 100 divided by 5?
   Ask me anything: Multiply 23 and 4
   ```

2. **String Reversal:**
   ```
   Ask me anything: Reverse the word 'hello world'
   Ask me anything: What is the reverse of Python?
   Ask me anything: Reverse this: Programming
   ```

3. **General Questions:**
   ```
   Ask me anything: Who are you?
   Ask me anything: What can you help me with?
   Ask me anything: How are you today?
   ```

### Running with Different Models:

The agent uses Ollama by default. Near the bottom of `agent.py`:

- **Ollama (local LLM):** keep `USE_OPENAI = False`. Change `model_name` to use another model, such as `"mistral"`, and set `stop = None` for models outside the Llama 3 family.
- **OpenAI:** add `OPENAI_API_KEY` to your `.env` file and set `USE_OPENAI = True`. It uses `gpt-4o-mini`; change `model_name` for another model, such as `"gpt-4o"`.

## Troubleshooting

1. **Ollama Connection Issues:**
   - Ensure Ollama server is running: `ollama serve`
   - Check available models: `ollama list`
   - Verify port 11434 is available and not blocked
   - Check Ollama logs: `journalctl -u ollama`

2. **Python Path Issues:**
   - Verify Python installation: `python --version`
   - Check PATH environment variable
   - Try using `python3` instead of `python` on Unix systems

3. **OpenAI Authentication:**
   - Verify API key in `.env` file
   - Check environment variable loading
   - Verify API key has sufficient credits

4. **Common Issues:**
   - "Connection refused" - Make sure Ollama server is running
   - "Model not found" - Run `ollama pull <model_name>` first
   - "ImportError" - Check all required packages are installed

## Version Compatibility

- Python: 3.8 or higher
- Ollama: Latest version recommended
- OpenAI API: Latest version
- Operating Systems: Windows 10/11, macOS, Linux

## Contributing

Contributions are welcome! Please feel free to submit issues, fork the repository, and create pull requests.

## License

[Your chosen license]

## References

- [Ollama Official Documentation](https://ollama.ai/)
- [OpenAI API Documentation](https://platform.openai.com/docs)
- [Python Installation Guide](https://www.python.org/downloads/)
