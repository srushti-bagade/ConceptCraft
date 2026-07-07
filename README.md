# 🎓 ConceptCraft – AI-Powered Learning Assistant

ConceptCraft is an AI-powered educational web application that transforms complex concepts into easy-to-understand explanations, interactive quizzes, study flashcards, visual diagrams, and downloadable study notes.

Instead of simply answering questions, ConceptCraft focuses on helping users truly understand a topic through personalized explanations, analogies, memory tricks, diagrams, and follow-up conversations.

---

## 🌐 Live Demo

🔗 **Live Application:** https://conceptcraft-79s4.onrender.com/

📂 **GitHub Repository:** https://github.com/srushti-bagade/ConceptCraft

---

## ✨ Features

### 📘 AI-Powered Concept Explanation
- Generates detailed explanations tailored to the selected subject and learning level.
- Adapts content for School, High School, College, and Professional learners.
- Uses simple language while maintaining technical accuracy.

### 🎨 Automatic SVG Diagram Generation
- Generates clean SVG diagrams for technical and scientific concepts.
- Uses concept-specific layouts such as:
  - Flowcharts
  - Tree diagrams
  - Cycles
  - Architecture diagrams
  - Comparisons
- Produces PDF-friendly, scalable vector graphics.

### 💡 Real-Life Analogies
- Explains difficult concepts using relatable real-world examples.

### 🧠 Memory Tricks
- Generates mnemonics and memory aids to improve retention.

### 📝 AI Quiz Generator
- Creates multiple-choice quizzes based on the generated explanation.
- Evaluates answers instantly.
- Displays final score.
- Allows quiz review with explanations.
- Supports quiz retakes.

### 📚 AI Flashcards
- Automatically generates concise study flashcards.
- Ideal for quick revision.

### 💬 Context-Aware AI Follow-up
- Allows users to ask follow-up questions.
- AI remembers the generated explanation as context.
- Provides conversational learning instead of isolated answers.

### 📄 PDF Export
- Downloads clean study notes containing:
  - Explanation
  - Diagram
  - Analogy
  - Memory Trick
  - Key Takeaways
  - Flashcards
  - Quiz Questions and Answers

---

# 🚀 Tech Stack

## Frontend

- HTML5
- CSS3
- JavaScript

## Backend

- Python
- Flask
- Flask Blueprints

## AI

- OpenRouter API
- Prompt Engineering
- Large Language Models (LLMs)

## Deployment

- Render

---

# 📂 Project Structure

```text
ConceptCraft/
│
├── app.py
├── config.py
├── requirements.txt
│
├── routes/
│   ├── explain.py
│   ├── quiz.py
│   ├── flashcards.py
│   └── followup.py
│
├── services/
│   ├── ai_service.py
│   └── prompt_builder.py
│
├── static/
│   ├── css/
│   └── js/
│
└── templates/
    └── index.html
```

---

# ⚙️ How It Works

1. User enters a concept.
2. AI generates a personalized explanation.
3. A concept-specific SVG diagram is generated when appropriate.
4. AI creates:
   - Real-life analogy
   - Memory trick
   - Key takeaways
5. Users can:
   - Generate quizzes
   - Generate flashcards
   - Ask follow-up questions
   - Download complete study notes as a PDF

---

# 🧠 Prompt Engineering

ConceptCraft uses carefully designed prompts to ensure structured and educational responses.

The prompts guide the model to:

- Generate explanations based on learner level
- Produce textbook-style SVG diagrams
- Return structured JSON responses
- Generate quizzes and flashcards
- Maintain conversational context during follow-up questions

---

# 🎯 Key Highlights

- Adaptive AI tutoring
- Structured JSON responses
- Dynamic SVG generation
- Context-aware conversations
- Interactive quizzes
- Flashcard generation
- PDF note export
- Responsive single-page interface
- Secure API key management using environment variables
- Cloud deployment on Render

---

# 🛠️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/conceptcraft.git
```

Navigate to the project

```bash
cd conceptcraft
```

Install dependencies

```bash
pip install -r requirements.txt
```

Create a `.env` file

```env
OPENROUTER_API_KEY=your_api_key_here
```

Run the application

```bash
python app.py
```

Open your browser

```
http://127.0.0.1:5000
```

---

# 📌 Future Improvements

- User authentication
- Study history
- Multiple diagram themes
- Voice input and speech output
- Dark mode
- Multi-language support
- Save notes to cloud
- Learning progress dashboard

---

# 👩‍💻 Author

**Srushti Bagade**

If you found this project interesting, feel free to star the repository ⭐
