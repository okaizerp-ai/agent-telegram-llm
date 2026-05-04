# 🤖 Agent IA Telegram × Ollama × n8n

Agent conversationnel IA déployé sur Telegram, propulsé par un LLM local (Ollama) et orchestré via n8n. **100% local, zéro cloud, zéro coût.**

---

## 📐 Architecture

```
Utilisateur (Telegram)
        ↓
   Bot Telegram
        ↓
     ngrok (tunnel HTTPS)
        ↓
    n8n (orchestration)
        ↓
   Ollama (LLM local)
        ↓
   Réponse Telegram
```

## 🛠️ Stack technique

| Composant | Technologie |
|-----------|------------|
| Orchestration | n8n |
| LLM local | Ollama (llama3.2) |
| Interface | Telegram Bot API |
| Tunnel HTTPS | ngrok |
| Infrastructure | Docker Compose |

## ⚙️ Pipeline n8n (5 nœuds)

1. **Telegram Trigger** — écoute les messages entrants via webhook
2. **Extraire message** — parse le payload Telegram, extrait `chat_id` et `user_message`
3. **Ollama HTTP Request** — POST vers `http://ollama:11434/api/chat` avec le message utilisateur
4. **Parser réponse** — extrait le texte généré par le LLM (`message.content`)
5. **Envoyer réponse Telegram** — renvoie la réponse via `sendMessage`

## 🚀 Installation & Déploiement

### Prérequis

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [ngrok](https://ngrok.com/) (compte gratuit)
- Un bot Telegram créé via [@BotFather](https://t.me/botfather)

### 1. Cloner le repo

```bash
git clone https://github.com/jb-truffier/agent-telegram-llm.git
cd agent-telegram-llm
```

### 2. Lancer l'infrastructure Docker

```bash
docker compose up -d
```

### 3. Télécharger le modèle LLM

```bash
docker exec ollama ollama pull llama3.2
```

### 4. Exposer n8n via ngrok

```bash
ngrok http 5678
```

Copie l'URL HTTPS générée (ex: `https://xxx.ngrok-free.app`)

### 5. Enregistrer le webhook Telegram

```
https://api.telegram.org/botTON_TOKEN/setWebhook?url=https://xxx.ngrok-free.app/webhook/TON_WEBHOOK_ID
```

### 6. Importer le workflow n8n

- Ouvre n8n sur `http://localhost:5678`
- Importe le fichier `workflow/agent_telegram_ollama.json`
- Configure les credentials Telegram (token BotFather)
- Publie le workflow

## 📁 Structure du projet

```
agent-telegram-llm/
├── docker-compose.yml          # Infrastructure complète
├── workflow/
│   └── agent_telegram_ollama.json  # Workflow n8n importable
└── README.md
```

## 📊 Performances

| Métrique | Valeur |
|----------|--------|
| Latence moyenne | ~3 secondes |
| Modèle | llama3.2 (2GB) |
| Coût | 0€ |
| Dépendances cloud | Aucune |

## 🔧 Personnalisation

Pour changer le comportement de l'agent, modifie le `system prompt` dans le nœud HTTP Request :

```json
{
  "role": "system",
  "content": "Tu es un assistant spécialisé en Data Science..."
}
```

Pour utiliser un modèle différent :

```bash
docker exec ollama ollama pull mistral
```

Puis change `"model": "llama3.2"` par `"model": "mistral"` dans le workflow.

## 👤 Auteur

**Jean-Baptiste Truffier**  
Étudiant Bachelor IA — IPSA Toulouse  
[LinkedIn](https://www.linkedin.com/in/jean-baptiste-truffier) | [GitHub](https://github.com/jb-truffier)
