# 🛒 CortexXMart – Smart Shopping Voice Agent

CortexXMart is a voice-based AI shopping assistant built for the  
**Murf AI Voice Agent Challenge – Day 7**.

It helps users order groceries and food items from a structured catalog, manage a cart, and place orders using natural voice commands.

---

## 🚀 Features

- 🎙 Voice-based food & grocery ordering  
- 📦 Catalog-driven item selection  
- 🛒 Smart cart management (add, update, remove, list items)  
- 🧠 Intelligent handling of:
  - “Ingredients for X” requests
  - Quantity clarifications
- 📄 Final order placement with JSON output  
- 🔊 Powered by **Murf Falcon TTS**  
- ⚙ Built using **Google AI Studio**

---

## 📦 Sample Catalog

Items are loaded from a JSON catalog with multiple categories:
- **Groceries**
- **Snacks**
- **Prepared Food**

Example format:
```json
{
  "name": "Peanut Butter",
  "category": "Groceries",
  "price": 120,
  "size": "200g",
  "tags": ["spread"]
}
