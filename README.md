# SkyScraper Research Intelligence System

# Overview

A sophisticated AI-powered research platform that automates deep analysis of skyscraper architecture, engineering, and urban impact. Leveraging OpenAI's Agents SDK with specialized AI researchers, web search capabilities, and automated reporting workflows to deliver comprehensive architectural research with minimal human intervention.

# ✨ Core Features

Multi-Agent Research Pipeline

Planner Agent: Strategically plans 5 targeted web searches based on query analysis

Search Agent: Executes web searches and generates concise 2-3 paragraph summaries

Writer Agent: Synthesizes research into 5-10 page detailed markdown reports

Email Agent: Automatically formats and delivers reports via SendGrid integration

Intelligent Query Processing
Category Detection: Automatically classifies queries into specialized domains

Response Tuning: Applies domain-specific templates for focused analysis

Real-time Feedback: Provides research progress updates during processing

Professional Reporting
Markdown Formatting: Structured reports with proper headings and organization

Executive Summaries: 2-3 sentence concise overviews of findings

Follow-up Questions: Suggested topics for deeper research exploration

# 🛠️ Technology Stack
AI & ML
OpenAI Agents SDK: Core multi-agent orchestration

GPT-4o-mini: Primary reasoning and content generation model

Function Tools: Custom tools for email delivery and web integration

Web & Search
WebSearchTool: Integrated web search capabilities

Gradio: Interactive web interface for user interaction

SendGrid: Professional email delivery service

Development
Python 3.8+: Core programming language

Pydantic: Data validation and settings management

dotenv: Environment configuration management

# 🚀 Quick Start
Prerequisites

python>=3.8
openai>=1.0.0
sendgrid>=6.0.0
gradio>=4.0.0
python-dotenv>=1.0.0

Installation

# Clone the repository
git clone https://github.com/yourusername/skyscraper-research-system.git

cd skyscraper-research-system

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env
# Edit .env with your API keys
Environment Configuration

OPENAI_API_KEY=your_openai_api_key_here

SENDGRID_API_KEY=your_sendgrid_api_key_here

Running the Application

python app.py

The system will launch a Gradio web interface accessible at http://localhost:7860

# 🔍 How It Works
Research Pipeline Architecture

User Query → Category Detection → Search Planning → Web Research → 
Report Synthesis → Email Delivery → User Interface
Agent Responsibilities

Planner Agent (planner_agent.py)

Analyzes user query complexity

Generates 5 targeted search queries

Provides reasoning for each search strategy

Search Agent (search_agent.py)

Executes web searches via WebSearchTool

Summarizes results concisely (<300 words)

Filters and prioritizes relevant information

Writer Agent (writer_agent.py)

Synthesizes multiple search summaries

Creates structured 5-10 page reports

Generates follow-up research questions

Email Agent (email_agent.py)

Formats reports as professional HTML emails

Delivers via SendGrid API

Provides delivery confirmation

Response Tuning System - 
The system includes specialized templates for:

Environmental Impact Analysis: Focus on sustainability and carbon footprint

Urban Planning: Zoning laws and urban development considerations

Engineering Breakthroughs: Structural innovations and materials science

General Research: Comprehensive multi-domain analysis

# 📊 Performance Characteristics
Aspect	Performance Metric

Research Depth	5+ targeted searches per query

Report Length	1000+ words, 5-10 pages

Processing Time	Real-time with progress updates

Search Results	Concise 2-3 paragraph summaries

Email Delivery	Professional HTML formatting

# 🎯 Use Cases
Academic Research - 
Comparative analysis of architectural styles

Historical development trends in skyscraper design

Sustainability metrics across building types

Professional Consultation - 
Material selection analysis for specific environments

Regulatory compliance research for new developments

Risk assessment for seismic or high-wind zones

Educational Applications - 
Automated research for architectural students

Case study generation for urban planning courses

Technical documentation for engineering programs

🔧 Configuration Options - 
Customizing Research Parameters

# Modify the number of searches per query
HOW_MANY_SEARCHES = 5  # Current setting in planner_agent.py

# Adjust report length preferences
INSTRUCTIONS = "..."  # Modify in writer_agent.py for different report styles

# Customize email templates
html_body = """..."""  # Template in email_agent.py

Adding New Research Categories

# Extend RESPONSE_TEMPLATES in app.py
RESPONSE_TEMPLATES["new_category"] = {
    "patterns": [r"your.*regex.*patterns"],
    "guidance": "Specific research focus for this category"
}

# 📁 Project Structure
skyscraper-research-system/
├── app.py                    # Main application with Gradio interface
├── research_manager.py       # Orchestrates the multi-agent workflow
├── planner_agent.py          # Search planning logic
├── search_agent.py          # Web search execution
├── writer_agent.py          # Report generation
├── email_agent.py           # Email delivery system
├── requirements.txt         # Python dependencies
├── .env.example             # Environment template
└── README.md               # This document

# 🔒 Security Considerations
API Key Management: All keys stored in environment variables

Email Verification: Uses verified SendGrid sender addresses

Input Sanitization: Query processing includes basic validation

Rate Limiting: Built-in controls for API usage

# 🤝 Contributing
We welcome contributions in several areas:

Areas for Enhancement
Additional Data Sources: Integration with architectural databases

Visual Reporting: Charts and graphs in research outputs

Multilingual Support: Research in multiple languages

Export Formats: Additional report formats (PDF, DOCX)

Development Process
Fork the repository

Create a feature branch

Submit a pull request with detailed description

Ensure all tests pass

# 🙏 Acknowledgments
OpenAI for the Agents SDK and GPT models

SendGrid for reliable email delivery infrastructure

Gradio for the intuitive web interface framework

Architectural Research Community for domain expertise inspiration

Built by architects, for architects. Powered by AI.

Transforming architectural research through intelligent automation.