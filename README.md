# Dotto

> **In breve.** Un assistente per scrivere la tesi. Carichi le tue fonti (PDF e Word), lui le divide in pezzi e le rende ricercabili; poi ci chatti e risponde basandosi sui tuoi documenti, citando ogni volta da quale file viene l'informazione. Le citazioni utili si possono salvare.
>
> **A che punto è:** funzionante, ma senza login e quindi non pensato per un uso pubblico. La revisione in [AUDIT.md](AUDIT.md) lo considera non pronto per un uso pubblico. Ultimo lavoro: marzo 2026.

## Avvio

Servono Node.js, un progetto [Supabase](https://supabase.com) e una chiave Anthropic.

1. Crea le tabelle eseguendo in ordine i file di `supabase/migrations/` nel progetto Supabase.
2. Copia `.env.example` in `.env` e compila i valori. Restano solo sul server: non finiscono mai nella pagina.
3. Avvia:

```bash
npm install
npx vercel dev
```

`npm run dev` avvia solo l'interfaccia, senza le funzioni in `api/`, quindi senza chat né caricamento file.

## Come è fatto

| Parte | Cosa fa |
|---|---|
| `src/` | L'interfaccia (React + Vite): libreria delle fonti, chat, citazioni salvate, impostazioni |
| `src/lib/pdf-parser.ts` | Estrae il testo da PDF e Word, pagina per pagina |
| `api/` | Funzioni serverless per Vercel: file, ricerca, chat con Claude, sessioni, citazioni |
| `api/_lib/` | Divisione in pezzi del testo, ricerca full-text e collegamento a Supabase |
| `supabase/migrations/` | Struttura del database e ricerca full-text |
| `docs/tasks/` | Piano di lavoro della gestione file su Supabase |
