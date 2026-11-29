# Errori Di Prezzo per Claude Code, Codex e Gemini CLI

Collega al tuo assistente da terminale le offerte e gli errori di prezzo dei negozi online italiani raccolti da
[Errori Di Prezzo](https://erroridiprezzo.it): ricerca, storico dei prezzi, confronto fra negozi, carrelli fino alla
spedizione gratuita e avvisi di prezzo.

Il pacchetto contiene il collegamento al server MCP `https://mcp.erroridiprezzo.it/` e tre skill (`find-deals`,
`free-shipping-cart`, `price-alerts`) che dicono all'assistente come usarlo bene. Al primo uso si apre il browser per
l'accesso (OAuth): serve un account Errori Di Prezzo gratuito, con Google, Apple o Telegram.

## Claude Code
```bash
claude plugin marketplace add Danny192/erroridiprezzo-plugin
claude plugin install erroridiprezzo@erroridiprezzo-plugins
```
File: `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json`, `skills/`.
Senza plugin: `claude mcp add --transport http erroridiprezzo https://mcp.erroridiprezzo.it/`.

## Codex
```bash
codex plugin marketplace add Danny192/erroridiprezzo-plugin
```
File: `plugin.json` e `mcp.json` alla radice (formato portatile), catalogo in `.agents/plugins/marketplace.json`, `skills/`.
Senza plugin: `codex mcp add erroridiprezzo --url https://mcp.erroridiprezzo.it/` e `codex mcp login erroridiprezzo`.

## Gemini CLI
```bash
gemini extensions install https://github.com/Danny192/erroridiprezzo-plugin
```
File: `gemini-extension.json`, `GEMINI.md`, `skills/`. Accesso: `/mcp auth erroridiprezzo`.

## Privacy e termini
- Privacy: https://erroridiprezzo.it/privacy
- Termini: https://erroridiprezzo.it/terms
- Supporto: info@erroridiprezzo.com

## Licenza
MIT (vedi `LICENSE`): riguarda i file di questo pacchetto, non il servizio Errori Di Prezzo.
