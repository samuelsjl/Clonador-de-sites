# Clonador de Site — Vercel

Projeto separado do Painel de Automação Instagram WhatsApp.

- Artefato Muse: slug `clonador-de-site` (página estática, arquivo único `index.html`)
- Projeto Vercel: `clonador-de-site`
- Deploy: produção, arquivo único estático, sem build e sem banco.
- Acesso: tela de chave única, a mesma do painel. A chave não está escrita neste README nem no código em texto claro — a verificação no cliente usa o mesmo mecanismo de hash já usado no artefato.
- Funções: colar URL pública, clonar com 9 tentativas (direto, proxies/cache, Wayback), recriar do zero se bloquear, baixar ZIP, copiar HTML/CSS/JS completo, lista de sites clonados salvos com preview, botão Sair.

## Repositório GitHub

O repositório ainda não foi criado: a criação via ferramenta do GitHub falha com 403 ("Resource not accessible by integration") — a integração não tem permissão para criar repositórios, mesmo com acesso a todos os repositórios liberado. O deploy na Vercel foi feito por envio direto do arquivo, sem Git.

Passo manual para ligar ao Git (quando o Samuel criar o repo):
1. Criar o repositório manualmente em github.com/new, nome `clonador-de-site`, privado.
2. Enviar `index.html` deste diretório para a branch `main`.
3. Ligar o projeto Vercel `clonador-de-site` a `samuelsjl/clonador-de-site` (ou criar o projeto via Git).

## Limite conhecido

A lista de sites clonados salvos fica só enquanto a página estiver aberta neste aparelho; fechar/recarregar limpa a lista. Para guardar para sempre, baixar o ZIP do clone.
