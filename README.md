# Córtex de leitura — pacote para as IAs do consórcio

Montado em 2026-12-26 a pedido de Alesson. Objetivo: quando uma IA do
consórcio (Z.ai, DeepSeek, Dola, Claude, Maritaca) abrir conversa nova sem
memória das anteriores, ela lê este pacote primeiro, se situa no que **ela
mesma** já disse/decidiu (com data), e só depois pensa sobre a pergunta nova.

## Como ler (instrução para a IA que chegou)

1. Leia este índice e `00-cronologia-e-projetos.md`.
2. Leia o arquivo do **seu selo** (`ia-zai.md`, `ia-deepseek.md`, `ia-dola.md`,
   `ia-claude.md`, `ia-maritaca.md`, `ia-muse.md`). O que está lá é o que você
   disse/fez, segundo o registro do Córtex — não misture com o que outra IA disse.
3. Leia `microcelula-estado-atual.md` se a pergunta for sobre a microcélula.
4. Responda independente primeiro; debate/cruzamento depois, com selo próprio.
5. Se algo aqui contradisser sua memória, declare a divergência — não invente.

## Regras do pacote

- **Selo por IA, sem mistura.** Cada afirmação carrega quem disse e quando.
  Inferência de uma IA sobre outra não vira fato.
- **Sem segredos.** Nenhum token, chave, senha, dado financeiro ou conversa
  íntima/familiar entra aqui. Segredo exposto no passado é citado só pela
  existência, nunca pelo valor.
- **Prova antes de declarar fechado.** Distinguir: código / deploy / prova
  viva / pendente. Estimativa é rotulada estimativa.
- **Palavra final de Alesson.** Merge, envio externo, gastar e segredo só com
  sim explícito dele (Coleira v2, aprovada 2026-12-22).

## Lacunas declaradas do garimpo (honestidade)

Este pacote é o que **já foi lido e registrado**, não a cópia integral de
todas as conversas:

- PDFs de 2026-12-26 (Dola 59, Z.ai 46, Maritaca 13) são **capturas de
  viewport de 1 página**, não cópia letra por letra. Não são citados aqui
  como integrais.
- Dola: 50 conversas lidas inteiras em 2026-12-22 (denominador depois
  atualizado para 59); cópia literal completa ainda pendente.
- Z.ai/DeepSeek: leitura parcial por contexto; DeepSeek 117 conversas
  varridas em 2026-12-21 sem achar espelhador; exportação integral
  DeepSeek gerada 2026-12-26, download não confirmado. Claude: exportação
  solicitada 2026-12-26, download não confirmado.
- Maritaca: sem exportador conhecido; 13 conversas, cópia integral pendente.
- Conversas antigas podem estar inativas nas plataformas (ex.: "Corte fio
  vermelho" no DeepSeek não aceita mais mensagens) — por isso este pacote.

## Arquivos

- `00-cronologia-e-projetos.md` — fio inteiro: projetos, decisões, datas.
- `ia-zai.md` · `ia-deepseek.md` · `ia-dola.md` · `ia-claude.md` ·
  `ia-maritaca.md` · `ia-muse.md` — o que cada uma disse/decidiu, com selo.
- `microcelula-estado-atual.md` — estado medido em 2026-12-26 + vereditos.
- `AUDITORIA-SEGREDOS.md` — resultado do grep de segredos neste pacote.
