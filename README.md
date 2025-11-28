# 🐉 Dragon Sage — Food & Grocery Voice Shopping Assistant (Day 7)

**Dragon Sage** evolves into a smart **voice-based shopping assistant** capable of ordering groceries, snacks, ingredients, and prepared foods from a JSON-powered catalog.  
This assistant can interpret natural requests, manage a live cart, bundle ingredients for recipes, and save final orders to JSON files — just like a mini voice-driven quick-commerce app.

---

## 🎯 Features (Primary Goal – MVP)

### ✅ Catalog-Based Ordering
Dragon Sage loads a product catalog from `catalog.json`.  
Each item includes:
- name  
- category  
- price  
- unit / size  
- optional tags (vegan, gluten-free, etc.)

Example categories:
- Groceries  
- Snacks  
- Beverages  
- Prepared Food  
- Dairy  

Total catalog: **10–20 diverse items**.

---

### 🛒 Intelligent Cart Management
The agent keeps an in-session cart with:
- Item ID  
- Item name  
- Quantity  
- Unit price  
- Category  
- Notes (optional)

Supports:
- Add items  
- Remove items  
- Update quantities  
- List cart contents  
- Confirm all cart actions verbally

Example cart state:
```json
{
  "cart": [
    {"id": "bread_wholewheat", "name": "Whole Wheat Bread", "qty": 2, "unit_price": 45.0},
    {"id": "peanut_butter", "name": "Crunchy Peanut Butter 350g", "qty": 1, "unit_price": 199.0}
  ],
  "subtotal": 289.0
}
