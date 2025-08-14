# 📰 AI Anchor App

![Image](https://github.com/user-attachments/assets/5dcd8101-c340-4f4a-8ca5-6f2cc2d15ff7)

The **AI Anchor App** is a Streamlit-powered application that:
- Fetches the latest news headlines and descriptions.
- Generates a human-like talking video news anchor using **D-ID API**.
- Can work with **any API source** (including PDF-based data sources) with minor adjustments.

---

## ✨ Features

- **📡 Fetch News in Real-time** – Uses `NewsAPI` to gather news articles for a given query.
- **🎤 AI Anchor Video Generation** – Converts fetched news into a spoken news anchor video via the `D-ID` API.
- **🖼 Custom Anchor Images** – Use any image URL for your AI news anchor.
- **📄 API Flexibility** – The backend can be adapted to work with **any REST API** or **PDF-based news content extraction**.
- **⚙ Adjustable Parameters** – Choose the number of news stories to present.

---

## 🛠 Tech Stack

- **Python**
- **[Streamlit](https://streamlit.io/)**
- **[NewsAPI](https://newsapi.org/)**
- **[D-ID API](https://www.d-id.com/)**
- **dotenv** for secure API key management
- **requests** for API calls

---

## 📦 Installation

### 1️⃣ Clone the repository
```bash
git clone https://github.com/bevivek12/AI_ANCHOR.git
cd ai-anchor-app
