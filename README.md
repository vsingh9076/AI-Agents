# AI Agents

Code for my **AI Agents** series on Medium, which goes from what an agent is to multi-agent systems, memory, agentic RAG and the Model Context Protocol (MCP).

## The series

| Part | Article | Code |
|---|---|---|
| 1 | [Introduction](https://medium.com/@vipra_singh/ai-agents-introduction-part-1-fbec7edb857d) | — |
| 2 | [Build an Agent from Scratch](https://medium.com/@vipra_singh/ai-agents-build-an-agent-from-scratch-part-2-7ae11840c93a) | [build-agent-from-scratch](build-agent-from-scratch) |
| 3 | [Frameworks](https://medium.com/@vipra_singh/ai-agents-frameworks-part-3-ca8ce33c2f35) | — |
| 4 | [Types](https://medium.com/@vipra_singh/ai-agent-types-part-4-a02b91bbabb4) | — |
| 5 | [Workflow vs Agent](https://medium.com/@vipra_singh/ai-agent-workflow-vs-agent-part-5-2026a890a33d) | — |
| 6 | [Architectures](https://medium.com/@vipra_singh/ai-agents-architectures-part-6-538812b1e17d) | — |
| 7 | [Multi-Agent Architectures](https://medium.com/@vipra_singh/ai-agents-multi-agent-architectures-part-7-0f0e185bb083) | — |
| 8 | [Building a Multi-Agent System](https://medium.com/@vipra_singh/ai-agents-building-multi-agent-system-part-8-be15da64b7eb) | — |
| 9 | [Agentic Memory](https://medium.com/@vipra_singh/ai-agents-agentic-memory-part-9-abb3fdbe486c) | — |
| 10 | [Agentic RAG](https://medium.com/@vipra_singh/ai-agents-agentic-rag-part-10-f1f7d6d5c8a9) | — |
| 11 | [Model Context Protocol (MCP)](https://medium.com/@vipra_singh/ai-agents-model-context-protocol-mcp-part-11-832ef8682581) | — |

Code for the other parts will be added here as it's ready, one folder per part.

## Part 2: an agent built from scratch

[`build-agent-from-scratch`](build-agent-from-scratch) is a tool-using agent written in plain Python, with no agent framework. The model reads a description of each tool, decides which one fits the request, and returns its choice as JSON. The agent then calls that tool. It has two tools, a calculator and a string reverser, and answers anything else directly.

By default it runs on a local model through [Ollama](https://ollama.com), so you don't need an API key. It can also use OpenAI models.

### Run it

You need Python 3 and Ollama.

```bash
git clone https://github.com/vsingh9076/AI-Agents.git
cd AI-Agents/build-agent-from-scratch
pip install -r requirements.txt
```

In a second terminal, start Ollama and download the model:

```bash
ollama serve
```

```bash
ollama pull llama3
```

Then start the agent:

```bash
python agent.py
```

Try `Calculate 15 plus 7`, `Reverse hello world` or a general question. Type `exit` to quit.

To use another Ollama model, such as `mistral`, change `model_name` near the bottom of `agent.py`, and set `stop = None` (the default stop token is specific to Llama 3).

To use OpenAI instead, put `OPENAI_API_KEY=your_key` in a `.env` file in the `build-agent-from-scratch` folder. Then set `USE_OPENAI = True` near the bottom of `agent.py`.

The folder's [README](build-agent-from-scratch/README.md) has setup help for Windows and for virtual environments.

## License

[MIT](LICENSE)
