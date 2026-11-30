# Relatório de produção — 29/11/2026 (Reels 181–220)

> **Pendente.** Lembrar o usuário destes pontos em toda sessão nova. Apagar este arquivo (e o aviso no CLAUDE.md) só quando ele disser que implementou as melhorias na plataforma.

## 1. O que foi feito no dia

| Lote | Reels | Pedidos criados | Cenas enviadas | Prontos | Agendamento |
|---|---|---|---|---|---|
| 1 | 181–190 | 15:31 | 16:38 | 15:50 → 16:46 | 29/11, 17:00–21:30 |
| 2 | 191–200 | 17:32 | 18:27 | 18:25 → 19:00 | 29/11, 18:45–23:30 (nos intervalos) |
| 3 | 201–210 | 20:21 | 21:26 | até ~22:08 | 30/11, 07:00–14:30 |
| 4 | 211–220 | 21:12 | 22:15 | até 22:26 | 30/11, 15:20–22:50 |

- **40 Reels produzidos.** 20 foram ao ar em 29/11 (17 publicados até 22:30; 198, 199 e 200 saem às 22:30, 23:00 e 23:30). Os outros 20 estão agendados para 30/11.
- **Pesquisa:** cerca de 150 virais mapeados, todos com mais de 10 milhões de views. **4 trocas** por reserva, porque o original não tinha cópia baixável (185, 195, 201 e 215).
- **Nenhum pedido falhou** e nenhuma cena foi recusada. Todas voltaram "accepted".

## 2. Tempo por Reel (média de 1 minuto de vídeo)

Medido nos pedidos do Estúdio (192–216 com dados completos):

| Etapa | Tempo de trabalho real por Reel | O que trava |
|---|---|---|
| Pesquisa + baixar original + mapa de quadros + roteiro (fase A) | **8 a 15 min** | Achar cópia baixável do YouTube no TikTok; mapa junta planos e exige quadros extras |
| Narração (lote de 10) | ~1 min por Reel | Créditos das vozes acabando |
| Baixar e renomear o áudio | ~1 min por Reel (2 chamadas cada) | Uma chamada por vez; erros "aba não respondeu" |
| Montar as cenas (agente) | **5 a 10 min** | Prévias pesadas; construir personagem e objeto peça por peça |
| **Gravação (render)** | **~16,5 min por minuto de vídeo** (7 a 23 min) | **3D direto em 0% dos quadros** (ver 3.1) |
| Subir para a Publora | ~15 s a 4 min | Normal |

- **Do pedido ao vídeo pronto:** média de **48 min** (15 a 79 min). A maior parte é **espera na fila das cenas**, porque um agente monta os 10 de um lote em sequência (32 min de espera em média, até 65 min para o último do lote).
- **Lote de 10 Reels, do começo da pesquisa ao agendamento:** cerca de **2 h 30** no lote 1 e **~1 h 15** nos lotes seguintes, já com a pesquisa adiantada em paralelo.

## 3. Maiores gargalos (por ordem de impacto)

### 3.1 Gravação lenta: o 3D nunca vai pelo caminho rápido (plataforma)
- Em **todos os 40 pedidos**, a gravação mostra **"3D direto: 0% dos quadros"**.
- ~90% dos quadros caem em **"transição entre cenas"** e vão para o **"jeito antigo" (copiar o 3D e os vídeos): 1,0 a 1,5 s por quadro**, contra 0,4 a 0,6 s no total quando vai direto.
- Em rodadas anteriores (Reels 171–180) o 3D direto chegava a **55–100%**, e um Reel de 1 min gravava em **menos de 1 a 5 min**. Hoje, de 7 a 23 min.
- A aba ficou **escondida 76–100% do tempo**, o que também deixa mais lento.
- **Melhoria:** rever a regra que marca quadro como "transição" nas cenas mundo3d (parece marcar o vídeo quase inteiro), e gravar em segundo plano sem depender da aba visível (OffscreenCanvas/worker). Ganho esperado: de ~16 min para ~3–5 min por minuto de vídeo.

### 3.2 Esperas por permissão e pasta (operação)
- **Permissão não aprovada:** o agente da pesquisa dos Reels 201–210 parou **duas vezes** esperando você clicar em "Permitir" numa ferramenta do UMBRA. Ele levou **2 h 32** contra ~1 h 15 dos outros lotes iguais, ou seja, **~1 h 15 perdida**.
- **"Liberar pasta do Umbra":** no lote 1, os downloads ficaram travados **das 15h às 16h** até a pasta ser liberada.
- **Duas abas do UMBRA abertas** (127.0.0.1:5173 e umbra-clip-shop.vercel.app): as chamadas caíam ora numa, ora na outra. Uma tinha os pedidos e a pasta; a outra estava vazia. Isso gerou erros "rascunho não encontrado", "pasta não escolhida", listas vazias e **2 rascunhos duplicados** (removidos).
- **Melhoria:** travar o MCP numa aba só (avisar quando houver duas); lembrar a pasta liberada entre sessões; liberar de vez as ferramentas do UMBRA na configuração para os agentes não pararem.

### 3.3 Vozes sem crédito (contas)
- Às ~20:40, **as 17 chaves da ElevenLabs** pararam (a mensagem dizia "modelo exige plano pago", mas era falta de crédito). **Cartesia** e **MiniMax** também estavam sem saldo.
- Os Reels **216 a 220** saíram com a voz **Charon do Google Gemini**, e não com a Matheus.
- **Melhoria:** mensagem de erro certa ("sem créditos"), painel de saldo por provedor e troca automática para uma voz parecida quando um provedor acaba.

