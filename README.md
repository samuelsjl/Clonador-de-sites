# Clonador de Site — Vercel

Projeto separado do Painel de Automação Instagram WhatsApp.

- Artefato Muse: slug `clonador-de-site` (página estática, arquivo único `index.html`)
- Projeto Vercel: `clonador-de-site`
- Deploy: produção, arquivo único estático, sem build e sem banco.
- Acesso: tela de chave única, a mesma do painel. A chave não está escrita neste README nem no código em texto claro — a verificação no cliente usa o mesmo mecanismo de hash já usado no artefato.
- Funções: colar URL pública, clonar com 9 tentativas (direto, proxies/cache, Wayback), recriar do zero se bloquear, baixar ZIP, copiar HTML/CSS/JS completo, lista de sites clonados salvos com preview, botão Sair.

## Repositório GitHub

Repositório: `samuelsjl/Clonador-de-sites`, branch `main`.
Projeto Vercel `clonador-de-site` ligado a este repositório, para futuras edições publicarem via Git.

## Limite conhecido

A lista de sites clonados salvos fica só enquanto a página estiver aberta neste aparelho; fechar/recarregar limpa a lista. Para guardar para sempre, baixar o ZIP do clone.
