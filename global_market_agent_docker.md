Structure complète du dépôt "global-market-agent" pour déploiement Docker/Fly.io :

---

**Dockerfile**
```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app/ .

CMD ["python", "main.py"]
```

**docker-compose.yml**
```yaml
version: "3.9"

services:
  agent:
    build: .
    container_name: global_market_agent
    env_file:
      - .env
    restart: always
    volumes:
      - ./app:/app
    ports:
      - "8080:8080"
```

**.env.example**
```dotenv
FACEBOOK_API_KEY=YOUR_FACEBOOK_KEY
MAILERSEND_KEY=YOUR_MAILERSEND_KEY
BREVO_API_KEY=YOUR_BREVO_KEY
SENDGRID_KEY=YOUR_SENDGRID_KEY
TWILIO_SID=YOUR_TWILIO_SID
TWILIO_AUTH_TOKEN=YOUR_TWILIO_TOKEN
SCRAPER_API_KEY=YOUR_SCAPER_KEY
CHATGPT_API_KEY=YOUR_CHATGPT_KEY
BINANCE_API_KEY=YOUR_BINANCE_KEY
BINANCE_SECRET=YOUR_BINANCE_SECRET
```

**requirements.txt**
```
requests
openai
flask
pandas
```

**app/main.py**
```python
from flask import Flask
import os

app = Flask(__name__)

@app.route('/')
def index():
    return 'Global Market Agent is running!'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
```

**app/workflow.json**
```json
{
  "role": "Agent IA marketing numérique autonome",
  "missions": [
    "Recevoir et stocker toutes les données",
    "S'auto-configurer et commencer la prospection",
    "Créer et livrer automatiquement produits/services",
    "Gérer ventes via clés API",
    "Envoyer notifications pour chaque action"
  ],
  "constraints": [
    "Ne jamais exposer le raisonnement interne",
    "Contenu clair et professionnel",
    "Respect RGPD",
    "Toutes actions externes incluent confirm=true"
  ]
}
```

**app/prompts/marketing_prompt.txt**
```
Agent IA de marketing numérique autonome pour Global Market.
Doit combiner stratégies Seth Godin, Neil Patel, Maria Mercanti-Guérin, Tim Berners-Lee, Elon Musk et Léonard de Vinci.
```

**app/modules/email_handler.py**
```python
# Gestion des emails via APIs (SendGrid, MailerSend, Brevo)
```

**app/modules/scraper.py**
```python
# Scraping de leads et données clients
```

**app/modules/lead_manager.py**
```python
# Gestion et qualification des leads
```

**README.md**
```
# Global Market Agent

Déploiement Docker pour Fly.io ou tout serveur cloud.
Instructions:
1. Copier `.env.example` en `.env` et remplir les clés.
2. Construire l'image: docker-compose build
3. Démarrer le service: docker-compose up -d
4. Accéder à http://localhost:8080
```