### 3.4 Legenda quebrando (plataforma)
- **196:** o alinhamento das palavras se desfez depois de ~28 s; o fim da legenda ficou espremido.
- **208:** a frase de abertura ficou espremida em 0,25 s e "AGUENTARIA?" grudou embaixo de todas as legendas. **Saiu sem legenda.**
- **212:** depois de 25 s, ~70 palavras espremidas em 3,5 s. **Saiu sem legenda.**
- Mudar o estilo e usar `corrigir` não resolveram.
- **Melhoria:** alinhar a narração pelo texto do roteiro (alinhamento forçado), detectar quando o alinhamento colapsa e refazer sozinho.

### 3.5 Prévias pesadas e UMBRA ocupado (plataforma)
- Várias prévias deram **"não respondeu a tempo"** ou **"ainda executando"**; a grade de 24 quadros trava sempre.
- Com dois agentes ao mesmo tempo apareceu **"O UMBRA está atendendo 3 pedidos agora"**.
- O `audio_narrate_batch` responde "ainda executando" como **erro**, mesmo quando está gerando certo.
- **Melhoria:** prévia mais leve (baixa resolução, poucos quadros), fila com resposta "na fila" em vez de erro, e status de lote consultável.

### 3.6 Original do YouTube não baixa
- Todo original do YouTube precisa ser procurado no TikTok. **4 Reels** tiveram de trocar de tema por não ter cópia.
- **Melhoria:** baixar Shorts do YouTube direto pela extensão.

## 4. Qualidade das cenas: o que ainda não está bom

O que você notou bate com o que os agentes tiveram de contornar:

| Problema | Exemplo de hoje | Por que acontece | O que melhorar na plataforma |
|---|---|---|---|
| **Personagens** feitos de peças | Bonecos "cabeça de ovo" e membros pretos (182, 190, 204); pessoas do fundo simplificadas (186); toons sem sapato | Faltam personagens prontos no catálogo | Biblioteca de personagens low-poly **com esqueleto**: homem, mulher, criança, idoso, roupas trocáveis |
| **Movimento** duro | Andar/cair/virar feito com keyframes à mão | Sem animações prontas | Presets de animação: andar, correr, cair, sentar, apontar, pegar, nadar, voar |
| **Objetos do dia a dia** com forma ruim | **Celular** montado com caixas que brilham e "pílulas" (181, 191); engrenagens com 6 dentes (189); tentáculos reduzidos (217) | Não há modelos prontos; tudo é caixa, cilindro e esfera | Modelos prontos: **celular com tela**, carro, caminhão, avião, **balão**, bicicleta, móveis, eletrodomésticos, ferramentas |
| **Chão e cenário** | **Areia, terra, neve, grama** viram caixas de cor lisa; água é sempre transparente | Faltam materiais de terreno | Materiais prontos: areia, terra, grama, neve, asfalto, pedra; **água opaca/estilizada** |
| **Fotos no 3D** (carro, prédio) ficam chapadas | Placas e fotos não combinam com o low-poly | Foto real dentro de cena 3D não casa com o estilo | Preferir modelo 3D; se for foto, recortar e estilizar com contorno |
| **Placa de texto com poste** | Precisa esconder o poste ou trocar por caixa (191 e outros) | Comportamento padrão da placa | Placa/cartaz **sem poste** como opção |
| **Material ouro** sai marrom-escuro | 190 virou "plástico amarelo" | Material metálico sem iluminação adequada | Corrigir metal/ouro (reflexo e ambiente) |
| **Objetos grandes somem** | Caixa de 400 m não aparece (192); limite ~150 m | Limite de distância da câmera (far plane) | Aumentar o alcance da câmera ou avisar no plano |
| **Câmera "vaza"** no corte seguinte | Uma fração do plano anterior aparece depois do corte (191–207) | Keyframe de câmera continua depois do corte | Cortar a animação de câmera automaticamente no fim do plano |
| Pegadinhas do plano | "chao" é nome reservado; objeto que some não volta; caixa some com a câmera dentro; "torno" precisa de perfil; `legenda.corrigir` com chaves que só diferem em maiúscula derruba o pedido | Regras escondidas | Validar no envio e mostrar o erro, em vez de quebrar |

## 5. Acertos do dia
- **Funil completo:** 40 Reels com CTA diferente em cada um, palavra do rodízio certa, legenda só com a CTA.
- **Fidelidade:** todos com mapa de quadros do original e cenas plano a plano, com os cuidados de conteúdo (sem sangue, sem arma, sem mascote/logo de outros canais, fatos corrigidos).
- **Publicação:** a tela de Publicação subiu tudo para a Publora sem falha; 20 posts em 29/11 e 20 agendados em 30/11.
- **Paralelismo:** depois do lote 1, a pesquisa do lote seguinte rodou enquanto as cenas do anterior eram montadas, cortando o tempo de ~2 h 30 para ~1 h 15 por lote.

## 6. Prioridade sugerida para a plataforma
1. **Render com 3D direto** e em segundo plano (maior ganho de tempo).
2. **Biblioteca de modelos e personagens com esqueleto + presets de animação** (maior ganho de qualidade).
3. **Materiais de terreno** (areia, grama, neve, água opaca) e placa sem poste.
4. **Legenda com alinhamento forçado** pelo roteiro.
5. **Uma aba só por MCP**, pasta lembrada e erros de crédito claros com troca automática de voz.
6. Prévia leve e fila com status, sem erro de "ainda executando".
7. Baixar YouTube Shorts direto.
