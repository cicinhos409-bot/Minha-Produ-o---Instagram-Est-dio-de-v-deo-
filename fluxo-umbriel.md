# Fluxo do Umbriel na produção de Reels

## Divisão de trabalho

| Etapa | Quem faz | Por quê |
|---|---|---|
| Garimpo (virais > 10 mi) | Claude | Precisa julgar tema, fatos e se dá pra recriar |
| Baixar original + mapa de quadros + roteiro (fase A) | Claude | Copy adaptada, fatos corrigidos, CTA nova |
| Narração do lote | Claude dispara · **Umbriel baixa e renomeia** | Baixar e renomear são 20 chamadas repetitivas |
| Pedidos no Estúdio | Claude | Precisa do texto exato do roteiro |
| Montar as cenas | Claude | É a parte de qualidade (fidelidade ao viral) |
| **Manter a aba na frente durante a gravação** | **Umbriel** (rotina) | Aba escondida deixa a gravação lenta |
| **Agendar os vídeos prontos** | **Umbriel** (rotina) | Hoje depende de alguém ficar conferindo |
| **Conferir a Publora e refazer o que falhou** | **Umbriel** (rotina) | Repetitivo |
| **Vigiar créditos das vozes** | **Umbriel** (rotina) | Hoje só descobrimos quando a narração falha |
| **Relatório do dia** | **Umbriel** (rotina) | Junta números do Estúdio e da Publora |

## Ponte entre Claude e Umbriel: a pasta do Umbra

O Claude grava, a cada lote, um arquivo `Fila/agenda.json` na pasta do Umbra:

```json
[
  {"reel": 221, "jobId": "…", "legenda": "🌀 … Comenta TURBINA que eu te mando no direct onde aprender a fazer os seus vídeos animados.", "horario": "2026-12-01T07:00"},
  {"reel": 222, "jobId": "…", "legenda": "…", "horario": "2026-12-01T07:50"}
]
```

O Umbriel lê esse arquivo e marca `"agendado": true` em cada item que subir. Assim ninguém agenda duas vezes.

## Rotinas

### 1. Agendar os prontos (a cada 15 min)
> Leia Fila/agenda.json na pasta do Umbra. Para cada item sem "agendado": true, veja se o pedido (jobId) está pronto no Estúdio. Se estiver, mande para a Publicação com send_to_publish (estudio_download), coloque a legenda exatamente como está no arquivo (sem hashtags) e o horário do item, conta Instagram instagram-17841451466519884, Reels + feed, e rode o agendamento do lote. Confira na Publicação se ficou agendado e marque "agendado": true no arquivo. Se o horário já passou, use o próximo horário livre de 15 em 15 min depois do último post do dia. Não apague nada e não mude legenda.

### 2. Aba na frente durante a gravação (a cada 10 min)
> Se houver pedido do Estúdio com situação "fazendo" (gravando), traga a aba do UMBRA para frente. Se a página estiver travada há mais de 10 minutos sem progresso, recarregue só esta aba.

### 3. Conferir a Publora (todo dia 07:05, 12:05, 18:05, 23:40)
> Liste os posts de hoje na Publora. Se algum estiver com falha, tente de novo pelo lote da Publicação (não duplica). Anote em Umbriel/relatorios/AAAA-MM-DD.md quantos foram publicados, agendados e com falha.

### 4. Créditos das vozes (todo dia 08:00 e 14:00)
> Veja as plataformas conectadas e as chaves em pausa. Se ElevenLabs tiver todas as chaves em pausa, avise em voz alta e anote no relatório do dia: "ElevenLabs sem crédito — recarregar antes do próximo lote".

### 5. Relatório do dia (todo dia 23:50)
> Junte: Reels publicados hoje (Publora), pedidos prontos e com erro no Estúdio, tempo médio de gravação, se o 3D direto ficou acima de 0%, falhas de legenda e créditos de voz. Salve em Umbriel/relatorios/AAAA-MM-DD.md.

## Tarefa avulsa: baixar e renomear narrações
> Em Meus áudios, para cada narração com título reel221 até reel240, baixe para a pasta Audios e renomeie para Audios/reelNNN.mp3 (ou .wav), substituindo se já existir. Uma de cada vez. No fim, liste os 20 arquivos.

## Regras para o Umbriel (salvar na memória dele)
- Legenda = só a CTA do arquivo, sem título e sem hashtags.
- Só a conta instagram-17841451466519884, como Reels + feed.
- Nunca criar ou apagar pedido, nunca mudar roteiro ou legenda.
- Uma ação no UMBRA por vez; se der "ainda executando", esperar e repetir.
- Se aparecer duas abas do UMBRA, avisar e trabalhar só na que tem a pasta liberada.

## Como começar
1. Aceitar o termo na tela `#/umbriel` e deixar no modo **seguro** no primeiro dia.
2. Criar só a rotina 1 e acompanhar um lote. Se agendar certo, passar para **autônomo**.
3. Depois criar as rotinas 2 a 5.
