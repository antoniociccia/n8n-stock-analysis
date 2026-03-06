# Stock Analysis Bot - n8n + AI

Un workflow n8n che analizza automaticamente azioni ed ETF, genera segnali BUY/HOLD/SELL tramite AI e invia i report su Telegram.

## Cosa fa

1. **Raccoglie dati** da Yahoo Finance (prezzi, volumi, storico 1 anno)
2. **Calcola indicatori tecnici**: SMA 20/50/200, RSI(14), MACD, EMA, volume ratio, performance multi-timeframe
3. **Analizza il sentiment** dalle news via Google News RSS
4. **Genera un report** con raccomandazioni BUY/HOLD/SELL tramite LLM (via OpenRouter)
5. **Invia su Telegram** il report completo

## Architettura

```
Manual/Schedule Trigger
  → Define Symbols (azioni + ETF configurabili)
    → Yahoo Finance API (dati 1Y)
      → Calcolo indicatori tecnici (SMA, RSI, MACD, EMA)
        → Google News RSS (headline per simbolo)
          → Sentiment analysis (keyword-based)
            → Build prompt + LLM call (OpenRouter)
              → Telegram notification
```

## Simboli monitorati (default)

| Tipo | Simboli |
|------|---------|
| Azioni | AAPL, MSFT, GOOGL, AMZN, TSLA, NVDA, META |
| ETF | SPY, QQQ, VOO, VTI, ARKK, IWM, EEM, GLD, TLT |

Puoi modificarli nel nodo **Define Symbols** del workflow.

## Setup

### Prerequisiti

- Docker e Docker Compose
- Un account [OpenRouter](https://openrouter.ai/) (API key)
- Un bot Telegram (creato con [@BotFather](https://t.me/BotFather))

### 1. Clona il repo

```bash
git clone https://github.com/antoniociccia/n8n-stock-analysis.git
cd n8n-stock-analysis
```

### 2. Configura le variabili d'ambiente

```bash
cp .env.example .env
```

Modifica `.env` con i tuoi valori:

```env
GENERIC_TIMEZONE=Europe/Rome

OPENROUTER_API_KEY=sk-or-v1-...
TELEGRAM_BOT_TOKEN=123456:ABC...
TELEGRAM_CHAT_ID=123456789
```

### 3. Avvia

```bash
docker compose up -d
```

### 4. Importa il workflow

- Apri n8n (http://localhost:5678)
- Settings → Import from file → seleziona `local-files/workflow-stock-analysis.json`
- Attiva il workflow

## Stack

- **[n8n](https://n8n.io/)** - workflow automation (self-hosted via Docker)
- **[Yahoo Finance API](https://finance.yahoo.com/)** - dati di mercato
- **[Google News RSS](https://news.google.com/)** - headline per sentiment
- **[OpenRouter](https://openrouter.ai/)** - accesso a LLM per l'analisi AI
- **[Telegram Bot API](https://core.telegram.org/bots/api)** - notifiche

## Disclaimer

Questo progetto è un **esperimento educativo**. Non sono un consulente finanziario. Le analisi generate non costituiscono consigli di investimento. Fai sempre le tue ricerche prima di prendere decisioni finanziarie.

## Trademark & Copyright Notice

n8n, Docker, OpenRouter, Yahoo Finance, Google News e Telegram sono marchi registrati dei rispettivi proprietari. Questo progetto non è affiliato, sponsorizzato o approvato da nessuna di queste aziende.

## License

MIT
