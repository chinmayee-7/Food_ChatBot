# 🍽️ Mr. Hungry — Food Ordering Chatbot

A conversational food ordering chatbot built with **Dialogflow** (NLP), **FastAPI** (webhook backend), **Groq AI** (fallback responses), and **MySQL** (order storage). Users can place orders, modify them, complete checkout, and track delivery — all through natural conversation.

---

## 📁 Project Structure

```
FoodChatbotProjectFinal/
├── backend_OpenAI/
│   ├── main.py            # FastAPI app — webhook handler & intent routing
│   ├── db_helper.py       # MySQL database operations
│   ├── generic_helper.py  # Utility functions (session ID extraction, etc.)
│   └── requirement.txt    # Python dependencies
├── Mr.Hungry/             # Dialogflow agent export
│   ├── agent.json
│   ├── intents/           # All Dialogflow intents
│   └── entities/          # Custom entities (food-item)
└── db/
    └── pandeyji_eatery.sql  # MySQL schema + seed data
```

---

## ✨ Features

- **New Order** — Start a fresh food order session
- **Add Items** — Add food items and quantities to the current order
- **Remove Items** — Remove specific items from the in-progress order
- **Complete Order** — Finalize the order, save it to the database, and receive a total price
- **Track Order** — Check the real-time status of an existing order by order ID
- **AI Fallback** — Unrecognized queries are handled by the Groq LLM (GPT-based model), which answers both restaurant-related and general questions

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| NLP / Chatbot | Dialogflow ES |
| Backend API | FastAPI + Uvicorn |
| AI Fallback | Groq API (`openai/gpt-oss-20b`) |
| Database | MySQL 8.x |
| Language | Python 3.10+ |

---

## ⚙️ Setup & Installation

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd FoodChatbotProjectFinal
```

### 2. Install Python Dependencies

```bash
cd backend_OpenAI
pip install -r requirements.txt
```

### 3. Set Up the MySQL Database

Import the provided SQL dump into your MySQL server:

```bash
mysql -u root -p < db/pandeyji_eatery.sql
```

This creates the `pandeyji_eatery` database with the following tables:
- `food_items` — Menu items and prices
- `orders` — Placed order records
- `order_tracking` — Delivery status per order

### 4. Configure Database Credentials

In `backend_OpenAI/db_helper.py`, update the connection settings:

```python
cnx = mysql.connector.connect(
    host="localhost",       # your DB host
    user="root",            # your DB username
    password="your_password",
    database="pandeyji_eatery"
)
```

### 5. Configure the Groq API Key

In `backend_OpenAI/main.py`, replace the hardcoded API key with your own:

```python
client = Groq(api_key="YOUR_GROQ_API_KEY")
```

> ⚠️ **Security Note:** Do not commit API keys to version control. Use environment variables or a `.env` file instead.

### 6. Run the FastAPI Server

```bash
cd backend_OpenAI
uvicorn main:app --reload
```

The server starts at `http://127.0.0.1:8000`.

### 7. Expose the Server with ngrok (for Dialogflow Webhook)

Dialogflow requires a publicly accessible HTTPS URL. Use [ngrok](https://ngrok.com/):

```bash
ngrok http 8000
```

Copy the generated HTTPS URL and set it as the **Fulfillment Webhook URL** in your Dialogflow console.

### 8. Import Dialogflow Agent

1. Open [Dialogflow Console](https://dialogflow.cloud.google.com/)
2. Create a new agent named **Mr. Hungry**
3. Go to **Settings → Export and Import → Restore from ZIP**
4. Upload the `Mr.Hungry/` folder (zip it first if needed)

---

## 🗄️ Database Schema

### `food_items`
| Column | Type | Description |
|---|---|---|
| `item_id` | INT (PK) | Unique item identifier |
| `name` | VARCHAR(255) | Food item name |
| `price` | DECIMAL(10,2) | Price per unit |

### `orders`
| Column | Type | Description |
|---|---|---|
| `order_id` | INT (PK) | Order identifier |
| `item_id` | INT (FK) | References `food_items` |
| `quantity` | INT | Number of units |
| `total_price` | DECIMAL(10,2) | Line total |

### `order_tracking`
| Column | Type | Description |
|---|---|---|
| `order_id` | INT (PK) | References `orders` |
| `status` | VARCHAR(255) | e.g., `in progress`, `in transit`, `delivered` |

### Stored Procedures & Functions
- `insert_order_item(food_item, quantity, order_id)` — Inserts an order line
- `get_total_order_price(order_id)` — Returns the total price of an order
- `get_price_for_item(item_name)` — Returns the unit price of a menu item

---

## 🍛 Menu

| Item | Price |
|---|---|
| Pav Bhaji | $6.00 |
| Chole Bhature | $7.00 |
| Pizza | $8.00 |
| Mango Lassi | $5.00 |
| Masala Dosa | $6.00 |
| Vegetable Biryani | $9.00 |
| Vada Pav | $4.00 |
| Rava Dosa | $7.00 |
| Samosa | $5.00 |

---

## 🔌 API Endpoint

### `POST /`

Dialogflow sends a webhook POST request to this endpoint after intent matching.

**Request Body (Dialogflow WebhookRequest format):**
```json
{
  "queryResult": {
    "intent": { "displayName": "order.add - context:ongoing-order" },
    "parameters": { "food-item": ["Pizza"], "number": [2] },
    "outputContexts": [...],
    "queryText": "I want 2 pizzas"
  }
}
```

**Response:**
```json
{
  "fulfillmentText": "So far you have: 2 Pizza. Do you need anything else?"
}
```

---

## 🤖 Dialogflow Intents

| Intent | Description |
|---|---|
| `Default Welcome Intent` | Greets the user |
| `Default Fallback Intent` | Routes to Groq AI for unknown queries |
| `new.order` | Starts a new order session |
| `order.add - context:ongoing-order` | Adds items to the current order |
| `order.remove - context:ongoing-order` | Removes items from the current order |
| `order.complete - context:ongoing-order` | Finalizes and saves the order |
| `track.order - context:ongoing-tracking` | Tracks an existing order by ID |

---

## 🚀 Deployment Notes

- Payment method: **Cash on Delivery**
- Estimated delivery time: **30–40 minutes**
- All order state is held **in-memory** per session; a production system should persist this to a database or cache (e.g., Redis)
