# 🤖 Telegram Image Bot — Automação com N8N + IA

Bot de Telegram que gera imagens a partir de texto, usando IA para melhorar o prompt do usuário antes da geração.

## Como funciona

```
Usuário envia texto no Telegram
        ↓
Telegram Trigger (N8N)
        ↓
Enhance Prompt — Gemini 2.5 Flash transforma o texto em prompt detalhado
        ↓
Extract Prompt — node Code (JS) extrai o texto da resposta da API
        ↓
Generate Image — Pollinations.AI gera a imagem a partir do prompt
        ↓
Send Photo — bot envia a imagem de volta no Telegram
```

## Stack

- **N8N** — orquestração do workflow (No-Code/Low-Code)
- **Telegram Bot API** — interface de entrada e saída
- **Google Gemini 2.5 Flash** — enriquecimento de prompt via IA generativa
- **Pollinations.AI** — geração de imagem (usado por não exigir API key e por Gemini Image não estar disponível no Brasil)
- **JavaScript** — parsing de resposta de API (node Code)

## Por que esse projeto

Construído para aplicar automação de processos end-to-end: do gatilho (mensagem do usuário) até a entrega final, sem intervenção manual, integrando múltiplas APIs externas em um único pipeline.

## Workflow

O JSON exportado do N8N está em [`Telegram AI Image Bot - Pollinations.json`](./Telegram%20AI%20Image%20Bot%20-%20Pollinations.json) — pode ser importado diretamente em qualquer instância N8N (Settings → Import from File).

> Nota: o JSON exportado contém apenas a estrutura do workflow. Credenciais (tokens de API) não são incluídas e precisam ser configuradas separadamente na sua instância N8N.

## Autor

Matheus Ricci dos Santos — [LinkedIn](https://linkedin.com/in/matheus-ricci-santos/)
