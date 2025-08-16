# Marketing Crew - Quick Start Guide

Get up and running with Marketing Crew in under 10 minutes! This guide will walk you through the essential setup steps.

## ⚡ Quick Setup (5 minutes)

### 1. Prerequisites Check
- ✅ Python 3.12+ installed
- ✅ Git installed
- ✅ Google AI API key (get one [here](https://aistudio.google.com/app/apikey))

### 2. Clone & Setup
```bash
# Clone the repository
git clone <your-repo-url>
cd marketing

# Install dependencies
uv sync
# OR: pip install -r requirements.txt

# Set up environment
echo "GOOGLE_API_KEY=your_actual_api_key_here" > .env
```

### 3. Run Your First Campaign
```bash
# Edit the inputs in market_crew/crew.py
python market_crew/crew.py
```

## 🚀 Detailed Setup

### Step 1: Environment Setup

#### Install Python Dependencies
```bash
# Using UV (recommended)
uv sync

# Using pip
pip install -r requirements.txt
```

#### Configure API Keys
```bash
# Create .env file
cp .env.example .env

# Edit .env with your actual API key
GOOGLE_API_KEY=your_gemini_api_key_here
```

### Step 2: Customize Your Campaign

#### Edit Input Parameters
Open `market_crew/crew.py` and modify the inputs:

```python
inputs = {
    "product_name": "Your Amazing Product",
    "target_audience": "Your Target Customers",
    "product_description": "What your product does and why it's great",
    "budget": "Your Marketing Budget",
    "current_date": datetime.now().strftime("%Y-%m-%d"),
}
```

#### Example Inputs

**SaaS Product Launch**:
```python
inputs = {
    "product_name": "AI-Powered Analytics Dashboard",
    "target_audience": "Data Analysts, Product Managers, Business Intelligence Teams",
    "product_description": "Real-time analytics dashboard with AI-driven insights and automated reporting",
    "budget": "$50,000",
    "current_date": datetime.now().strftime("%Y-%m-%d"),
}
```

**E-commerce Campaign**:
```python
inputs = {
    "product_name": "Eco-Friendly Home Products",
    "target_audience": "Environmentally conscious homeowners, ages 25-45",
    "product_description": "Sustainable home products that reduce environmental impact",
    "budget": "$25,000",
    "current_date": datetime.now().strftime("%Y-%m-%d"),
}
```

### Step 3: Run the Marketing Crew

#### Basic Execution
```bash
python market_crew/crew.py
```

#### Monitor Progress
The system will show:
- ✅ Task execution progress
- 📊 Agent collaboration
- 📁 Generated content locations
- ⏱️ Execution time

## 📁 What You'll Get

After running, check the `resources/drafts/` folder for:

```
resources/drafts/
├── marketing_strategy.md          # Your marketing strategy
├── content_calendar.md            # Weekly content plan
├── market_research_report.md      # Market analysis
├── posts/                         # Social media content
│   ├── linkedin_post_1.md
│   ├── twitter_post_1.md
│   └── instagram_post_1.md
├── blogs/                         # Blog post drafts
│   ├── blog_post_1.md
│   └── blog_post_2.md
└── reels/                         # Video scripts
    ├── reel_script_1.md
    └── reel_script_2.md
```

## 🔧 Customization Options

### Modify Agent Behavior
Edit `config/agents.yaml`:

```yaml
head_of_marketing:
  role: "Your custom role description"
  goal: "Your specific goals"
  backstory: "Your agent's background and expertise"
```

### Adjust Task Parameters
Edit `config/tasks.yaml`:

```yaml
market_research:
  description: >
    Your custom research requirements
  expected_output: >
    Your desired output format and structure
```

### Change AI Model
Edit `market_crew/crew.py`:

```python
llm = LLM(
    model="gemini/gemini-2.0-flash",  # Change model here
    temperature=0.7,                   # Adjust creativity (0.0-1.0)
)
```

## 🚨 Troubleshooting

### Common Issues & Solutions

#### 1. "Module not found" Error
```bash
# Solution: Install dependencies
uv sync
# OR
pip install -r requirements.txt
```

#### 2. "Invalid API key" Error
```bash
# Solution: Check your .env file
cat .env
# Should show: GOOGLE_API_KEY=your_actual_key_here
```

#### 3. "Permission denied" Error
```bash
# Solution: Check file permissions
chmod 755 market_crew/
chmod 644 market_crew/config/*.yaml
```

#### 4. Slow Execution
```python
# Solution: Reduce rate limiting in crew.py
max_rpm=5  # Increase from 3 to 5
```

### Debug Mode
Enable verbose logging:

```python
crew = Crew(
    agents=self.agents,
    tasks=self.tasks,
    process=Process.sequential,
    verbose=True,  # Enable debug output
    planning=True,
)
```

## 📊 Performance Tips

### Optimize for Speed
```python
# Use faster model
llm = LLM(model="gemini/gemini-2.0-flash")

# Increase rate limits
max_rpm=5
max_iter=30
```

### Optimize for Quality
```python
# Use higher quality model
llm = LLM(model="gemini/gemini-1.5-pro")

# More conservative settings
max_rpm=2
max_iter=50
```

## 🔄 Running Multiple Campaigns

### Campaign 1: Product Launch
```python
inputs_launch = {
    "product_name": "Product Launch Campaign",
    "target_audience": "Early adopters and industry professionals",
    "product_description": "Innovative product description",
    "budget": "$100,000",
    "current_date": datetime.now().strftime("%Y-%m-%d"),
}
```

### Campaign 2: Content Marketing
```python
inputs_content = {
    "product_name": "Content Marketing Campaign",
    "target_audience": "Industry professionals seeking knowledge",
    "product_description": "Educational content and thought leadership",
    "budget": "$30,000",
    "current_date": datetime.now().strftime("%Y-%m-%d"),
}
```

### Campaign 3: Seasonal Promotion
```python
inputs_seasonal = {
    "product_name": "Holiday Season Campaign",
    "target_audience": "General consumers",
    "product_description": "Seasonal product offerings",
    "budget": "$75,000",
    "current_date": datetime.now().strftime("%Y-%m-%d"),
}
```

## 📈 Next Steps

### 1. Review Generated Content
- Check all files in `resources/drafts/`
- Review marketing strategy and content calendar
- Edit content as needed for your brand voice

### 2. Customize Further
- Modify agent configurations in `config/agents.yaml`
- Adjust task requirements in `config/tasks.yaml`
- Add custom tools and integrations

### 3. Scale Up
- Run campaigns for different products
- Schedule regular content generation
- Integrate with your marketing tools

### 4. Advanced Features
- Add custom AI agents
- Integrate with external APIs
- Implement automated publishing

## 🆘 Need Help?

### Quick Support
- 📖 Check the [Wiki](WIKI.md) for detailed documentation
- ⚙️ Review the [Configuration Guide](docs/CONFIGURATION.md)
- 🐛 Create an issue in the repository

### Common Questions

**Q: How long does it take to run?**
A: Typically 5-15 minutes depending on content complexity and API response times.

**Q: Can I use my own AI models?**
A: Yes! The system supports multiple LLM providers. Edit the `llm` configuration in `crew.py`.

**Q: How do I customize the output format?**
A: Edit the `expected_output` sections in `config/tasks.yaml` to specify your desired format.

**Q: Can I run this automatically?**
A: Yes! Set up a cron job or use GitHub Actions to run campaigns on schedule.

---

## 🎯 Success Checklist

- ✅ Environment variables configured
- ✅ Dependencies installed
- ✅ Input parameters customized
- ✅ Marketing crew executed successfully
- ✅ Generated content reviewed
- ✅ Content customized for your brand
- ✅ Marketing strategy implemented

**Congratulations! You're now running AI-powered marketing campaigns! 🎉**

---

**Ready for more?** Check out the [Wiki](WIKI.md) for advanced features and customization options.
