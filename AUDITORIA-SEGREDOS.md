# Auditoria de segredos — 2026-12-26

Grep sobre todos os .md do pacote procurando: chaves `sk-`, tokens GitHub
(`ghp_`, `github_pat_`), AWS `AKIA`, blocos `-----BEGIN`, `Bearer ...`,
atribuições `api_key/token/password/senha = valor`, CPF formatado, links
de pagamento `mpago.la` e e-mails.

Resultado: **sem achados**. Nenhum segredo, token, dado financeiro, e-mail
ou conversa íntima/familiar no pacote. Segredos expostos no passado são
citados só pela existência. PDFs viewport não incluídos nem citados como
integrais. Pacote **não publicado** — publicação só com sim de Alesson.
