# Cursor IDE - AI Tool-Using Agent

A powerful AI reasoning agent built with Google's Gemini API that can execute shell commands, manipulate files, and perform various tasks through a structured tool-calling system.

## 🌟 Features

- **AI-Powered Tool Execution**: Uses Google's Gemini Flash model to reason about tasks and execute appropriate tools
- **Structured Reasoning Loop**: Implements a think-action-observe-output pattern for systematic problem-solving
- **Multiple Tools Support**:
  - `executeCommand`: Execute shell commands safely
  - `writeFile`: Create and write files with automatic directory creation
  - `getWeatherInfo`: Get weather information for cities
- **Docker Support**: Containerized deployment with Docker
- **Todo App**: Includes a sample todo application built with HTML, CSS, and JavaScript

## 📋 Prerequisites

- Node.js 18 or higher
- npm or yarn
- Google Gemini API key
- Docker (optional, for containerized deployment)

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/SuyashRaghuwanshi/cursor-ide.git
   cd cursor-ide
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```

## 💻 Usage

### Running the Agent

**Development mode (with auto-reload):**
```bash
npm run dev
```

**Production mode:**
```bash
npm start
```

### Using Docker

**Build the Docker image:**
```bash
docker build -t cursor-ide .
```

**Run the container:**
```bash
docker run -e GEMINI_API_KEY=your_api_key cursor-ide
```

### Listing Available Models

To see all available Gemini models:
```bash
node listModel.js
```

## 🏗️ Project Structure

```
cursor-ide/
├── index.js              # Main agent implementation
├── listModel.js          # Utility to list available Gemini models
├── safeCommands.js       # Safe command validation
├── package.json          # Project dependencies
├── Dockerfile            # Docker configuration
├── sandbox.Dockerfile    # Sandbox Docker configuration
├── .dockerignore         # Docker ignore rules
├── .gitignore           # Git ignore rules
├── .env                 # Environment variables (not tracked)
└── todo app/            # Sample todo application
    ├── index.html       # Todo app HTML
    ├── script.js        # Todo app logic
    └── style.css        # Todo app styles
```

## 🔧 How It Works

The agent follows a structured reasoning loop:

1. **Think**: The AI reasons about the task and plans the next action
2. **Action**: Executes a tool (command, file write, etc.)
3. **Observe**: Processes the tool's output
4. **Output**: Returns the final result to the user

### Example Flow

```javascript
// User request
"Create a .txt file named suyash write only one sentence in it"

// AI reasoning steps:
1. Think: "I need to create a file with specific content"
2. Action: writeFile({ path: "suyash.txt", content: "This is a single sentence." })
3. Observe: "File suyash.txt written successfully"
4. Output: "Task completed successfully"
```

## 🛠️ Available Tools

### executeCommand
Executes shell commands with safety checks.

```javascript
{
  "step": "action",
  "tool": "executeCommand",
  "input": "ls -la",
  "content": "List directory contents"
}
```

### writeFile
Creates or overwrites files with automatic directory creation.

```javascript
{
  "step": "action",
  "tool": "writeFile",
  "input": {
    "path": "example.txt",
    "content": "Hello, World!"
  },
  "content": "Create example.txt"
}
```

### getWeatherInfo
Retrieves weather information for a specified city.

```javascript
{
  "step": "action",
  "tool": "getWeatherInfo",
  "input": "New York",
  "content": "Get weather for New York"
}
```

## 📦 Dependencies

- **@google/generative-ai**: ^0.24.1 - Google's Gemini AI SDK
- **dotenv**: ^17.2.3 - Environment variable management
- **node-fetch**: ^3.3.2 - HTTP request library
- **openai**: ^6.7.0 - OpenAI SDK (optional)

## 🔒 Security Features

- Safe command validation through `safeCommands.js`
- Duplicate operation prevention (e.g., mkdir checks)
- Environment variable protection via `.gitignore`
- Docker isolation for sandboxed execution

## 🎯 Use Cases

- **Automated File Management**: Create, modify, and organize files
- **Development Automation**: Execute build commands, run tests
- **Data Processing**: Process and transform data through shell commands
- **AI-Assisted Coding**: Generate and write code files
- **System Administration**: Automate routine system tasks

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the ISC License.

## 🐛 Issues

If you encounter any issues, please report them at:
https://github.com/SuyashRaghuwanshi/cursor-ide/issues

## 🔗 Links

- **Repository**: https://github.com/SuyashRaghuwanshi/cursor-ide
- **Homepage**: https://github.com/SuyashRaghuwanshi/cursor-ide#readme

## 📧 Contact

For questions or support, please open an issue on GitHub.

---

**Note**: This is an experimental AI agent. Always review commands before execution in production environments.
