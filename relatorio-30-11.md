# Relatório de produção — 30/11/2026 (Rodada 13, Reels 221–290)

Base: tempos de cada pedido no Estúdio (`estudio_list_jobs` e `estudio_report`), registros dos agentes, Publora e anotações do dia. Os 57 vídeos prontos foram feitos quase todos **na versão antiga** da plataforma; só os 7 últimos já saíram na versão nova (3D direto ligado).

## 1. Números do dia

| Indicador | Valor |
|---|---|
| Pedidos criados | **70** (221–290) — meta de 50 batida, 80 não |
| Vídeos prontos | **57** (221–275, 281, 283) |
| Agendados na Publora | **50** (01/12 e 02/12 completos; 03/12 com 10) |
| Prontos e ainda não agendados | 7 (269, 270, 273, 274, 275, 281, 283) |
| Esperando cenas | 13 (276–280, 282, 284–290) |
| Fase A pronta, sem pedido | 291–300 (10 virais escolhidos e baixados; roteiro só de 291 e 292) |
| Erros de pedido | 2 (241 e 242, "falha ao ler o áudio"), resolvidos com retry |
| Duração dos vídeos | média 34 s (29–39 s) — **todos ≤ 40 s** |
| Conteúdo produzido | 32,4 min |
| Virais usados | todos > 10 mi (cópias oficiais do Zack D. Films no TikTok) |
| Pasta | os 57 MP4 em `Estudio/Rodada 13` |

## 2. Tempo por vídeo

### 2.1 Do pedido ao vídeo pronto (o que o relógio mostra)
| | Média | Mediana | Menor | Maior |
|---|---|---|---|---|
| Total | 2 h 57 min | 3 h 10 min | 24 min | 8 h 46 min |
| Esperando a vez (fila) | 8,5 min | 3,8 min | 0 | 55 min |
| **Esperando o Claude criar as cenas** | **2 h 37 min** | 2 h 45 min | 15 min | 8 h 39 min |
| Gravação (render) | 11,8 min | 10,1 min | 3,0 min | 53 min |

O tempo "longo" é quase todo **fila de cenas**: cada agente monta 10 vídeos em sequência, então o 10º do lote espera os 9 anteriores. Os 269, 270 e 273–283 ainda pegaram as 4 h do UMBRA fechado e do limite de uso (ver 3.1).

### 2.2 Trabalho de verdade por vídeo (somando cada etapa)
| Etapa | Tempo por Reel | Observação |
|---|---|---|
| Pesquisa + baixar original + mapa + roteiro (fase A) | **4–6 min** | 2–4 trocas por lote (sem cópia oficial ou original > 34 s) |
| Narração (lote de 10, Gemini Charon) | ~0,3 min | rápido |
| Baixar + renomear narração | **~1,5 min** | 2 chamadas por Reel, 20 por lote; "atendendo 3 pedidos" no meio |
| Criar pedido (lote de 10) | ~0,2 min | ok |
| **Montar as cenas (agente)** | **7–8 min** | brief → plano → prévia → correções → envio |
| Gravação | 12,7 min (antiga) → **5,5 min (nova)** | ver 2.3 |
| Agendar | ~1 min | 5 chamadas por lote, com erros de aba |
| **Soma** | **~25 min (antiga) / ~19 min (nova)** | |

Com os agentes em paralelo, o ritmo real enquanto tudo funcionava (11h–16h55) foi de **~6,5 min por vídeo entregue** (~9 por hora).

### 2.3 A versão nova já mostrou ganho (7 vídeos)
| | Versão antiga (50 vídeos) | Versão nova (7 vídeos) |
|---|---|---|
| 3D direto | 0% dos quadros | **72–83%** |
| Segundos por quadro | 0,58 | **0,34** (0,17 no 283) |
| Gravação | 12,7 min | **5,5 min** (3,0 no 283) |
| Gravação por segundo de vídeo | 22 s | **10 s** |
| Camada reaproveitada | 0% | 31–47% |

O "transição entre cenas" sumiu como motivo. O que sobra fora do 3D direto é **"sem 3D na tela"** (~190 quadros por vídeo = a CTA em html com o avatar, ~6 s).

## 3. O que travou a produção hoje (por ordem de tempo perdido)

### 3.1 Paradas inteiras
1. **UMBRA fechado no navegador** (~16h55 → ~20h40): **~3 h 45 min** sem nada andar. Três agentes de cena e um de pesquisa ficaram parados.
2. **Limite de uso de 5 h do Claude** (~17h10 → 19h, todos os agentes juntos): ~2 h, em parte sobreposto ao item 1.
3. **"O UMBRA está atendendo 3 pedidos" travado** (~16h00 → 16h40): o contador ficou em 3 sem nada rodando, nem tela ocupada nem render. Até `reload_app` era recusado; só destravou com o seu F5. ~40 min. Repetiu às 21h45 com "atendendo 8 pedidos".
4. **Agentes interrompidos** quando você mandou mensagem às 21h20: 276–290 e 293–300 pararam no meio.

