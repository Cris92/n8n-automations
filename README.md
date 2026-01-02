# n8n Automations

Raccolta delle mie automazioni n8n per vari casi d'uso.

## 📁 Struttura

```
n8n-automations/
├── workflows/
│   └── get-rss-feed-news/
│       ├── workflow.json
│       └── README.md
└── README.md
```

## 🔧 Workflows

### [Get RSS Feed News](./workflows/get-rss-feed-news/)

Automazione per raccogliere notizie da feed RSS multipli, generare riepiloghi con AI e inviarli via email.

**Caratteristiche:**
- Raccolta da feed RSS multipli
- Filtro temporale intelligente
- Generazione riepiloghi con GitHub Copilot
- Invio email HTML formattate

**Articolo:** [Automating News with n8n and Copilot](https://cristiancaiazzo.com/blog/automating-news-with-n8n-and-copilot)

## 🚀 Come Usare

1. Naviga nella cartella del workflow che ti interessa
2. Importa il file `workflow.json` nella tua istanza n8n
3. Configura le credenziali necessarie
4. Personalizza i parametri secondo le tue esigenze
5. Attiva il workflow

## 📝 Note

Ogni workflow ha la propria documentazione nella rispettiva cartella con:
- Descrizione dettagliata
- Requisiti e prerequisiti
- Istruzioni di configurazione
- Link ad articoli di approfondimento

## 📄 Licenza

Questi workflow sono forniti as-is per scopi educativi e di riferimento.
