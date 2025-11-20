# 🍳 AI Recipe Composer
**with LangGraph + Spoonacular**

🌐 **See the Live Application**: [https://ai-recipe-composer.vercel.app/](https://ai-recipe-composer.vercel.app/)

> **Turn your pantry into chef-level recipes with AI. Paste your ingredients, set your preferences, and let our LangGraph agents compose recipes, nutrition, and a smart shopping list—all in one place.** ⚡


## ✨ Features

### 🎯 **Core Functionality**
- 🥘 **Pantry-Aware Recipes** - Get personalized recipes based on what you already have
- 🤖 **AI-Powered Parsing** - Natural language understanding with GPT-4.1-mini
- 📊 **Nutrition Tracking** - Calories, protein, carbs, and fats for every recipe
- 🛒 **Smart Shopping Lists** - Organized by category with only missing ingredients
- 🎯 **Dietary Filters** - Vegan, vegetarian, keto, gluten-free, and more
- ⚖️ **Dynamic Scaling** - Adjust serving sizes with instant recalculation

### 🎨 **Beautiful UI/UX**
- ✨ **Modern 2025 Design** - Glassmorphism, gradients, micro-animations
- 🌙 **Dark Mode** - Full theme support with smooth transitions (default)
- 📱 **Fully Responsive** - Optimized for desktop, tablet, and mobile
- ♿ **Accessible** - WCAG AA compliant with keyboard navigation
- 🎯 **Intuitive Interface** - Clean, user-friendly design

### 📊 **Dashboard Features**
- 📈 **Recipe History** - View all past recipe compositions
- 🔄 **Instant Replay** - Replay agent execution traces
- 🔍 **Search & Filter** - Find recipes by ingredients, diet, or date
- 📋 **Quick Actions** - Favorite, share, and copy recipes
- 👁️ **Recipe Details** - Full recipe information in beautiful modals

### 🚀 **Advanced Features**
- 🔄 **Real-Time Progress** - Live agent execution visualization
- 🧠 **LangGraph Workflow** - Multi-step AI agent pipeline
- 🎭 **Recipe Comparison** - Side-by-side comparison of multiple recipes
- 🔄 **Ingredient Substitutions** - Smart suggestions for missing ingredients
- 📊 **Advanced Filters** - Filter by cuisine, time, difficulty, calories
- ⚡ **Instant Results** - Client-side filtering with URL state persistence

---

## 🏗️ Tech Stack

### **Backend** 🐍
- **FastAPI** - Modern Python web framework
- **LangGraph** - AI agent orchestration framework
- **OpenAI API** - GPT-4.1-mini for natural language processing
- **Python 3.11+** - Latest features and performance

### **Frontend** ⚛️
- **Next.js 15.1** - React 19 with App Router
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first styling
- **shadcn/ui** - Beautiful component library
- **Lucide Icons** - Modern icon set

### **Database & Cache** 💾
- **Supabase** - PostgreSQL with real-time capabilities
- **Upstash Redis** - Serverless job queue & caching

### **External APIs** 🔌
- **Spoonacular API** - Recipe search, nutrition data, and ingredient information
- **OpenAI API** - GPT-4.1-mini for AI-powered parsing and generation

### **Deployment** 🚀
- **Railway** - Backend API deployment
- **Vercel** - Frontend deployment

---

### 🏠 Homepage
![Homepage](public/demo/homepage.png)
*Beautiful landing page with feature highlights and agent workflow preview*

### 🎮 Playground
![Playground](public/demo/playground.png)
*Interactive interface for ingredient input and recipe composition*

### 📊 Dashboard
![Dashboard](public/demo/dashboard.png)
*Recipe history with replay functionality and search*

---

## 📖 User Guide

### 🎮 Using the Playground

1. **Enter Your Ingredients**
   - Type what you have: *"chicken, rice, broccoli, garlic"*
   - Use natural language: *"I have some chicken, maybe 2 pounds, and some rice. I'm vegetarian though."*
   - AI will intelligently parse your input

2. **Set Your Preferences**
   - **Diet**: Choose from Any, Vegan, Vegetarian, Keto, Gluten-free, etc.
   - **Servings**: Adjust slider from 1-8 people
   - **Experimental**: Toggle for creative recipe combinations

3. **Compose Recipes**
   - Click **"Compose recipes with AI"**
   - Watch real-time agent progress
   - Get 3 personalized recipes in seconds

4. **Explore Results**
   - **Recipes Tab**: View recipes with images, nutrition, and ingredients
   - **Shopping List Tab**: Organized list of missing ingredients
   - **Agent Trace Tab**: See how the AI processed your request

5. **Interact with Recipes**
   - **Scale Servings**: Adjust slider to recalculate ingredients and nutrition
   - **View Details**: Click recipe card for full instructions
   - **Quick Actions**: Favorite, share, or copy recipes
   - **Compare**: Select multiple recipes for side-by-side comparison
   - **Substitutions**: Get smart suggestions for missing ingredients

### 📊 Using the Dashboard

1. **View History**
   - See all past recipe compositions
   - Filter by status, date, or ingredients
   - View calories and main ingredients at a glance

2. **Replay Executions**
   - Click **"Replay"** on any job
   - Watch the agent execution trace animate
   - See exactly how recipes were generated

3. **Search & Filter**
   - Search by ingredients or recipe names
   - Filter by date range or status
   - Sort by newest or oldest

---

## 🎨 Customization

### Theme Options
- ☀️ **Light Mode** - Clean, bright interface
- 🌙 **Dark Mode** - Easy on the eyes (default)
- 🖥️ **System** - Follows OS preference

### Recipe Options
- **Dietary Preferences**: Any, Vegan, Vegetarian, Keto, Gluten-free, Dairy-free
- **Serving Sizes**: 1-8 servings with dynamic scaling
- **Experimental Mode**: Enable creative recipe combinations

---


---

## 🏗️ Architecture

AI Recipe Composer uses a 5-step LangGraph workflow:

```
┌─────────────────────┐
│ 1. Inventory Parser │  🤖 AI parses natural language input
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│ 2. Recipe Search    │  🔍 Search Spoonacular API
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│ 3. Nutrition Enrich │  📊 Fetch nutrition data
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│ 4. Shopping List    │  🛒 Build categorized list
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│ 5. Compose Response  │  ✨ Generate personalized summary
└─────────────────────┘
```

The AI analyzes your input, searches for recipes that match your ingredients and dietary preferences, enriches them with nutrition data, and generates a smart shopping list for anything you're missing.

---


## 👨‍💻 Creator

**Created by Derril Filemon**

---

## 🙏 Acknowledgments

- **OpenAI** - For GPT-4.1-mini API
- **Spoonacular** - For recipe and nutrition data
- **Supabase** - For database & persistence
- **Upstash** - For Redis caching
- **Railway** - For backend deployment
- **Vercel** - For frontend deployment
- **LangGraph** - For AI orchestration
- **shadcn/ui** - For beautiful components

---

## 📞 Support

- 📧 **Email**: support@ai-recipe-composer.com
- 🐛 **Issues**: [GitHub Issues](https://github.com/derril-tech/ai-recipe-composer/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/derril-tech/ai-recipe-composer/discussions)

---

<div align="center">


Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

</div>
