# Handoff — 2026-11-28 — carrossel Nossa história v3 (imagens de impacto Codex) + vídeo

## Projeto e escopo
~/projetos/wikipedia-criate (sessão), trabalho no carrossel em ~/projetos/output/carrossel-inema/2026-11-27-nossa-historia e motor ~/projetos/carrossel-inema. Nei achou a v2 (fotos reais cruas) fraca: quer imagens de impacto feitas pelo Codex usando as fotos reais como referência, e também uma versão em vídeo.

## Objetivo atual
v3 do carrossel (capa e slide 7 com imagem Codex a partir da foto real; recorte de jornal fica original) + reel 9:16 com as mesmas imagens; mandar no v3 para aprovação. Pronto = v3 e vídeo no bot v3 e Nei aprova.

## Estado aceito
- [confirmed] crítica registrada — arquivo: ~/projetos/wifi/revisor-falhas.md
- [confirmed] v2 enviada no v3 (msgs 1308–1320) — arquivo: ~/projetos/output/carrossel-inema/2026-11-27-nossa-historia/slides/
- [confirmed] dossiê com recorte 2012 — commit 1598cab

## Proposto / tentado, não confirmado
- [unverified] 4 jobs Codex (capa, sala, capa-v, sala-v) rodando em ~/projetos/output/carrossel-inema/2026-11-27-nossa-historia/v3/<x>/ (status em v3/status.log)
- [?] vídeo: plano é pixflow-motion (parallax) + narração com voz local do Nei + música inemavox

## Decisões
- Recorte de jornal não é redesenhado pela IA (é prova documental).
- Imagem Codex a partir de foto real leva fonte "arte a partir de foto do acervo".

## Não fazer (restrições e travas)
- Não editar Wikipédia/Wikidata por API, não digitar senha, não resolver CAPTCHA — fonte: CLAUDE.md
- Apagar posts no Metricool/Telegram só com OK individual — fonte: ~/.claude/CLAUDE.md
- Metricool tem rascunho antigo (capa IA, 4 posts) — não publicar ao vivo sem pedido
- Nunca AskUserQuestion; nunca cutucar Vercel — fonte: ~/.claude/CLAUDE.md

## Arquivos alterados
- nenhum neste repo nesta etapa; fora: ~/projetos/output/carrossel-inema/2026-11-27-nossa-historia/v3/

## Memória e regras duráveis tocadas
- ~/projetos/wifi/revisor-falhas.md — crítica do Nei (v2 fraca)

## Verificação
- Rodado: revisor-nota.py registra → "registrado"
- Não rodado: render v3, checa.py — imagens ainda gerando

## Estado em execução
- Processos: 4 `codex exec` em background (um por pasta v3/*); matar com pkill -f "codex exec"
- Servidores: nenhum; Worktrees: nenhum

## Perguntas abertas e adiados
- Aberta: aprovar v3/vídeo; apagar rascunhos antigos no Metricool; quem é o palestrante; jornal do recorte 2012
- Adiado: buscas lentas no archive

## Pela metade
- v3 — parou em: Codex gerando — falta: conferir imagens, render, vídeo, envio v3

## Próxima ação exata
Conferir as 4 imagens, atualizar roteiro (capa.imagem, slide 7 print), renderizar, montar o reel e mandar no v3. Publicação só após OK do Nei.

## Mapa de retomada
- `DOSSIE-HISTORIA-RS.md` — fatos e fontes da história
- ~/projetos/output/carrossel-inema/2026-11-27-nossa-historia/roteiro.json — roteiro do carrossel

## Perguntas-teste
1. Tarefa atual? → v3 com imagens Codex de impacto + vídeo — fonte: só nesta conversa — chave: `impacto`
2. Última decisão? → recorte de jornal fica original — fonte: só nesta conversa — chave: `recorte`
3. O que não pode mudar? → nada de edição Wikipédia por API — fonte: CLAUDE.md — chave: `API`
4. Pela metade? → geração Codex v3 — fonte: só nesta conversa — chave: `codex`
5. Próxima ação? → conferir imagens e montar vídeo, enviar v3, publicar só com OK — fonte: só nesta conversa — chave: `v3`

## Checagem de compartilhamento
- Sem segredos, tokens ou dados pessoais: sim


<!-- handoff-estado:inicio -->
## Estado gravado pelo script (não editar)

Gravado por handoff-grava.py no momento do handoff. `--conferir` compara com o projeto agora.

- commit: 95000f66ca202fd18b88b012d54942992ad8bfc9 · branch: main
- arquivos sujos fora de handoffs/: 0
- `DOSSIE-HISTORIA-RS.md` · sha256:b8fc1de4e2a7 · citado
<!-- handoff-estado:fim -->
