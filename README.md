# Fallen Monitor (runner pubblico gratuito)

Questo repo pubblico esegue i monitor marketplace senza consumare il credito GitHub Actions:
i runner standard dei repository pubblici sono gratuiti.

## Come funziona

- `.github/workflows/monitor-all.yml` gira ogni 5 minuti (`cron: */5 * * * *`).
- Scarica da `Oscuro86Bad/vinted-lavoro` (privato) gli script `vinted.ps1`, `subito.ps1`, `ebay.ps1`, `ebay-monitor.ps1`, `wallapop.ps1` usando il secret `TRIGGER_TOKEN`.
- Esegue i quattro monitor in sequenza e manda gli avvisi su Telegram.
- Le chiavi di ricerca continuano a essere gestite dall'app Fallen App e salvate nel repo privato: questo workflow le rilegge a ogni giro.

## Sicurezza

Nessun token è presente nei file. Tutte le credenziali stanno nei Secrets del repo:
`TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `EBAY_CLIENT_ID`, `EBAY_CLIENT_CERT`, `TRIGGER_TOKEN`.

I workflow del repo privato `vinted-lavoro` sono stati disattivati: non servono più e non consumano credito.