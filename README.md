# 🃏 Card Collection API (Experiment 4B)

A simple RESTful Express.js API for managing a card collection with **full CRUD operations** and **pagination**. Built using a clean **layered architecture** (Routes → Controller → Service → Model) with an **in-memory datastore**.

---

## 🚀 Features

- **📋 Full CRUD**: Create, Read, Update, Delete cards
- **📄 Pagination**: `?page=1&limit=10` query parameters
- **🏗️ Clean Layers**: Routes → Controller → Service → Model
- **🌐 CORS Ready**: Works with any frontend
- **📊 Rich JSON**: Page metadata, counts, navigation links

---

## 🛠️ Tech Stack

```
-  Node.js
-  Express.js (ES Modules)  
-  pnpm (package manager)
-  nodemon (development)
-  In-memory array (database)
```

---

## 📂 Project Structure

```
4b-me/
├── index.js                 # 🚪 Server entry point
├── package.json            # 📦 Dependencies + scripts
├── controllers/
│   └── card.controller.js  # 🎮 Request/response handlers
├── models/
│   └── card.model.js       # 💾 In-memory data store
├── routes/
│   └── card.routes.js      # 🛤️ API route definitions
├── services/
│   └── card.service.js     # ⚙️ Business logic + pagination
└── .gitignore              # 🗑️ Git exclusions
```

---

## 🧪 Installation & Setup

```bash
# Clone project
git clone <your-repo-url>
cd 4b-me

# Install dependencies
pnpm install

# Start development server
pnpm dev
```

**✅ Server runs at: `http://localhost:3000`**

---

## 🌐 API Endpoints

| Method  | Endpoint        | Description                | Parameters              |
|---------|-----------------|----------------------------|-------------------------|
| `GET`   | `/cards`        | List cards (paginated)     | `?page=1&limit=10`     |
| `GET`   | `/cards/:id`    | Get single card            | `id` (number)          |
| `POST`  | `/cards`        | Create new card            | JSON body              |
| `PUT`   | `/cards/:id`    | Update existing card       | `id` + JSON body       |
| `DELETE`| `/cards/:id`    | Delete card                | `id` (number)          |

---

## 📋 Example Requests & Responses

### **1. List Cards (Pagination)**

```bash
GET http://localhost:3000/cards?page=1&limit=5
```

```json
{
  "totalCards": 3,
  "totalPages": 1,
  "currentPage": 1,
  "limit": 5,
  "cards": [
    {
      "id": 1718367859923,
      "suit": "diamonds",
      "value": "queen", 
      "collection": "royal"
    }
  ]
}
```

### **2. Create Card**

```bash
POST http://localhost:3000/cards
Content-Type: application/json
```

```json
{
  "suit": "hearts",
  "value": "ace",
  "collection": "classic"
}
```

**Response:** `201 Created` + new card with `id`

### **3. Single Card**

```bash
GET http://localhost:3000/cards/1718367859923
```

### **4. Update Card**

```bash
PUT http://localhost:3000/cards/1718367859923
Content-Type: application/json
```

```json
{
  "suit": "spades",
  "value": "king"
}
```

### **5. Delete Card**

```bash
DELETE http://localhost:3000/cards/1718367859923
```

**Response:** `204 No Content`

---

## 🧠 Card Data Structure

```json
{
  "id": 1718367859923,      // Timestamp-based unique ID
  "suit": "diamonds",       // hearts, diamonds, spades, clubs
  "value": "queen",         // ace, 2-10, jack, queen, king
  "collection": "royal"     // classic, royal, special, etc.
}
```

---

## 🔄 Architecture Flow

```
GET /cards request flows through:

📍 routes/card.routes.js     → Matches URL + method
📍 controllers/card.controller → Reads query params  
📍 services/card.service     → Applies pagination logic
📍 models/card.model         → Returns data array
📍 controller                → Formats JSON response
📍 route                     → Sends to client
```

---

## 🧑‍💻 Key Implementations

### **Pagination Logic**
```js
const startIndex = (page - 1) * limit;
const paginatedCards = cards.slice(startIndex, startIndex + limit);
```

### **Error Handling**
```
-  404: Card not found
-  400: Missing required fields  
-  201: Card created successfully
-  204: Card deleted successfully
```

---

## ⚙️ NPM Scripts

```bash
pnpm dev     # 👨‍💻 Development (nodemon auto-restart)
pnpm start   # 🚀 Production (plain node)
```

---

## 🧪 Testing Tools

1. **Thunder Client** (VS Code extension - recommended)
2. **Postman** 
3. **curl** (terminal)

**Quick test flow:**
```
1. GET /cards              # List initial cards
2. POST /cards             # Add new card  
3. GET /cards?page=2       # Test pagination
4. PUT /cards/:id          # Update card
5. DELETE /cards/:id       # Delete card
```

---

## 📈 Complete Test Workflow

```
1️⃣ Start → GET /cards → [1 sample card]
2️⃣ POST 3 cards → hearts/ace, spades/king, clubs/10
3️⃣ GET /cards?page=1&limit=2 → first 2 cards
4️⃣ PUT /cards/[ID] → change suit to "joker"
5️⃣ DELETE /cards/[ID] → cleanup
```

---

## 🚀 Future Enhancements

- **Database**: MongoDB, PostgreSQL, SQLite
- **Validation**: Joi or Zod schemas
- **Auth**: JWT tokens + middleware
- **Docs**: Swagger/OpenAPI spec
- **Monitoring**: Logging + rate limiting

---
