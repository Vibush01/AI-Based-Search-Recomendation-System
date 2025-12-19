# AI-Powered Search & Recommendation System

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-B73BFE?style=for-the-badge&logo=vite&logoColor=FFD62E)
![Groq](https://img.shields.io/badge/Powered%20By-Groq%20Cloud-F55036?style=for-the-badge)
![Llama 3.3](https://img.shields.io/badge/Model-Llama%203.3-0467DF?style=for-the-badge)

A smart product recommendation engine built with **React (Vite)**. Instead of traditional keyword matching, this application uses the **Groq Cloud API** running the **Llama-3.3-70b-versatile** model to understand natural language user queries.

It contextually analyzes a product catalog and returns specific recommendations based on user intent (e.g., "I need a budget phone for gaming").

## 🚀 Key Features

* **Natural Language Search:** Users can type complex queries like *"I need a laptop under $1000 for coding"* rather than just keywords.
* **Powered by Groq:** Utilizes Groq's LPU inference engine for near-instant AI responses.
* **Contextual Filtering:** The AI analyzes the entire product list against the user's constraints (price, category, usage) to return exact matches.
* **JSON-Based Output:** The AI is prompted to return structured JSON data (Product IDs) for seamless frontend integration.

## 🛠️ Tech Stack

* **Frontend:** React.js, Vite
* **AI Provider:** [Groq Cloud](https://groq.com/)
* **LLM Model:** `llama-3.3-70b-versatile`
* **Data Handling:** JavaScript (Fetch API)

## 🧠 How It Works

The system follows a specific logic flow defined in `getRecommendations`:

1.  **Context Injection:** The frontend sends the user's search query **plus** the existing product catalog (JSON) to the Groq API.
2.  **System Instruction:** A strict system prompt instructs the AI to act as a shopping assistant and return **only** a JSON array of matching Product IDs (e.g., `[1, 4]`).
3.  **Inference:** The Llama 3.3 model analyzes the request features (price limits, category, etc.) against the catalog.
4.  **Parsing:** The frontend parses the raw AI response, extracts the IDs, and filters the displayed products list.

## 📸 Usage Example

**User Query:**
> "I want a pair of headphones with noise cancelling under $200"

**Backend Logic:**
The AI receives the query and the list of available headphones. It identifies items that match both "noise cancelling" and "price < 200".

**Output:**
The UI updates to show only the relevant products.

## ⚙️ Installation & Setup

### 1. Clone the repository
```bash
git clone [https://github.com/Vibush01/AI-Based-Search-Recomendation-System.git](https://github.com/Vibush01/AI-Based-Search-Recomendation-System.git)
cd AI-Based-Search-Recomendation-System
