# Configuration Guide

This guide provides detailed instructions for configuring and customizing the Marketing Crew system to meet your specific needs.

## 📋 Table of Contents

1. [Environment Configuration](#environment-configuration)
2. [Agent Configuration](#agent-configuration)
3. [Task Configuration](#task-configuration)
4. [LLM Configuration](#llm-configuration)
5. [Tool Configuration](#tool-configuration)
6. [Output Configuration](#output-configuration)
7. [Advanced Configuration](#advanced-configuration)

## 🔧 Environment Configuration

### Required Environment Variables

Create a `.env` file in your project root:

```bash
# Required: Google AI API Key
GOOGLE_API_KEY=your_gemini_api_key_here

# Optional: SerperDev API Key for web search
SERPER_API_KEY=your_serper_api_key_here

# Optional: Logging configuration
LOG_LEVEL=INFO
DEBUG=false

# Optional: Rate limiting
MAX_RPM=3
MAX_ITER=30
```

### Environment File Setup

1. **Copy the template**:
   ```bash
   cp .env.example .env
   ```

2. **Edit the file** with your actual API keys:
   ```bash
   nano .env  # or use your preferred editor
   ```

3. **Verify loading**:
   ```python
   from dotenv import load_dotenv
   load_dotenv()
   
   import os
   print(f"API Key loaded: {os.getenv('GOOGLE_API_KEY')[:10]}...")
   ```

## 🤖 Agent Configuration

### Agent Structure

Each agent is defined in `config/agents.yaml` with the following structure:

```yaml
agent_name:
  llm: gemini/gemini-2.0-flash
  role: "Agent's specific role and responsibilities"
  goal: "Primary objective and success criteria"
  backstory: "Context, expertise level, and personality traits"
```

### Customizing Agent Behavior

#### 1. Role Definition
```yaml
# Before
role: "Content Creator for social media"

# After - More specific
role: "Senior Social Media Content Creator specializing in B2B tech marketing, with expertise in LinkedIn and Twitter content strategy"
```

#### 2. Goal Specification
```yaml
# Before
goal: "Create engaging content that resonates with the target audience"

# After - More measurable
goal: "Create 5 high-engagement social media posts per week that achieve 15%+ engagement rate and drive 25% increase in website traffic"
```

#### 3. Backstory Enhancement
```yaml
# Before
backstory: "You are a creative professional with a passion for storytelling"

# After - More detailed
backstory: "You are a senior content strategist with 8+ years in B2B tech marketing. You've successfully launched campaigns for Fortune 500 companies and understand the nuances of different social platforms. You excel at creating thought leadership content that positions brands as industry experts."
```

### Adding New Agents

1. **Define in YAML**:
   ```yaml
   email_marketing_specialist:
     llm: gemini/gemini-2.0-flash
     role: "Email Marketing Specialist"
     goal: "Design and execute email campaigns that drive conversions"
     backstory: "You are an email marketing expert with deep knowledge of automation, segmentation, and conversion optimization"
   ```

2. **Add to crew.py**:
   ```python
   @agent
   def email_marketing_specialist(self) -> Agent:
       return Agent(
           config=self.agents_config['email_marketing_specialist'],
           tools=[
               SerperDevTool(),
               DirectoryReadTool('resources/drafts'),
               FileWriterTool(),
               FileReadTool()
           ],
           inject_date=True,
           llm=llm,
           allow_delegation=True,
           max_rpm=3
       )
   ```

3. **Assign to tasks** in `tasks.yaml`

## 📋 Task Configuration

### Task Structure

Tasks are defined in `config/tasks.yaml`:

```yaml
task_name:
  description: >
    Detailed task description with input parameters
    <Product Name>{product_name}</Product Name>
    <Target Audience>{target_audience}</Target Audience>
  expected_output: >
    Clear specification of what should be delivered
    and where it should be stored
```

### Customizing Task Parameters

#### 1. Input Parameter Mapping
```yaml
# Use XML-style tags for clear parameter identification
<Product Name>{product_name}</Product Name>
<Launch Date>{launch_date}</Launch Date>
<Budget Range>{budget_range}</Budget Range>
```

#### 2. Expected Output Specification
```yaml
expected_output: >
  A comprehensive email campaign strategy that includes:
  - Target audience segmentation (3-5 segments)
  - Email sequence design (5-7 emails)
  - Subject line variations (3 per email)
  - Call-to-action optimization
  - A/B testing recommendations
  
  Store the strategy in 'resources/drafts/email_strategy.md'
  Format: Markdown with clear headings and bullet points
```

#### 3. Task Dependencies
```yaml
# Task that depends on previous output
email_campaign_execution:
  description: >
    Execute the email campaign based on the strategy developed earlier.
    Reference the email strategy document for implementation details.
  expected_output: >
    Fully executed email campaign with:
    - Automated email sequences
    - Performance tracking setup
    - A/B test implementation
```

### Adding New Tasks

1. **Define in YAML**:
   ```yaml
   competitor_analysis:
     description: >
       Conduct comprehensive competitor analysis for {product_name}
       Focus on pricing, positioning, and marketing strategies
     expected_output: >
       Detailed competitor analysis report including:
       - Top 5 competitors identified
       - Pricing analysis and positioning
       - Marketing channel effectiveness
       - SWOT analysis for each competitor
       
       Store in 'resources/drafts/competitor_analysis.md'
   ```

2. **Add to crew.py**:
   ```python
   @task
   def competitor_analysis(self) -> Task:
       return Task(
           config=self.tasks_config['competitor_analysis'],
           agent=self.head_of_marketing()
       )
   ```

3. **Integrate into workflow** by updating the crew method

## 🧠 LLM Configuration

### Model Selection

#### Available Models
```python
# Google AI Models
llm = LLM(model="gemini/gemini-2.0-flash")      # Fast, cost-effective
llm = LLM(model="gemini/gemini-2.0-flash-exp")  # Experimental features
llm = LLM(model="gemini/gemini-1.5-pro")        # Higher quality, slower

# OpenAI Models (if configured)
llm = LLM(model="gpt-4")                         # High quality
llm = LLM(model="gpt-3.5-turbo")                # Cost-effective

# Anthropic Models (if configured)
llm = LLM(model="claude-3-sonnet")               # Balanced performance
llm = LLM(model="claude-3-haiku")                # Fast, cost-effective
```

#### Model Configuration
```python
llm = LLM(
    model="gemini/gemini-2.0-flash",
    temperature=0.7,        # 0.0 (deterministic) to 1.0 (creative)
    max_tokens=4096,        # Maximum response length
    top_p=0.9,             # Nucleus sampling parameter
    frequency_penalty=0.0,  # Reduce repetition
    presence_penalty=0.0    # Encourage new topics
)
```

### Temperature Settings by Use Case

```python
# Market Research - Analytical and factual
llm_research = LLM(model="gemini/gemini-2.0-flash", temperature=0.3)

# Content Creation - Creative and engaging
llm_content = LLM(model="gemini/gemini-2.0-flash", temperature=0.8)

# Strategy Development - Balanced approach
llm_strategy = LLM(model="gemini/gemini-2.0-flash", temperature=0.6)
```

### Rate Limiting Configuration

```python
# Conservative rate limiting
max_rpm=2      # 2 requests per minute
max_iter=20    # Maximum 20 iterations per task

# Moderate rate limiting
max_rpm=5      # 5 requests per minute
max_iter=30    # Maximum 30 iterations per task

# Aggressive rate limiting
max_rpm=10     # 10 requests per minute
max_iter=50    # Maximum 50 iterations per task
```

## 🛠️ Tool Configuration

### Available Tools

#### Core Tools
```python
from crewai_tools import (
    SerperDevTool,           # Web search
    ScrapeWebsiteTool,       # Web scraping
    DirectoryReadTool,       # File system access
    FileWriterTool,          # File creation
    FileReadTool             # File reading
)
```

#### Tool Configuration
```python
# Basic tool setup
tools=[
    SerperDevTool(),
    ScrapeWebsiteTool(),
    DirectoryReadTool('resources/drafts'),
    FileWriterTool(),
    FileReadTool()
]

# Advanced tool setup with custom paths
tools=[
    SerperDevTool(api_key=os.getenv('SERPER_API_KEY')),
    ScrapeWebsiteTool(max_depth=2),
    DirectoryReadTool('resources/drafts', recursive=True),
    FileWriterTool(output_dir='resources/drafts'),
    FileReadTool(supported_formats=['md', 'txt', 'json'])
]
```

### Custom Tool Development

#### Creating a Custom Tool
```python
from crewai_tools import BaseTool
from typing import Optional

class MarketingAnalyticsTool(BaseTool):
    name: str = "Marketing Analytics Tool"
    description: str = "Analyzes marketing performance data and generates insights"
    
    def _run(self, metric: str, timeframe: str, data: Optional[str] = None) -> str:
        """
        Analyze marketing metrics and provide insights
        
        Args:
            metric: The metric to analyze (e.g., 'engagement', 'conversion')
            timeframe: Analysis timeframe (e.g., 'last_30_days', 'last_quarter')
            data: Optional data to analyze (if not provided, uses stored data)
        
        Returns:
            Analysis results and recommendations
        """
        # Implement your analytics logic here
        if metric == "engagement":
            return self._analyze_engagement(timeframe, data)
        elif metric == "conversion":
            return self._analyze_conversion(timeframe, data)
        else:
            return f"Unsupported metric: {metric}"
    
    def _analyze_engagement(self, timeframe: str, data: str) -> str:
        # Implementation for engagement analysis
        return f"Engagement analysis for {timeframe}: [Your analysis logic here]"
    
    def _analyze_conversion(self, timeframe: str, data: str) -> str:
        # Implementation for conversion analysis
        return f"Conversion analysis for {timeframe}: [Your analysis logic here]"
```

#### Integrating Custom Tools
```python
@agent
def marketing_analyst(self) -> Agent:
    return Agent(
        config=self.agents_config['marketing_analyst'],
        tools=[
            MarketingAnalyticsTool(),
            DirectoryReadTool('resources/drafts'),
            FileWriterTool()
        ],
        llm=llm,
        allow_delegation=True
    )
```

## 📁 Output Configuration

### File Structure

#### Default Output Structure
```
resources/
└── drafts/
    ├── marketing_strategy.md
    ├── content_calendar.md
    ├── market_research_report.md
    ├── posts/
    │   ├── linkedin_post_1.md
    │   ├── twitter_post_1.md
    │   └── instagram_post_1.md
    ├── blogs/
    │   ├── blog_post_1.md
    │   └── blog_post_2.md
    └── reels/
        ├── reel_script_1.md
        └── reel_script_2.md
```

#### Customizing Output Paths
```python
# In your task configuration
expected_output: >
  Store the marketing strategy in 'resources/strategies/{current_date}/marketing_strategy.md'
  Include separate files for:
  - Executive summary: 'executive_summary.md'
  - Detailed strategy: 'detailed_strategy.md'
  - Budget breakdown: 'budget_breakdown.md'
```

### Output Format Configuration

#### Markdown Templates
```yaml
expected_output: >
  Create a comprehensive blog post with the following structure:
  
  # [Title]
  
  ## Executive Summary
  [2-3 sentence overview]
  
  ## Key Points
  - [Point 1]
  - [Point 2]
  - [Point 3]
  
  ## Conclusion
  [Call to action and next steps]
  
  **Word Count**: 800-1200 words
  **Tone**: Professional but conversational
  **Target Keywords**: [keyword1, keyword2, keyword3]
```

#### JSON Output Configuration
```python
from pydantic import BaseModel, Field
from typing import List

class BlogPost(BaseModel):
    title: str = Field(..., description="Blog post title")
    content: str = Field(..., description="Full blog post content")
    keywords: List[str] = Field(..., description="Target SEO keywords")
    meta_description: str = Field(..., description="SEO meta description")
    estimated_read_time: int = Field(..., description="Estimated reading time in minutes")

@task
def draft_blogs(self) -> Task:
    return Task(
        config=self.tasks_config['draft_blogs'],
        agent=self.content_writer_blogs(),
        output_json=BlogPost  # Structured output
    )
```

## 🚀 Advanced Configuration

### Multi-Environment Setup

#### Environment-Specific Configs
```python
import os

# Environment detection
ENV = os.getenv('ENVIRONMENT', 'development')

# Environment-specific configurations
if ENV == 'production':
    llm = LLM(
        model="gemini/gemini-2.0-flash",
        temperature=0.5,  # More conservative in production
        max_rpm=2         # Lower rate limits
    )
elif ENV == 'development':
    llm = LLM(
        model="gemini/gemini-2.0-flash",
        temperature=0.8,  # More creative in development
        max_rpm=5         # Higher rate limits for testing
    )
```

#### Configuration Files by Environment
```
config/
├── agents.yaml              # Base agent configuration
├── agents.dev.yaml          # Development overrides
├── agents.prod.yaml         # Production overrides
├── tasks.yaml               # Base task configuration
├── tasks.dev.yaml           # Development overrides
└── tasks.prod.yaml          # Production overrides
```

### Load Environment-Specific Configs
```python
import yaml
from pathlib import Path

def load_config(config_type: str) -> dict:
    """Load configuration with environment-specific overrides"""
    base_config_path = Path(f"config/{config_type}.yaml")
    env_config_path = Path(f"config/{config_type}.{ENV}.yaml")
    
    # Load base configuration
    with open(base_config_path, 'r') as f:
        config = yaml.safe_load(f)
    
    # Apply environment-specific overrides
    if env_config_path.exists():
        with open(env_config_path, 'r') as f:
            env_config = yaml.safe_load(f)
            config.update(env_config)
    
    return config

# Usage
agents_config = load_config('agents')
tasks_config = load_config('tasks')
```

### Conditional Task Execution

#### Task Dependencies
```python
@task
def conditional_market_research(self) -> Task:
    return Task(
        config=self.tasks_config['conditional_market_research'],
        agent=self.head_of_marketing(),
        context="Only execute if the product is in a competitive market"
    )

@task
def advanced_competitor_analysis(self) -> Task:
    return Task(
        config=self.tasks_config['advanced_competitor_analysis'],
        agent=self.head_of_marketing(),
        context="Execute only after market research shows high competition"
    )
```

#### Dynamic Task Selection
```python
def get_tasks_by_priority(self, priority: str = "high") -> List[Task]:
    """Get tasks based on priority level"""
    if priority == "high":
        return [
            self.market_research(),
            self.prepare_marketing_strategy(),
            self.create_content_calendar()
        ]
    elif priority == "medium":
        return [
            self.prepare_post_drafts(),
            self.prepare_scripts_for_reels()
        ]
    else:
        return [
            self.seo_optimization()
        ]
```

### Performance Optimization

#### Caching Configuration
```python
from functools import lru_cache

class TheMarketingCrew():
    @lru_cache(maxsize=128)
    def get_cached_agent(self, agent_name: str) -> Agent:
        """Cache agent instances for better performance"""
        return self._create_agent(agent_name)
    
    def _create_agent(self, agent_name: str) -> Agent:
        # Agent creation logic
        pass
```

#### Batch Processing
```python
@task
def batch_content_creation(self) -> Task:
    return Task(
        config=self.tasks_config['batch_content_creation'],
        agent=self.content_creator_social_media(),
        context="Create content for all platforms simultaneously to improve efficiency"
    )
```

## 🔍 Configuration Validation

### Schema Validation
```python
from pydantic import BaseModel, Field
from typing import Dict, Any

class AgentConfig(BaseModel):
    llm: str = Field(..., description="LLM model identifier")
    role: str = Field(..., description="Agent role description")
    goal: str = Field(..., description="Agent goal")
    backstory: str = Field(..., description="Agent backstory")

class TaskConfig(BaseModel):
    description: str = Field(..., description="Task description")
    expected_output: str = Field(..., description="Expected output specification")

class ConfigValidator:
    def validate_agents(self, config: Dict[str, Any]) -> bool:
        """Validate agent configuration"""
        try:
            for agent_name, agent_config in config.items():
                AgentConfig(**agent_config)
            return True
        except Exception as e:
            print(f"Agent config validation failed: {e}")
            return False
    
    def validate_tasks(self, config: Dict[str, Any]) -> bool:
        """Validate task configuration"""
        try:
            for task_name, task_config in config.items():
                TaskConfig(**task_config)
            return True
        except Exception as e:
            print(f"Task config validation failed: {e}")
            return False
```

### Configuration Testing
```python
def test_configuration():
    """Test configuration before running the crew"""
    validator = ConfigValidator()
    
    # Load configurations
    with open('config/agents.yaml', 'r') as f:
        agents_config = yaml.safe_load(f)
    
    with open('config/tasks.yaml', 'r') as f:
        tasks_config = yaml.safe_load(f)
    
    # Validate configurations
    agents_valid = validator.validate_agents(agents_config)
    tasks_valid = validator.validate_tasks(tasks_config)
    
    if agents_valid and tasks_valid:
        print("✅ Configuration validation passed")
        return True
    else:
        print("❌ Configuration validation failed")
        return False

# Run validation before starting
if __name__ == "__main__":
    if test_configuration():
        crew = TheMarketingCrew()
        crew.marketingcrew().kickoff(inputs=inputs)
    else:
        print("Please fix configuration issues before running the crew")
```

## 📚 Configuration Examples

### Complete Agent Configuration
```yaml
# config/agents.yaml
head_of_marketing:
  llm: gemini/gemini-2.0-flash
  role: >
    Senior Marketing Director with 15+ years experience in B2B tech marketing.
    Specializes in go-to-market strategies, brand positioning, and market analysis.
    Expert in SaaS marketing, enterprise sales, and digital transformation.
  goal: >
    Develop comprehensive marketing strategies that drive 40%+ increase in qualified leads
    and establish market leadership position within 6 months.
  backstory: >
    You are a seasoned marketing executive who has successfully launched products
    for companies like Salesforce, HubSpot, and Microsoft. You understand the
    complexities of B2B marketing, from initial awareness to customer retention.
    You excel at data-driven decision making and have a proven track record of
    building high-performing marketing teams and campaigns.

content_creator_social_media:
  llm: gemini/gemini-2.0-flash
  role: >
    Creative Social Media Strategist specializing in B2B tech content.
    Expert in LinkedIn, Twitter, and YouTube content creation.
    Focuses on thought leadership and educational content.
  goal: >
    Create engaging social media content that achieves 20%+ engagement rate
    and drives 30% increase in social media following within 3 months.
  backstory: >
    You are a creative professional with 8+ years in B2B social media marketing.
    You've successfully managed social media for companies like Adobe, Cisco,
    and Oracle. You understand how to create content that resonates with
    technical audiences while maintaining brand voice and driving engagement.
```

### Complete Task Configuration
```yaml
# config/tasks.yaml
market_research:
  description: >
    Conduct comprehensive market research for {product_name} to understand
    market dynamics, competitive landscape, and growth opportunities.
    
    <Product Name>{product_name}</Product Name>
    <Product Description>{product_description}</Product Description>
    <Target Audience>{target_audience}</Target Audience>
    <Budget>{budget}</Budget>
    <Current Date>{current_date}</Current Date>
    
    Research should cover:
    - Market size and growth potential
    - Key competitors and their positioning
    - Customer pain points and needs
    - Market trends and opportunities
    - Regulatory and industry challenges
    
  expected_output: >
    A comprehensive market research report stored in 'resources/drafts/market_research_report.md'
    with the following structure:
    
    # Market Research Report: {product_name}
    
    ## Executive Summary
    [2-3 paragraph overview of key findings]
    
    ## Market Overview
    - Market size and growth projections
    - Key market drivers and trends
    - Geographic and demographic analysis
    
    ## Competitive Analysis
    - Top 5 competitors identified
    - Competitive positioning matrix
    - SWOT analysis for each competitor
    - Competitive advantages and gaps
    
    ## Customer Analysis
    - Target customer segments
    - Customer pain points and needs
    - Customer journey mapping
    - Decision-making factors
    
    ## Market Opportunities
    - Identified market gaps
    - Growth opportunities
    - Risk factors and mitigation
    
    ## Recommendations
    - Strategic recommendations
    - Implementation priorities
    - Success metrics and KPIs
    
    **Format**: Professional markdown with clear headings, bullet points, and tables
    **Length**: 1500-2000 words
    **Tone**: Analytical and data-driven
```

## 🚨 Troubleshooting Configuration Issues

### Common Configuration Problems

#### 1. YAML Syntax Errors
**Problem**: Invalid YAML syntax
**Solution**: Use a YAML validator or linter
```bash
# Install yamllint
pip install yamllint

# Validate YAML files
yamllint config/agents.yaml
yamllint config/tasks.yaml
```

#### 2. Missing Environment Variables
**Problem**: Configuration fails due to missing variables
**Solution**: Implement fallback values
```python
import os

# Provide fallback values
llm = LLM(
    model=os.getenv('LLM_MODEL', 'gemini/gemini-2.0-flash'),
    temperature=float(os.getenv('LLM_TEMPERATURE', '0.7')),
    max_rpm=int(os.getenv('MAX_RPM', '3'))
)
```

#### 3. Configuration File Not Found
**Problem**: Crew can't find configuration files
**Solution**: Use absolute paths or verify file locations
```python
import os
from pathlib import Path

# Get absolute path to config directory
config_dir = Path(__file__).parent / 'config'
agents_config_path = config_dir / 'agents.yaml'
tasks_config_path = config_dir / 'tasks.yaml'

# Load configurations
with open(agents_config_path, 'r') as f:
    agents_config = yaml.safe_load(f)
```

### Configuration Debugging

#### Enable Debug Logging
```python
import logging

# Set up logging
logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger(__name__)

# Log configuration loading
logger.debug(f"Loading agents config from: {agents_config_path}")
logger.debug(f"Agents config: {agents_config}")
```

#### Configuration Validation Script
```python
def validate_full_configuration():
    """Comprehensive configuration validation"""
    issues = []
    
    # Check file existence
    required_files = ['config/agents.yaml', 'config/tasks.yaml']
    for file_path in required_files:
        if not Path(file_path).exists():
            issues.append(f"Missing required file: {file_path}")
    
    # Check environment variables
    required_env_vars = ['GOOGLE_API_KEY']
    for env_var in required_env_vars:
        if not os.getenv(env_var):
            issues.append(f"Missing environment variable: {env_var}")
    
    # Validate YAML syntax
    try:
        with open('config/agents.yaml', 'r') as f:
            yaml.safe_load(f)
    except yaml.YAMLError as e:
        issues.append(f"Invalid YAML in agents.yaml: {e}")
    
    try:
        with open('config/tasks.yaml', 'r') as f:
            yaml.safe_load(f)
    except yaml.YAMLError as e:
        issues.append(f"Invalid YAML in tasks.yaml: {e}")
    
    # Report issues
    if issues:
        print("❌ Configuration issues found:")
        for issue in issues:
            print(f"  - {issue}")
        return False
    else:
        print("✅ Configuration validation passed")
        return True
```

---

## 📚 Additional Resources

- [YAML Syntax Guide](https://yaml.org/spec/1.2/spec.html)
- [Pydantic Documentation](https://docs.pydantic.dev/)
- [Python Environment Variables](https://docs.python.org/3/library/os.html#os.environ)
- [CrewAI Configuration](https://docs.crewai.com/)

---

**Need Help?** Check the troubleshooting section or create an issue in the repository.
