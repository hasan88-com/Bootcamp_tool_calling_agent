# Bootcamp_tool_calling_agent
A sophisticated AI-powered financial application featuring an intelligent agentic controller that orchestrates multiple specialized tools for comprehensive financial analysis, calculations, and insights.
🌟 Features
Core Capabilities

🧠 Agentic Controller: Intelligent query routing and multi-tool orchestration
🔍 Web Search Integration: Real-time market data and financial news
🧮 Advanced Calculators: Compound interest, loan payments, investment returns
📊 Portfolio Management: Track, analyze, and optimize investment portfolios
📈 Market Analysis: Real-time market trends and sector performance
📄 Document Analysis: RAG-based analysis of financial documents
💬 AI Chat Assistant: Natural language interface for all financial queries

Technical Features

Multi-Tool Orchestration: Automatically selects and combines appropriate tools
Performance Benchmarking: LAMA and GSM8k evaluation frameworks
Scalable Architecture: Modular design for easy tool addition
Beautiful UI: Modern Streamlit interface with real-time visualizations

🚀 Quick Start
Prerequisites

Python 3.8 or higher
Google Colab account (for cloud execution) or local Python environment
API Keys:

GROQ API Key (for LLM)
HuggingFace Token (for embeddings)



Installation in Google Colab

Open a new Google Colab notebook
Install dependencies (run in first cell):

bash!pip install streamlit langchain langchain-groq chromadb sentence-transformers
!pip install beautifulsoup4 requests pandas numpy matplotlib plotly
!pip install pypdf python-docx tiktoken faiss-cpu pyngrok streamlit-option-menu

Set up API keys:

pythonimport os
os.environ["GROQ_API_KEY"] = "your_groq_api_key_here"
os.environ["HF_TOKEN"] = "your_huggingface_token_here"

Copy the main application code into a cell and run it
Save the Streamlit app:

python# Save the streamlit_app.py file
with open('streamlit_app.py', 'w') as f:
    f.write('''[PASTE STREAMLIT APP CODE HERE]''')

Launch the application:

pythonfrom pyngrok import ngrok
import subprocess

# Start Streamlit in background
!streamlit run streamlit_app.py &>/dev/null&

# Create public URL
public_url = ngrok.connect(8501)
print(f"Your app is live at: {public_url}")
Local Installation

Clone or download the repository
Create a virtual environment:

bashpython -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

Install dependencies:

bashpip install -r requirements.txt

Set environment variables:

bashexport GROQ_API_KEY="your_groq_api_key_here"
export HF_TOKEN="your_huggingface_token_here"

Run the application:

bashstreamlit run streamlit_app.py
🤖 AI-Powered Finance Agent with Agentic Controller
Show Image
Show Image
Show Image
Show Image
A sophisticated AI-powered financial application featuring an intelligent agentic controller that orchestrates multiple specialized tools for comprehensive financial analysis, calculations, and insights.
🌟 Features
Core Capabilities

🧠 Agentic Controller: Intelligent query routing and multi-tool orchestration
🔍 Web Search Integration: Real-time market data and financial news
🧮 Advanced Calculators: Compound interest, loan payments, investment returns
📊 Portfolio Management: Track, analyze, and optimize investment portfolios
📈 Market Analysis: Real-time market trends and sector performance
📄 Document Analysis: RAG-based analysis of financial documents
💬 AI Chat Assistant: Natural language interface for all financial queries

Technical Features

Multi-Tool Orchestration: Automatically selects and combines appropriate tools
Performance Benchmarking: LAMA and GSM8k evaluation frameworks
Scalable Architecture: Modular design for easy tool addition
Beautiful UI: Modern Streamlit interface with real-time visualizations

🚀 Quick Start
Prerequisites

Python 3.8 or higher
Google Colab account (for cloud execution) or local Python environment
API Keys:

GROQ API Key (for LLM)
HuggingFace Token (for embeddings)



Installation in Google Colab

Open a new Google Colab notebook
Install dependencies (run in first cell):

bash!pip install streamlit langchain langchain-groq chromadb sentence-transformers
!pip install beautifulsoup4 requests pandas numpy matplotlib plotly
!pip install pypdf python-docx tiktoken faiss-cpu pyngrok streamlit-option-menu

Set up API keys:

pythonimport os
os.environ["GROQ_API_KEY"] = "your_groq_api_key_here"
os.environ["HF_TOKEN"] = "your_huggingface_token_here"

Copy the main application code into a cell and run it
Save the Streamlit app:

python# Save the streamlit_app.py file
with open('streamlit_app.py', 'w') as f:
    f.write('''[PASTE STREAMLIT APP CODE HERE]''')

Launch the application:

pythonfrom pyngrok import ngrok
import subprocess

# Start Streamlit in background
!streamlit run streamlit_app.py &>/dev/null&

# Create public URL
public_url = ngrok.connect(8501)
print(f"Your app is live at: {public_url}")
Local Installation

Clone or download the repository
Create a virtual environment:

bashpython -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

Install dependencies:

bashpip install -r requirements.txt

Set environment variables:

bashexport GROQ_API_KEY="your_groq_api_key_here"
export HF_TOKEN="your_huggingface_token_here"

Run the application:

