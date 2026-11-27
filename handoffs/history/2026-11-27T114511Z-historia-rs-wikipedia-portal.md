# Handoff — 2026-11-27 — Nossa história: carrossel inema.tds v2 com fotos reais, aguardando OK

## Projeto e escopo
wikipedia-criate (~/projetos/wikipedia-criate); trabalho também em ~/projetos/portal e ~/projetos/carrossel-inema. O Nei pediu para contar a história da tecnologia gratuita no RS (rascunho na Wikipédia + página Nossa história no portal) e depois um carrossel para o inema.tds, enviado no v3 para aprovação, usando as fotos reais dele do Google Fotos.

## Objetivo atual
Carrossel "Nossa história" v2 (11 imagens no feed + 3 stories, com fotos reais) aprovado pelo Nei e subido no Metricool do inema.tds. Pronto = Nei aprova a v2 → `scripts/publicar.sh` sobe como rascunho (ou ao vivo, se ele mandar).

## Estado aceito
- [confirmed] Rascunho v2 da biografia no ar na Wikipédia — arquivo: `rascunhos/nei-maldaner-v2.wiki`
- [confirmed] Nossa história PT/EN/ES no portal — evidência: commits 8681db7, 2358f81, 27e0d7f em ~/projetos/portal (push feito)
- [confirmed] Carrossel v2 renderizado e enviado no v3 (msgs 1308–1320) — arquivo: ~/projetos/output/carrossel-inema/2026-11-27-nossa-historia/slides/ — teste: checa.py → 0 erro, 1 aviso (falso positivo: assunto por extenso na capa)
- [confirmed] Fotos reais tiradas do Google Fotos do Nei: palestra SISNEMA 18/3/2011 (2 fotos) e recorte "Eventos da Sisnema reúnem 10 mil" (2012) — arquivo: ~/projetos/output/carrossel-inema/2026-11-27-nossa-historia/fotos/
- [confirmed] carrossel-inema: `capa.foto` (foto real ao fundo + título tipográfico), etiqueta da marca no topo, regra no PERFIL — evidência: commits fbdd7c7, b164208, 53472cc (push feito)
- [confirmed] Recorte de 2012 anotado no dossiê — evidência: commit 1598cab

## Proposto / tentado, não confirmado
- [unverified] Rascunho ANTIGO (v1, capa gerada pelo Codex) continua no Metricool inema.tds: 4 posts (carrossel + 3 stories) em 27/11 06:44 — links em ~/projetos/output/carrossel-inema/2026-11-27-nossa-historia/publicado.txt
- [?] Quem é o palestrante das fotos de 2011 — não nomeado no carrossel; o Google Fotos marcou o rosto do Nei numa delas

## Decisões
- Post de história real usa foto real do Nei, nunca cena de IA — crítica do Nei, gravada no PERFIL.md do carrossel-inema e em ~/projetos/wifi/revisor-falhas.md
- CTA sem "comenta PALAVRA" (regra D20): pergunta "Quem te ensinou tecnologia de graça pela primeira vez?" + "grátis no inema.club"; palavra do fecho = GRÁTIS
- Números do portal INEMA atribuídos ao próprio portal; repositórios "mais de 900"

## Não fazer (restrições e travas)
- Não postar ao vivo nem subir a v2 no Metricool sem OK do Nei — fonte: ~/projetos/carrossel-inema/SKILL.md
- Não apagar rascunhos do Metricool sem OK, um por um — fonte: ~/projetos/carrossel-inema/SKILL.md
- Não editar Wikipédia/Wikidata por API, não digitar senha, não resolver CAPTCHA — fonte: `CLAUDE.md`
- Não conferir o Vercel — fonte: ~/.claude/CLAUDE.md
- Archive.org devagar, uma página por vez — fonte: ~/projetos/wifi/LIMITES.md

## Arquivos alterados
- `DOSSIE-HISTORIA-RS.md` — seção Google Fotos do Nei
- Fora do projeto: ~/projetos/carrossel-inema/scripts/render.mjs, ~/projetos/carrossel-inema/templates/base.css, ~/projetos/carrossel-inema/PERFIL.md, ~/projetos/carrossel-inema/SKILL.md, ~/projetos/carrossel-inema/FALHAS.md; ~/projetos/output/carrossel-inema/2026-11-27-nossa-historia/ (roteiro.json, legenda.txt, slides, fotos, pranchas)

