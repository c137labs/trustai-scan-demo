# TrustAI Scan — Demonstração

Amostra interativa do **TrustAI Scan**: você passa o scan na porta de um endpoint, o produto
**identifica** o agente de IA e o **classifica** (descrição, proprietário, área responsável,
índice de risco 0–100), o owner completa os campos e o agente entra no **inventário
centralizado**.

> Demonstração com **dados sintéticos** — nenhuma rede ou endpoint real é tocado.

Aplicação estática de página única (HTML/JS, sem backend). A camada de API está isolada no
código (`TrustAIScanAPI`), pronta para ser substituída por chamadas HTTP reais no produto.

## Rodar localmente

Abra `index.html` no navegador — não precisa instalar nada.

## Deploy

Site estático: o deploy serve a raiz do repositório (`index.html`).
