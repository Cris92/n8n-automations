# Get RSS Feed News

Automazione n8n per raccogliere notizie da feed RSS multipli, generare un riepilogo con AI e inviarlo via email.

## 📋 Descrizione

Questo workflow raccoglie quotidianamente articoli da diversi feed RSS tech, filtra le notizie pubblicate il giorno precedente, genera un riepilogo HTML strutturato utilizzando GitHub Copilot e lo invia via email.

## ✨ Funzionalità

- **Raccolta Multi-Feed**: Monitora più feed RSS contemporaneamente (TechCrunch, CaveLab, PixelRobot)
- **Filtro Temporale**: Seleziona solo le notizie pubblicate ieri (timezone Europe/Rome)
- **Generazione AI**: Utilizza GitHub Copilot per creare riepiloghi intelligenti
- **Email HTML**: Invia report formattati con:
  - Riassunto completo (6-8 punti chiave)
  - Tabella dettagliata con tutte le notizie
- **Gestione Errori**: Fallback automatico se non ci sono notizie

## 🔧 Configurazione

### Prerequisiti

- Istanza n8n funzionante
- Credenziali SMTP configurate
- Accesso SSH al server Copilot (per generazione AI)
- Script `recap_feed.sh` installato su `/opt/copilot/scripts/`

### Feed RSS Monitorati

- **TechCrunch**: https://techcrunch.com/feed/
- **PixelRobot**: http://pixelrobots.co.uk/feed
- **CaveLab**: http://blog.cavelab.dev/index.xml

### Credenziali Necessarie

1. **SMTP**: Per l'invio delle email
2. **SSH**: Accesso al server Copilot

## ⚙️ Componenti

- **Schedule Trigger**: Esecuzione giornaliera alle 00:31
- **RSS Feed Read** (x3): Raccolta articoli dai feed
- **Edit Fields** (x4): Normalizzazione dati feed
- **Merge**: Unione articoli da tutti i feed
- **Code (JavaScript)**: Filtro temporale e preparazione prompt
- **If**: Condizione per chiamata Copilot
- **SSH**: Esecuzione script AI
- **Email Send**: Invio riepilogo

## 🚀 Utilizzo

1. Importa il file `workflow.json` in n8n
2. Configura le credenziali SMTP e SSH
3. Personalizza gli indirizzi email nei parametri del nodo "Send email"
4. Attiva il workflow
5. Il riepilogo verrà inviato automaticamente ogni mattina alle 00:31

## 📖 Articolo Completo

Per maggiori dettagli sull'implementazione e il funzionamento di questa automazione, leggi l'articolo completo:

**[Automating News with n8n and Copilot](https://cristiancaiazzo.com/blog/automating-news-with-n8n-and-copilot)**

## 📝 Note

- Il workflow utilizza il timezone **Europe/Rome**
- Le notizie vengono filtrate in base alla data di pubblicazione del giorno precedente
- In assenza di notizie, viene inviata un'email con messaggio di fallback
- Il JavaScript nel nodo "Code" gestisce la normalizzazione delle date cross-timezone

## 🏷️ Tags

`News`, `RSS`, `AI`, `Automation`, `Email`
