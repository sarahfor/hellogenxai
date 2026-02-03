# Amazon AGI Data Services - Agentic AI Teacher Interview Simulator

Complete interactive practice system for preparing for the Amazon AGI Data Services - Agentic AI Teacher role interview.

## 📦 What You Get

This package includes **two complete interview simulators**:

1. **Python CLI Version** (`amazon_interview_simulator.py`) - Terminal-based interactive simulator
2. **Web Application** (`amazon_interview_simulator.html`) - Browser-based visual interface

Both versions include:
- ✅ **Amazon Leadership Principles** behavioral questions with STAR method guidance
- ✅ **AI/ML Technical Questions** covering LLMs, agentic AI, prompt engineering
- ✅ **Data Annotation & Quality** questions about workflows and best practices
- ✅ **Rubric-based evaluation** for self-assessment (always available)
- ✅ **AI-powered feedback** using Claude API (optional, requires API key)
- ✅ **Session tracking** to review your practice history
- ✅ **Full mock interviews** with 5 questions mixing all categories

---

## 🚀 Quick Start

### Option 1: Web Application (Easiest)

1. **Open the HTML file** in your browser:
   ```bash
   open amazon_interview_simulator.html
   # or double-click the file
   ```

2. **Start practicing immediately** with rubric-based feedback (no setup required)

3. **(Optional) Enable AI Feedback:**
   - Click "Settings & Setup"
   - Get an API key from https://console.anthropic.com/
   - Enter your API key and save
   - Now you'll get detailed AI-powered feedback on your answers

### Option 2: Python CLI

1. **Install Python dependencies:**
   ```bash
   pip install anthropic  # Only needed for AI feedback
   ```

2. **(Optional) Set API key for AI feedback:**
   ```bash
   export ANTHROPIC_API_KEY='your-key-here'
   ```

3. **Run the simulator:**
   ```bash
   python3 amazon_interview_simulator.py
   ```

4. **Navigate the menu:**
   - Choose Practice Mode to select specific questions
   - Choose Full Mock Interview for complete 5-question simulation
   - Review past sessions to see your previous practice

---

## 🎯 Features Breakdown

### Practice Modes

1. **Practice Mode**
   - Select questions by category
   - Focus on specific areas you want to improve
   - Get immediate feedback after each answer
   - Perfect for targeted preparation

2. **Full Mock Interview**
   - Complete 5-question simulation
   - 2 Leadership Principles + 2 AI/ML + 1 Data Annotation
   - Questions presented in random order
   - Simulates real interview experience
   - Session summary at the end

### Question Categories

#### 1. Amazon Leadership Principles (Behavioral)
**5 questions covering:**
- Bias for Action
- Have Backbone; Disagree and Commit
- Earn Trust / Deliver Results
- Customer Obsession
- Learn and Be Curious

**Each question includes:**
- STAR method guidance (Situation, Task, Action, Result)
- Tips for structuring your answer
- Detailed rubric for self-evaluation

**Example Question:**
> "Tell me about a time when you had to make a decision with incomplete information. What was the situation and what did you do?"

#### 2. AI/ML Technical Knowledge
**4 questions covering:**
- LLM evaluation methods and metrics
- Agentic AI systems and challenges
- Teaching annotators to evaluate AI content
- Prompt engineering principles

**Each question includes:**
- Technical concept explanations
- Industry best practices
- Practical application tips

**Example Question:**
> "Explain how you would evaluate the quality of responses from a large language model. What metrics and methods would you use?"

#### 3. Data Annotation & Quality
**3 questions covering:**
- Ensuring annotation consistency across teams
- Diagnosing and fixing low annotator agreement
- Designing annotation workflows
- Quality control mechanisms

**Example Question:**
> "How do you ensure consistency and quality in data annotation when working with a team of annotators?"

### Feedback Systems

#### Rubric-Based Feedback (Always Available)
- Structured checklist for each question
- Self-evaluation against key criteria
- No API key required
- Perfect for quick practice

**Example Rubric Categories:**
- ✓ Situation: Clear context provided
- ✓ Task: Challenge articulated
- ✓ Action: Specific steps taken
- ✓ Result: Measurable outcome

#### AI-Powered Feedback (Optional)
Requires Anthropic API key. Provides:
1. **Strengths**: What you did well (2-3 specific points)
2. **Areas for Improvement**: What could be enhanced
3. **Missing Elements**: Key rubric items you didn't address
4. **Improved Version**: Specific suggestions to strengthen your answer
5. **Overall Assessment**: Honest rating (Strong/Good/Needs Work) with reasoning

**Benefits:**
- Detailed, personalized analysis
- Specific improvement suggestions
- Helps you see blind spots
- Learn from expert evaluation

---

## 🔑 Getting an Anthropic API Key

1. Visit https://console.anthropic.com/
2. Sign up or log in
3. Navigate to "API Keys" section
4. Click "Create Key"
5. Copy your API key (starts with `sk-ant-...`)
6. Add to simulator:
   - **Web**: Go to Settings → Paste key → Save
   - **CLI**: `export ANTHROPIC_API_KEY='your-key'`

**Pricing**: Claude API is pay-as-you-go. Typical cost per feedback: ~$0.01-0.02
Free credits available for new accounts.

---

## 💡 Tips for Best Results

