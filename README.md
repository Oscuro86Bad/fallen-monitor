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

## Aggiornamento 2026-11-28

Il workflow ha due job:

- `monitor`: scarica gli script dal repo privato, esegue Vinted/Subito/eBay/Wallapop e salva lo stato in cache.
- `loop`: parte solo dopo `monitor`, attende ~4 minuti e genera il run successivo con una dispatch. Separandolo dal job dei monitor, la cache viene sempre salvata prima del riavvio.

Il cron `*/5 * * * *` resta come fallback: il ritmo reale e' garantito dal loop (~4-5 minuti). Tutto gira su runner pubblici standard, quindi senza consumo di credito GitHub Actions.