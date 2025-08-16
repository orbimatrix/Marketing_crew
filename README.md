# Marketing Crew - AI-Powered Marketing Automation

[![Python 3.12+](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/downloads/)
[![CrewAI](https://img.shields.io/badge/CrewAI-0.159.0+-green.svg)](https://github.com/joaomdmoura/crewAI)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 🚀 Overview

Marketing Crew is an AI-powered marketing automation platform built with CrewAI that creates a virtual marketing team to handle comprehensive marketing tasks. The system uses specialized AI agents to conduct market research, develop strategies, create content, and optimize for SEO - all automatically.

## ✨ Features

### 🤖 AI Agents
- **Head of Marketing**: Leads strategy development and market research
- **Content Creator (Social Media)**: Creates engaging social media content and reels
- **Content Writer (Blogs)**: Writes compelling blog posts and articles
- **SEO Specialist**: Optimizes content for search engines

### 📋 Core Capabilities
- **Market Research**: Comprehensive industry analysis and competitor research
- **Strategy Development**: Data-driven marketing strategies and planning
- **Content Creation**: Social media posts, blog drafts, and video scripts
- **Content Calendar**: Organized content planning and scheduling
- **SEO Optimization**: Search engine optimization for all content
- **Multi-Platform Support**: LinkedIn, Twitter, Instagram, and blog content

### 🛠️ Tools Integration
- **SerperDev**: Web search capabilities
- **Web Scraping**: Competitor and market data collection
- **File Management**: Automated content storage and organization
- **LLM Integration**: Gemini 2.0 Flash for intelligent content generation

## 🏗️ Architecture

```
marketing/
├── market_crew/
│   ├── crew.py              # Main crew orchestration
│   ├── config/
│   │   ├── agents.yaml      # Agent configurations
│   │   └── tasks.yaml       # Task definitions
│   └── resources/
│       └── drafts/          # Generated content storage
├── pyproject.toml           # Project dependencies
└── README.md               # This file
```

## 🚀 Quick Start

### Prerequisites
- Python 3.12 or higher
- UV package manager (recommended) or pip
- Gemini API key (for Google AI)

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd marketing
   ```

2. **Install dependencies**
   ```bash
   # Using UV (recommended)
   uv sync
   
   # Or using pip
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   ```bash
   # Create .env file
   echo "GOOGLE_API_KEY=your_gemini_api_key_here" > .env
   ```

4. **Run the marketing crew**
   ```bash
   python market_crew/crew.py
   ```

## 📖 Usage

### Basic Usage

The Marketing Crew automatically executes a complete marketing workflow:

1. **Market Research** → Analyzes industry trends and competitors
2. **Strategy Development** → Creates comprehensive marketing plans
3. **Content Planning** → Develops content calendars and schedules
4. **Content Creation** → Generates social media posts, blogs, and video scripts
5. **SEO Optimization** → Optimizes all content for search engines

### Customization

Modify the input parameters in `crew.py`:

```python
inputs = {
    "product_name": "Your Product Name",
    "target_audience": "Your Target Audience",
    "product_description": "Your Product Description",
    "budget": "Your Budget",
    "current_date": datetime.now().strftime("%Y-%m-%d"),
}
```

### Output Structure

Generated content is automatically organized in the `resources/drafts/` directory:

- `marketing_strategy.md` - Comprehensive marketing strategy
- `content_calendar.md` - Weekly content planning
- `posts/` - Social media post drafts
- `blogs/` - Blog post drafts
- `reels/` - Video script drafts

## 🔧 Configuration

### Agents Configuration (`config/agents.yaml`)

Each agent has customizable:
- **Role**: Specific responsibilities
- **Goal**: Primary objectives
- **Backstory**: Context and expertise level

### Tasks Configuration (`config/tasks.yaml`)

Tasks define:
- **Description**: What the task accomplishes
- **Expected Output**: Required deliverables and format
- **Agent Assignment**: Which agent handles each task

## 🧪 Example Output

The system generates comprehensive marketing materials including:

- **Market Research Reports**: Industry analysis and insights
- **Marketing Strategies**: Budget allocation and channel recommendations
- **Content Calendars**: Weekly content schedules
- **Social Media Posts**: Platform-optimized content
- **Blog Drafts**: SEO-ready articles
- **Video Scripts**: Engaging reel content

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with [CrewAI](https://github.com/joaomdmoura/crewAI)
- Powered by Google Gemini AI
- Integrated with CrewAI Tools for enhanced functionality

## 📞 Support

For support and questions:
- Create an issue in the repository
- Check the [Wiki](WIKI.md) for detailed documentation
- Review the [Configuration Guide](docs/CONFIGURATION.md)

---

**Made with ❤️ by Saqib**