### Before You Start
1. **Find a quiet space** - Treat this like a real interview
2. **Answer out loud first** - Practice verbal delivery, then type
3. **Use the timer** - Track how long your answers take (aim for 1-2 minutes spoken)
4. **Review the study guide** - Understand key concepts first

### During Practice
1. **Use STAR method** for behavioral questions:
   - **S**ituation: Set the context
   - **T**ask: Describe the challenge
   - **A**ction: Explain what YOU did
   - **R**esult: Share the outcome and learning

2. **Be specific**: Use numbers, dates, concrete examples
3. **Connect to role**: Relate experiences to Amazon AGI work
4. **Show growth mindset**: Emphasize learning and curiosity
5. **Reference Leadership Principles** naturally in behavioral answers

### After Practice
1. **Review the rubric** - Check what you missed
2. **Read AI feedback carefully** - Look for patterns in what needs improvement
3. **Practice the same question again** - Incorporate feedback
4. **Track your progress** - Notice improvement over time

---

## 📊 Understanding Your Session Data

### Python CLI
Sessions saved as JSON files:
```
interview_session_20260126_143022.json
```

Contains:
- Timestamp
- All questions and your answers
- Time taken per question

### Web Application
Sessions stored in browser's localStorage:
- API key (encrypted in browser)
- Practice history
- Progress tracking

---

## 🎓 Study Guide Highlights

### Amazon Leadership Principles to Emphasize

**Customer Obsession**
> Always think about end users (Amazon customers) when creating training data

**Dive Deep**
> Investigate issues thoroughly, don't make assumptions

**Have Backbone; Disagree and Commit**
> Question ambiguous guidelines, but execute once decision is made

**Insist on the Highest Standards**
> Don't compromise on data quality

**Learn and Be Curious**
> Continuously improve your annotation skills

### Key Technical Concepts

**Large Language Models (LLMs)**
AI systems trained on vast text to understand and generate human language. Quality depends on training data quality.

**Agentic AI Systems**
Autonomous AI that can make multi-step plans, use tools, and achieve goals independently.

**Chain of Thought Reasoning**
Breaking complex problems into step-by-step reasoning to improve accuracy and transparency.

**Data Annotation Quality**
Ensured through: clear guidelines, training, calibration, inter-annotator agreement metrics, quality control sampling.

---

## 🐛 Troubleshooting

### Python CLI Issues

**"Anthropic library not installed"**
```bash
pip install anthropic
```

**"ANTHROPIC_API_KEY not found"**
```bash
export ANTHROPIC_API_KEY='your-key-here'
# On Windows:
set ANTHROPIC_API_KEY=your-key-here
```

**"Permission denied"**
```bash
chmod +x amazon_interview_simulator.py
```

### Web Application Issues

**"AI feedback not working"**
1. Check API key is entered in Settings
2. Check browser console (F12) for errors
3. Verify API key is valid at console.anthropic.com

**"Page won't load"**
- Try a different browser (Chrome, Firefox, Safari all supported)
- Make sure JavaScript is enabled
- Open from local file system (no server needed)

---

## 📝 Example Practice Session

Here's what a typical practice session looks like:

### Step 1: Choose Practice Mode
Select "Amazon Leadership Principles" category

### Step 2: Pick a Question
"Tell me about a time when you had to learn something completely new..."

### Step 3: Review Tips (Optional)
- Show genuine curiosity
- Describe your learning strategy
- Mention resources you used
- Explain how you applied the learning

### Step 4: Answer
Start timer → Type answer → Submit

### Step 5: Review Rubric
Check yourself against:
- ✓ Situation: New challenge requiring new skills
- ✓ Task: Goal requiring learning
- ✓ Action: Learning approach, resources used
- ✓ Result: Successfully applied knowledge

### Step 6: Get AI Feedback (if enabled)
**Strengths:**
- Clear learning strategy with specific resources
- Good use of STAR structure
- Showed growth mindset

**Areas for Improvement:**
- Could add more specific metrics (time taken, complexity)
- Connect more explicitly to Amazon AGI role
- Mention how you would apply this learning approach to annotation work

### Step 7: Practice Again
Incorporate feedback and answer the same question again

---

## 🎯 Ready to Interview?

### You're ready when you can:

✅ Answer behavioral questions using STAR method naturally
✅ Connect experiences to Amazon Leadership Principles
✅ Explain LLMs, agentic AI, and data annotation concepts clearly
✅ Speak confidently about your learning journey
✅ Handle technical questions with specific examples
✅ Keep answers focused (1-2 minutes spoken)
✅ Show enthusiasm for the role and continuous learning

---

## 📞 Support & Feedback

**Questions about the simulator?**
Review this README and try the built-in tips and guides.

**Questions about the actual interview?**
Research Amazon's interview process and review the Study Guide section in the simulators.

**API Issues?**
Visit https://console.anthropic.com/ for API documentation.

---

## 🎉 Good Luck!

You've got comprehensive tools to prepare. The key is **consistent practice**:

1. Start with the Study Guide
2. Practice 2-3 questions daily
3. Review feedback carefully
4. Track your improvement
5. Do a full mock interview before the real thing

**Remember:** Amazon values growth mindset, curiosity, and customer obsession. Show your enthusiasm for learning and contributing to AI advancement!

---

*Last updated: January 26, 2026*
*Compatible with: Python 3.7+, Modern browsers (Chrome, Firefox, Safari, Edge)*
