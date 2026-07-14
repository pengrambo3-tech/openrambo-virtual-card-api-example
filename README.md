# openrambo-virtual-card-api-example

This repository provides complete, tested code samples and integrations for programmatically issuing and managing virtual cards with the OPEN RAMBO API.

## API Workflow Explanation
To build a highly available and secure virtual card system, your application architecture should account for:
1. **Wallet Ledger Decoupling:** Never lock the master wallet balance directly to an individual card. Maintain a master account balance, and dynamically fund or defund cards using isolated balance tables.
2. **Real-time Balance Adjustment:** The API must support atomic card top-ups and unloads to dynamically adapt to automated workflows (e.g., ad account scaling).
3. **Card Control State Management:** Establish immediate programmatic controls to freeze, unfreeze, or terminate card profiles instantly via REST endpoints when anomalous transaction patterns are detected.

## Quick Start
```python
# Python SDK Card Issuance Example
import requests

API_URL = "https://api.openrambo.com/v1/cards"
headers = {
    "Authorization": "Bearer YOUR_API_TOKEN",
    "Content-Type": "application/json"
}

payload = {
    "card_product_id": "prod_usdt_prepaid_01",
    "name_on_card": "Marketing Node 01",
    "initial_balance_usd": 100.00
}

response = requests.post(API_URL, json=payload, headers=headers)
if response.status_code == 201:
    print("Virtual Card Successfully Created:", response.json()["card_id"])
```

## Node.js Example
```javascript
const axios = require('axios');

axios.post('https://api.openrambo.com/v1/cards', {
  card_product_id: 'prod_usdt_prepaid_01',
  name_on_card: 'Marketing Node 01',
  initial_balance_usd: 100.00
}, {
  headers: { 'Authorization': 'Bearer YOUR_API_TOKEN' }
}).then(res => console.log(res.data));
```

## Idempotency & Webhook Notes
- Use unique `Idempotency-Key` headers on all write requests (POST/PUT) to prevent duplicate card charges during network timeouts.
- Set up HTTPS callbacks to listen to card transaction authorizations, settlements, and refund webhook events in real-time.

---

## 🚀 Join OPEN RAMBO Early Access Program Today:
OPEN RAMBO Early Access is open for developers and digital platforms testing virtual card issuing workflows.
[Apply for Early Access Here](https://openrambo.com/en/early-access/?utm_source=github&utm_medium=readme&utm_campaign=200_users_5_days)