## Memória e regras duráveis tocadas
- ~/projetos/carrossel-inema/PERFIL.md — regra: história real = foto real (capa.foto)
- ~/projetos/wifi/revisor-falhas.md — crítica do Nei registrada

## Verificação
- Rodado: `python3 scripts/checa.py <slides> <roteiro.json>` → 11 feed + 3 stories, 0 erro, 1 aviso
- Rodado: `scripts/publicar.sh` (v1, rascunho) → ok, 4 posts
- Rodado: envio no v3 → HTTP 200, msgs 1308–1320
- Não rodado: publicar a v2 — aguarda OK

## Estado em execução
- Processos em segundo plano: nenhum
- Servidores / portas: nenhum
- Worktrees / branches abertos: nenhum

## Perguntas abertas e adiados
- Aberta: Nei aprova a v2? Pode apagar os 4 rascunhos antigos do Metricool? Quem é o palestrante da foto de 2011?
- Aberta: nome e data do jornal do recorte de 2012 (serviria de fonte para a Wikipédia)
- Adiado: idmat015425, matérias do evento de gestão, originais de ZH/JC/O Sul

## Pela metade
- Carrossel v2 — parou em: enviado no v3 para aprovação — falta: OK do Nei, depois `publicar.sh` da v2 e limpeza da v1 com OK

## Próxima ação exata
Esperar o OK do Nei. Com OK: rodar `scripts/publicar.sh` na pasta do carrossel (rascunho, ou `AO_VIVO=1` se ele mandar) e, só com OK para cada um, apagar os 4 rascunhos antigos.

## Mapa de retomada
- ~/projetos/output/carrossel-inema/2026-11-27-nossa-historia/roteiro.json — carrossel atual
- ~/projetos/carrossel-inema/SKILL.md — passos e travas
- `DOSSIE-HISTORIA-RS.md` — provas
- `CASO-REAL.md` — linha do tempo

## Perguntas-teste
1. Qual é a tarefa atual e o critério de pronto? → Carrossel v2 aprovado e subido no Metricool — fonte: ~/projetos/carrossel-inema/SKILL.md — chave: `v2`
2. Qual foi a última decisão e por quê? → Usar fotos reais do Nei, não IA, por crítica dele — fonte: ~/projetos/carrossel-inema/PERFIL.md — chave: `foto real`
3. O que não pode mudar? → Nada vai ao ar nem é apagado no Metricool sem OK — fonte: ~/projetos/carrossel-inema/SKILL.md — chave: `OK`
4. O que está pela metade? → v2 enviada no v3, falta aprovação e publicar.sh — fonte: só nesta conversa — chave: `publicar.sh`
5. Qual é a próxima ação? → Esperar OK e subir a v2; precisa de aprovação — fonte: só nesta conversa — chave: `Metricool`

## Checagem de compartilhamento
- Sem segredos, tokens, cookies, dados pessoais ou endpoints privados: sim


<!-- handoff-estado:inicio -->
## Estado gravado pelo script (não editar)

Gravado por handoff-grava.py no momento do handoff. `--conferir` compara com o projeto agora.

- commit: 1598cab72837113ef5230c89171b13f67cc0ea13 · branch: main
- arquivos sujos fora de handoffs/: 0
- `rascunhos/nei-maldaner-v2.wiki` · sha256:c15a2e4659c9 · citado
- `CLAUDE.md` · sha256:f1147ddb0b6d · citado
- `DOSSIE-HISTORIA-RS.md` · sha256:69a78cd05dfe · citado
- `CASO-REAL.md` · sha256:8d702635ad60 · citado

### Repo do trabalho: /home/nmaldaner/projetos/portal
- commit: 84603982f7e63e6e69c72f5fc494328784f2cfa5 · branch: main
- arquivos sujos: 0
- impressão de todos os sujos: e3b0c44298fc1c14

### Repo do trabalho: /home/nmaldaner/projetos/carrossel-inema
- commit: 53472cc36aec9510b764a78006d47b5695ae578e · branch: main
- arquivos sujos: 0
- impressão de todos os sujos: e3b0c44298fc1c14
<!-- handoff-estado:fim -->