### 3.2 Atritos repetidos (minutos por vez, várias vezes)
- **"Atendendo 3 pedidos" / "ainda executando"** com 3–4 agentes ao mesmo tempo: cada chamada perdia 40 s a 5 min. Downloads e agendamento esperavam as prévias dos agentes.
- **"Não respondeu a tempo"** em `send_to_publish` e `publicar_schedule_batch` quando havia render rodando — e não dá para saber se aplicou ou não.
- **`send_to_publish` sem `ids` mandou todos os 50 prontos** para os rascunhos (19 já agendados); foi preciso remover um por um. O nome do parâmetro (`ids`) não estava claro.
- **`estudio_list_jobs` devolve 70–160 KB** (stepTimes, phases, porQuadro de cada vídeo), estoura o limite e precisa ser salvo e filtrado.
- **Narração ElevenLabs sem crédito** (as 17 chaves): tudo foi com Gemini Charon. Ele fala ~15,5 caracteres/s, então os primeiros roteiros passaram de 40 s (231: 42,7 s; 238: 42,1 s) e foram cortados para ≤ 580 caracteres.
- **Patch grande com prévia dá timeout e não aplica nada.** Os agentes passaram a mandar em lotes de até 55 operações sem prévia.
- **Prévias pesadas**: a 1ª às vezes volta preta; prévias de 6 quadros demoram e ocupam o slot.
- **Aba escondida 80% do tempo** durante a gravação.
- **Originais do YouTube** precisam de cópia no TikTok; ~2–4 trocas por lote.

## 4. Qualidade das cenas

Todos os 57 foram aceitos sem aviso, com fidelidade ao original plano a plano, CTA com avatar `aponta_lado` + seta, sem sangue, sem logo de outro canal e fatos corrigidos. Os cuidados novos (mão fechada no objeto, nada atravessando o corpo, chão com material) foram conferidos na prévia. O que **ainda ficou abaixo** do que você pediu:

| Problema | Onde | Por quê |
|---|---|---|
| Mãos soltas cortadas pelo quadro nos closes; homem inteiro só no gancho | 241, 237 | montar braço + mão + objeto para cada close é caro |
| Personagens estilizados (cabeça esférica, tronco quadrado) | 260, 245, 250, 241 | não há personagens prontos com esqueleto |
| Pessoa sem balançar braço, só da cintura pra baixo | 245 | animação feita à mão |
| Penas em placas, formigas com 5 peças | 270, 259 | o plano passa de ~70 KB e o limite de 6000 cópias de `repetir` |
| Grama reduzida de 14×14 m para 5×5 m | 270 | soma das cópias > 6000 |
| Peças < 1 cm deformam ("salsichas") | 241 (garfo), 254 (perna) | precisou escala ×10 dentro de grupo 0,1 |
| Cápsulas finas viram barras | 241 (dobra de camiseta) | idem |
| Ferrão pequeno demais no plano aberto | 242 | escala |
| Água como cilindro (o passo "agua" faz gotas gigantes) | 255 | material/efeito |
| Toro visto por dentro invisível | 254 | material de um lado só |
| `cor` num grupo pinta todos os filhos | vários | — |

## 5. O que olhei das funções novas do MCP

- **`estudio_turbo_config`** — hoje: 3 fatias, 3 vídeos simultâneos, Turbo Máximo (sem conferência) ligado. Dá para ir até 10 fatias e 20 vídeos.
- **`estudio_claude_submit_batch`** — até 20 planos numa chamada, todos na fila paralela.
- **`estudio_report`** e **`umbra_producao_hoje`** — relatório pronto (média, p50, P90, gargalo). Hoje ele aponta "Claude criando as cenas" como gargalo (47%) e 0 vídeos com molde.
- **`umbriel_reels_download_narrations_batch`** — baixa e renomeia reelNNN em lote (troca as 20 chamadas por lote).
- **`umbriel_reels_install_routines`** / **`umbriel_reels_queue_status`** / **`save_rules_memory`** — a ponte do `fluxo-umbriel.md` (Fila/agenda.json).
- **`estudio_save_to_folder`**, **`estudio_clear_jobs`**, **`reload_app`**.
- **`estudio_batch_produce` aceita `autoSchedule`** (contas, legenda, horário) por pedido — isso tira o agendamento manual de vez.

## 6. Como passar de ~6,5 min para bem abaixo de 10 min por vídeo, com qualidade máxima