bashstreamlit run streamlit_app.py
📁 Project Structure
ai-finance-agent/
│
├── streamlit_app.py          # Main Streamlit application
├── agent_controller.py       # Agentic controller implementation
├── tools/
│   ├── web_search.py         # Web search tool
│   ├── calculator.py         # Financial calculator tool
│   ├── math_solver.py        # Math problem solver
│   ├── document_qa.py        # Document analysis tool
│   └── finance_analyzer.py   # Finance-specific analysis
├── evaluation/
│   ├── lama_benchmark.py     # LAMA evaluation
│   └── gsm8k_benchmark.py    # GSM8k evaluation
├── requirements.txt          # Python dependencies
└── README.md                 # This file
🔧 Configuration
Supported LLM Models
The application supports the following Groq models:

llama3-70b-8192 (Recommended - Best performance)
llama3-8b-8192 (Faster, lighter option)
mixtral-8x7b-32768 (Good for longer contexts)
gemma2-9b-it (Alternative option)

Environment Variables
bash# Required
GROQ_API_KEY=your_groq_api_key
HF_TOKEN=your_huggingface_token

# Optional
STREAMLIT_THEME=dark
MAX_TOKENS=2048
TEMPERATURE=0.3
💡 Usage Examples
Simple Queries
"What's the current price of AAPL?"
"Calculate compound interest on $10,000 at 5% for 10 years"
"What's the latest Fed interest rate?"
Complex Multi-Tool Queries
"Analyze my portfolio of AAPL, GOOGL, and MSFT stocks and suggest improvements"
"Calculate my retirement savings if I invest $500 monthly for 30 years at 7% annual return"
"Compare mortgage options: $300k at 4.5% for 30 years vs $300k at 5% for 15 years"
Document Analysis
"Upload financial report and extract key metrics"
"Analyze this earnings report for potential risks"
"Summarize the main points from this investment prospectus"
🛠️ Tools and Capabilities
1. Web Search Tool

Real-time market data retrieval
Financial news aggregation
Company information lookup
No API key required (uses DuckDuckGo HTML)

2. Calculator Tool

Compound interest calculations
Loan payment schedules
Investment return projections
Risk-adjusted returns

3. Math Solver

Word problem solving (GSM8k-style)
Financial scenario modeling
Statistical calculations
Percentage and ratio computations

4. Document QA Tool

PDF, DOCX, TXT file support
RAG-based information retrieval
Key metric extraction
Semantic search capabilities

5. Finance Analyzer

Stock performance analysis
Portfolio optimization
Risk assessment
Market trend analysis

📊 Performance Benchmarks
Evaluation Metrics

LAMA Benchmark: Tests factual accuracy (Target: >90%)
GSM8k Benchmark: Tests mathematical reasoning (Target: >85%)
Response Time: Average query response <3 seconds
Tool Selection Accuracy: >95% correct tool routing

Running Benchmarks
pythonfrom evaluation import EvaluationFramework

evaluator = EvaluationFramework(agent)
lama_results = evaluator.evaluate_factual_accuracy(test_cases)
gsm8k_results = evaluator.evaluate_math_reasoning(math_cases)

print(f"LAMA Accuracy: {lama_results['accuracy']:.2%}")
print(f"GSM8k Accuracy: {gsm8k_results['accuracy']:.2%}")
🎨 Customization
Adding New Tools

Create a new tool class:

pythonclass CustomTool:
    def __init__(self, llm):
        self.llm = llm
    
    def execute(self, query: str) -> Dict[str, Any]:
        # Tool implementation
        return result

Register the tool:

pythontools["custom_tool"] = CustomTool(llm)

Update the controller prompt to include the new tool

Modifying the UI
Edit streamlit_app.py to:

Add new visualization components
Customize color schemes
Add new calculator types
Modify layout and navigation

🐛 Troubleshooting
Common Issues and Solutions

Model Deprecation Error

Solution: Update to supported models (llama3-70b-8192)


Rate Limit Errors

Solution: Implement retry logic with exponential backoff
Alternative: Use multiple API keys or different models


Memory Issues in Colab

Solution: Use batch processing for large documents
Clear cache regularly: torch.cuda.empty_cache()


Streamlit Connection Issues

Try alternative tunneling: localtunnel or gradio
Check firewall settings


API Key Invalid

Verify key format and validity
Check API usage limits



📈 Roadmap

 Integration with real-time financial APIs (Yahoo Finance, Alpha Vantage)
 Advanced portfolio optimization algorithms
 Multi-language support
 Mobile-responsive design
 Backtesting capabilities
 Automated trading strategies
 Blockchain/crypto analysis tools
 Export reports to PDF/Excel
 Collaborative features for teams
 Advanced risk modeling (VaR, Monte Carlo)

🤝 Contributing
Contributions are welcome! Please follow these steps:

Fork the repository
Create a feature branch (git checkout -b feature/AmazingFeature)
Commit your changes (git commit -m 'Add some AmazingFeature')
Push to the branch (git push origin feature/AmazingFeature)
Open a Pull Request

📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
🙏 Acknowledgments

LangChain for the orchestration framework
Groq for fast LLM inference
Streamlit for the amazing UI framework
HuggingFace for embeddings and model
