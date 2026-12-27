# Microcélula — estado atual medido (2026-12-26)

O que é: cérebrozinho de 1KB, placa de silício fotônica virtual das
conversas antigas (DeepSeek "Corte fio vermelho", Z.ai). Estado medido
menor que o esperado: 242 bytes no trecho Nossa Nuvem, 69–77 bytes no
zbit rio/fumaça, 174 bytes no gibi, 83–102 bytes na microcélula atual.
Decide CALADO/OBSERVA/AVISA/QUARENTENA com selo de quem mediu; sem selo ou
valor inválido = quarentena sem aprender. Ideia original de Alesson: rodar
na fibra óptica (luz trabalhando, sem data center); fibra tem dono/acesso,
então as nuvens grátis viraram os cabates de hoje.

## Prova local 2026-12-26
Núcleo JS único sem dependência, 6 adaptadores (Cloudflare, Render, Vercel,
Oracle, GitHub, Neon), mesmos 7 vetores verdes nos 6, estado máx. 102/242
bytes, latência local 9–71 µs/decisão. Vetores sintéticos, adaptadores
simulados — não é campo.

## Prova viva 2026-12-26 (grátis, sem cartão)
- Cloudflare Worker: https://microcelula.abreu-tech-contabilidade.workers.dev/
  Fiocruz PM2,5 80 = AVISA selo oficial 83 bytes; sem selo = QUARENTENA;
  PM2,5 10 = CALADO 82 bytes; GET 0,27–0,83s daqui, borda Fortaleza.
  Sem KV: estado em memória do isolate, pode zerar.
- Render: https://microcelula.onrender.com/ AVISA 95 bytes; GET 0,78s;
  POST acordando 58s (free dorme ~15 min).
- Vercel: https://microcelula.vercel.app/api/microcelula AVISA 83 bytes.
- Repo público: github.com/abreutechcontabilidade-web/microcelula-nuvens
- Teste massivo Cloudflare 100 chamadas/20 paralelas: 78 ok, 22 erro
  rede/limite daqui em 4,25s — investigar, não esconder.

## Vereditos do consórcio 2026-12-26 (independentes)
- Z.ai 4/10, DeepSeek 4/10, Claude 4/10 — convergência: falta modelo de
  autoridade; Cloudflare única fonte de verdade do estado (Durable Object
  na sugestão DeepSeek/Claude), Render/Vercel réplicas/leitura, seq/versão
  + hash encadeado, selo assinado com timestamp+nonce anti-replay, chave
  do selo fora das réplicas. Dola/Maritaca: consulta disparada, resposta
  pendente de registro. Muse: concorda, mantendo as três como bancada de
  divergência declarada, nunca chamada de produção.

## Próximo passo candidato (decisão de Alesson)
Comparar hash/latência nas três nuvens agora e após 20 min (Claude);
declarar autoridade Cloudflare + seq + selo assinado (Z.ai/DeepSeek);
depois replicar Oracle/Neon só com sim dele.