### 6.1 Já dá para fazer amanhã (do meu lado, com o que existe)
1. **Agendar no próprio pedido**: usar `autoSchedule` (legenda = CTA, horário do slot) no `estudio_batch_produce`. Sem rodadas de agendamento, sem rascunho duplicado.
2. **Narração em lote**: `umbriel_reels_download_narrations_batch` no lugar de 20 chamadas.
3. **Moldes**: salvar como molde as cenas que se repetem (corte de pele/corpo com raio-X, mão segurando objeto com IK, bicho em close, mesa/cozinha, floresta/terra, CTA com avatar + seta) e partir deles. O próprio relatório da plataforma estima a montagem de ~30 min para < 10 min.
4. **Mais agentes de cena, menos vídeos por agente** (5 em vez de 10) com `estudio_claude_submit_batch` no fim — tira as 2–3 h de fila de cenas.
5. **Fase A um dia antes**: garimpo + download + roteiro de 100 virais na noite anterior, para a manhã começar direto em narração e cenas.

### 6.2 Melhorias na plataforma (em ordem de ganho)
1. **Biblioteca de personagens low-poly com esqueleto** (homem, mulher, criança, idoso; roupas trocáveis) + **presets de animação** (andar, correr, cair, sentar, apontar, pegar, beber, nadar, voar) + **"segurar objeto"** (o objeto vira filho da mão e os dedos fecham sozinhos). É o que mais custa tempo e o que mais deixa a qualidade abaixo do original.
2. **Modelos prontos de objetos e bichos** (celular com tela, carro, avião, ferramentas, utensílios, abelha/formiga/pássaro/peixe/cachorro com partes animáveis) e **materiais de terreno** (areia, terra, grama, neve, água opaca/estilizada). Grama e chão como material, não como milhares de cópias.
3. **Plano mais compacto**: macros no plano (ex.: `personagem`, `segurar`, `repetir_area` sem contar no limite de 6000, `penas`, `formigueiro`). Plano menor = menos tokens = menos limite de uso do Claude e envio sem timeout.
4. **Prévia leve e rápida**: 1–3 quadros em baixa resolução por padrão e escolha dos tempos exatos; nunca vir preta. Não ocupar slot por minutos.
5. **Fila em vez de erro**: quando houver 3 pedidos, entrar numa fila e responder "na fila (posição N)" em vez de "atendendo 3 pedidos". O contador precisa **soltar o slot no timeout** (hoje ficou preso 40 min, e de novo às 21h45) e `reload_app` não pode ser bloqueado por ele.
6. **Resposta garantida**: toda ação que der timeout devolver depois "aplicou / não aplicou" (por id da operação), para não repetir às cegas nem duplicar. Patch grande aplicado em partes no servidor.
7. **UMBRA sempre aberto**: um modo "aba de produção" que avisa (ou reabre sozinho) quando a aba fecha, e grava com a aba escondida sem perder velocidade. Só hoje foram ~3 h 45 parados.
8. **CTA em html também no caminho rápido**: os ~6 s de "sem 3D na tela" (avatar + seta) são o que sobra fora do 3D direto; cachear essa camada.
9. **Mais rápido sem mudar nada no plano**: com o 3D direto funcionando, testar **6 fatias** e **6 vídeos simultâneos** no `estudio_turbo_config`, conforme a máquina aguentar (a gravação deve cair de ~5,5 min para ~2–3 min).
10. **Listas enxutas**: `estudio_list_jobs` com modo resumido (id, título, status, finishedAt) e filtro por título/número.
11. **`send_to_publish`** mandar por padrão só o que ainda não foi enviado, e o parâmetro `ids` aparecer no esquema.
12. **`batch_produce` aceitar o id do áudio de "Meus áudios"** direto, sem baixar/mover para a pasta.
13. **Vozes**: painel de saldo por provedor, aviso antes de acabar, e troca automática para voz parecida. Com o Gemini, um controle de velocidade para caber em 40 s sem cortar texto.
14. **Baixar Shorts do YouTube direto** (hoje cada original precisa de cópia no TikTok).

### 6.3 Meta possível
| Etapa | Hoje | Alvo |
|---|---|---|
| Fase A | 4–6 min | 2–3 min (garimpo pronto + transcrição automática) |
| Narração + arquivos | ~2 min | ~0,5 min |
| Cenas | 7–8 min | **3–4 min** (personagens/moldes/macros) |
| Gravação | 5,5 min | **2–3 min** (6 fatias, CTA em cache) |
| Agendamento | ~1 min | 0 (autoSchedule) |
| **Total por vídeo** | ~19 min de trabalho | **~8 min**, e com 5–6 vídeos em paralelo, **~2 min de vazão por vídeo** (100 por dia em ~4 h) |
