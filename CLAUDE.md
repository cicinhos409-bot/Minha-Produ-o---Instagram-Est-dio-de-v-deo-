# Minha Produção — Instagram Estúdio de Vídeo

Responda sempre em português. Leia este arquivo antes de escrever roteiros, legendas ou mexer na automação.

**Autonomia (regra do usuário):** não pedir confirmação nem escolhas ao usuário durante a produção — decidir pelo melhor caminho, fazer e só relatar o resultado.

**NOVA ESTRATÉGIA (regra do usuário, desde 03/12) — substitui os vídeos animados:** parar de fazer vídeos animados de curiosidade (bichos, cidades, "como funciona"). Agora o conteúdo é 100% focado em vender e chamar a atenção do público-alvo para os **agentes do Jarvis (UMBRA QG)**: a empresa de agentes de IA que vive num prédio/cidade 3D, cada um com sua sala e função (CEO Ulisses, pesquisa Urubu/Uivo, roteiro Úrsula, narração Uirapuru, avatar Umbrinho, thumbnails Ultravi, edição Unhinha, títulos Uau, stories Uiara, publicação Urgêncio, directs Ulalá, vendas Uóuro). Público: TikTok Shop, canal dark, YouTube, Instagram, autoridades, iniciantes, quem já está no mercado e quem quer automatizar. Formato: vídeos de **30–40 s** com **gravação de tela dos agentes** trabalhando (permissão total do usuário para gravar), copy direta de venda. Base de roteiro: um criador de referência que o usuário vai mandar (modelar a estrutura dele). Ferramentas: `qg_*` (agentes, câmeras, missões) + `screen_record_*`.

**Meta diária de produção (regra do usuário, desde 30/11):** a cada dia, produzir **50 Reels**; batendo 50, ir para **80**; batendo 80, ir para **100**. Começar cedo e produzir até a noite, sem parar entre lotes.

**Duração e qualidade (regra do usuário, desde 30/11):** Reels de **no máximo 40 s** (roteiro com a CTA ~650–700 caracteres; escolher virais originais de até ~32 s). Ainda só virais **> 10 mi**. **Qualidade máxima e micro detalhes** nas cenas: objeto que o personagem segura fica preso na mão (filho da mão, com a mão fechada em volta) e nunca atravessa o rosto ou o corpo (copo encosta na boca, não entra na cara); chão e cenário com material certo (areia, terra, grama, água) e não caixa lisa; personagens com proporção, roupa e expressão próximas do original (evitar o visual "boneco de Roblox" genérico); conferir na prévia os momentos de contato (pegar, beber, segurar, sentar, tocar) antes de enviar.

## Estratégia nova (desde 03/12): vender o UMBRA com os agentes
- Produto: **UMBRA Clip Shop** (plataforma + empresa de agentes Jarvis/UMBRA QG). Destino do funil: landing **https://umbra-clip-shop.vercel.app/#/**.
- Funil: Reel com os agentes trabalhando → pessoa comenta a PALAVRA → automação Youze (responde, pede para seguir, manda o link da landing do UMBRA).
- Roteiros modelados em `referencia-junior.md` (@junior_c_alves): gancho de choque, tour pelos agentes com função de cada um, prova ao vivo na tela, humor, conta de dinheiro/tempo, CTA de uma palavra. 30–40 s (110–150 palavras).
- Sem promessa de ganho e sem números inventados: só mostrar o que os agentes realmente fazem na tela.

### Palavras de venda (ATIVAS na Youze desde 03/12, configuradas pelo usuário; link → landing do UMBRA)
| # | Palavra | Quando usar |
|---|---|---|
| 1 | AGENTES | tour geral pelos agentes |
| 2 | EQUIPE | "tenho uma equipe 7x0 que não existe" |
| 3 | ESCRITORIO | o prédio/escritório 3D trabalhando |
| 4 | JARVIS | o gerente que recebe o pedido e distribui |
| 5 | UMBRA | demonstração da plataforma |
| 6 | VENDA | agentes focados em vender (links, ofertas, directs) |
| 7 | TIKTOKSHOP | achar produtos, criativos e postagens do TikTok Shop |
| 8 | DARK | canal dark sem aparecer |
| 9 | YOUTUBE | canal no YouTube (roteiro, narração, títulos, thumbs) |
| 10 | INSTAGRAM | perfis do Instagram no automático |
| 11 | CHAVES | conectar as chaves de API / ligar os agentes |
| 12 | AUTOMATICO | postar e responder sem encostar no celular |
| 13 | ROBO | "um robô faz isso por mim" |
| 14 | CLONE | avatar/clone que grava no seu lugar |
| 15 | VOZ | narração e voz clonada |
| 16 | VIRAL | caçar e testar o que viraliza |
| 17 | ROTEIRO | agente roteirista |
| 18 | COMECAR | iniciantes ("quero começar do zero") |
| 19 | ACESSO | quero acesso à plataforma |
| 20 | QUERO | genérica |
Regra: uma palavra por Reel, sem repetir a mesma em Reels seguidos; registrar no histórico qual Reel usou qual palavra. Na Youze, cadastrar também a forma com acento quando existir (ESCRITÓRIO, AUTOMÁTICO, ROBÔ, COMEÇAR) se a automação diferenciar acento.

### Histórico Reels UMBRA (palavra de venda)
| Reel | Tema | Palavra |
|---|---|---|
| U01 | 13 funcionários que não existem (tour pelos agentes) | AGENTES |
| U02 | Escala 7x0 | EQUIPE |
| U03 | O gerente que recebe meu pedido | JARVIS |
| U04 | Achar produto sem rolar o feed | TIKTOKSHOP |
| U05 | Canal dark sem aparecer | DARK |
| U07 | O time que só pensa em vender | VENDA |
| U08 | Ninguém encostou no celular | AUTOMATICO |
| U09 | Título, thumb e roteiro sem esforço | YOUTUBE |
| U10 | Pra quem tá começando do zero | COMECAR |

Versões do Estúdio (estilo "Short documentário", 720p, 24–37 s, em `Reels UMBRA/Estudio/`) dos U01–U10 (sem U06) agendadas no Instagram em 07/12, de 11:10 às 17:50 (a cada 50 min). U06 (CLONE) não foi gerado no Estúdio.

### Pipeline dos Reels UMBRA (gravação de tela)
- Gravar a aba do UMBRA com `ext_record_start` (tabCapture, 30 fps, sem áudio) → `ext_record_stop` em `Gravacoes_Chrome/UMBRA`.
- Câmera por agente: `qg_ui_fullscreen(true)` → `ext_select_option(text "Agente", option "<nome>")` → `ext_click("2 · Ombro" ou "3 · Lateral")`. NÃO fechar o painel do agente nem usar `qg_ui_minimize_agent` (a câmera volta pro Ulisses). Frente costuma esconder o rosto atrás do monitor; Lateral do Uirapuru bate na parede (usar Ombro).
- Não gravar enquanto o usuário usa a aba do Umbriel.
- O webm do navegador não decodifica no editor: converter com `estudio_editor_compress_video(path, height 1080, saveToFolder)` para MP4.
- Montagem: editor do Estúdio (styleId `claude:63-ia-moldura-pop-comeca-com-dois-minutos`), tudo de uma vez via `estudio_editor_import_json` e `estudio_editor_save`. Vídeo 1920x1080 em caixa w 3413 h 1920 y 840 (x = 540 − (srcX − 960)·1,778 para reenquadrar). Faixa preta no topo com o nome do agente, legenda de 3 palavras, CTA vermelho "COMENTA PALAVRA" nos últimos 3 s.
- Narração: ElevenLabs sem crédito → Gemini Charon (`audio_gemini_narrate`).
- A prévia (`estudio_editor_frame`) só desenha o vídeo perto da agulha: dar `seek` antes; quadro preto longe da agulha não é erro.

## Estratégia antiga (funil ODR, até 03/12)
- Afiliado do **Estúdio de Vídeos (@yurizandotv)**: curso + ferramenta para criar vídeos animados com IA, sem aparecer e sem editar.
- Preço R$ 297, comissão 80% (≈ R$ 237,60 por venda). Meta inicial: 5 vendas (R$ 1.188).
- Funil: Reel → pessoa comenta a PALAVRA-CHAVE → automação Youze (responde comentário, pede para seguir, manda o link) → VSL https://estudio-de-video.vercel.app → checkout Kiwify (afid=PlkfAbG9).
- Perfil: @cicero.cf.ofcl. Agendamento: JetPost (workspace "Meu Instagram - Estúdio De Vídeo"). Vídeos: UMBRA Clip Shop → Estúdio de Vídeos (estilo sugerido: Kinetic Noir, preto + verde-limão).
- Narração: desde 26/11 (Rodada 10, lote 2 em diante) usar **ElevenLabs** (pedido do usuário; substitui a regra antiga "nunca ElevenLabs"), voz **Matheus** (voiceId F7823wtD50WK1gnmgBk5, eleven_multilingual_v2, pt, stability 0.5, similarity 0.75, style 0.2, speed ~1.1). Antes: Cartesia (voz Rafael) desde o Reel 130 e KikiVoice L007 quando a Cartesia ficou sem créditos. Arquivo na pasta do Umbra como `Audios/reelNN.mp3`.

## Palavras-chave ANTIGAS (até 03/12; automação Youze "Reels - Rodizio 20 palavras v3", id 0acc7eb8-11dd-42c3-be22-e7fa6ace9b8e)
Só estas 20 disparam a DM. Todo roteiro/legenda deve usar UMA delas no CTA ("Comenta PALAVRA que eu te mando no direct").

| # | Palavra | Uso sugerido |
|---|---|---|
| 1 | VÍDEO | genérica / demonstração |
| 2 | VIDEO | genérica (sem acento) |
| 3 | QUERO | genérica |
| 4 | TURBINA | absurdo |
| 5 | QUADRO | absurdo |
| 6 | JANELA | curiosidade |
| 7 | CANETA | curiosidade |
| 8 | SOL | curiosidade / ciência |
| 9 | ORIGEM | história / origem de palavras |
| 10 | POLVO | "Você é um..." animais |
| 11 | LUA | "E se..." |
| 12 | ESTILOS | demonstração de estilos |
| 13 | SISTEMA | demonstração / automação |
| 14 | ROTEIRO | bastidor / como faz o roteiro |
| 15 | CANAL | canal dark / canal de vídeos |
| 16 | DARK | canal dark |
| 17 | ANIMADO | vídeo animado |
| 18 | CURIOSO | curiosidades em geral |
| 19 | SEGREDO | "o segredo de..." |
| 20 | PASSO | passo a passo |

### Regra de rodízio
- Cada Reel novo usa uma palavra diferente; não repetir a mesma palavra em dois Reels seguidos.
- Registrar no histórico abaixo qual Reel usou qual palavra, para medir qual traz mais comentários/vendas.
- Para trocar ou acrescentar palavra: a Youze não edita — pausar a automação atual, duplicar com as novas palavras (máx. 20) e ligar a cópia, sempre com aprovação do usuário. Atualizar esta tabela.

### Histórico de uso
| Reel | Tema | Palavra |
|---|---|---|
| 01 | Turbina pra secar o cabelo (absurdo) | TURBINA |
| 02 | Guindaste pra pendurar quadro (absurdo) | QUADRO |
| 03 | Furinho na janela do avião | JANELA |
| 04 | Furo na tampa da caneta | CANETA |
| 05 | Por que o Sol parece amarelo | SOL |
| 06 | A origem do OK | ORIGEM |
| 07 | Você é um polvo | POLVO |
| 08 | E se a Lua sumisse | LUA |
| 09 | Ninguém editou esse vídeo | VIDEO |
| 10 | Escreve isso, ganha isso | ESTILOS |
| 11 | Esse perfil tem um sistema | SISTEMA |
| 12 | As 4 partes de um roteiro que prende | ROTEIRO |
| 13 | Canal do Panamá é uma escada de água | CANAL |
| 14 | O que é canal dark | DARK |
| 15 | Avião bombeiro pra apagar velinha (absurdo) | ANIMADO |
| 16 | Você é um gato | CURIOSO |
| 17 | A grade da porta do micro-ondas | SEGREDO |
| 18 | Vídeo animado em 4 passos | PASSO |
| 19 | E se você pudesse parar o tempo | QUERO |
| 20 | O motivo de não postar é a câmera | VÍDEO |
| 21 | Turbina eólica pra esfriar a sopa (absurdo) | TURBINA |
| 22 | Caminhão-pipa pra apagar o quadro (absurdo) | QUADRO |
| 23 | Por que a janela do avião é redonda | JANELA |
| 24 | Furinho na lateral da caneta | CANETA |
| 25 | O Sol que você vê é de 8 minutos atrás | SOL |
| 26 | Forró não vem de "for all" | ORIGEM |
| 27 | Você é uma girafa | POLVO |
| 28 | E se a Terra parasse de girar | LUA |
| 29 | 3 coisas que não usei pra fazer esse vídeo | VIDEO |
| 30 | Um assunto, três estilos (mel) | ESTILOS |
| 31 | Como postar todo dia sem aparecer | SISTEMA |
| 32 | 3 jeitos de começar um vídeo que prende | ROTEIRO |
| 33 | Por que Veneza tem canais | CANAL |
| 34 | 3 tipos de canal dark | DARK |
| 35 | Cataratas do Iguaçu pra regar a planta (absurdo) | ANIMADO |
| 36 | Por que o pombo balança a cabeça | CURIOSO |
| 37 | A caixa-preta é laranja | SEGREDO |
| 38 | Ideias infinitas em 3 passos | PASSO |
| 39 | E se houvesse um túnel atravessando a Terra | QUERO |
| 40 | "Não tenho tempo pra criar vídeo" | VÍDEO |
| 41 | Túnel de vento pra bolha de sabão (absurdo) | TURBINA |
| 42 | Retroescavadeira pra endireitar quadro (absurdo) | QUADRO |
| 43 | Por que abrir a janela na decolagem | JANELA |
| 44 | Caneta de cabeça pra baixo / caneta espacial | CANETA |
| 45 | Cabem 1,3 milhão de Terras no Sol | SOL |
| 46 | A origem do "tchau" | ORIGEM |
| 47 | Você é um beija-flor | POLVO |
| 48 | E se desse pra ir à Lua de carro | LUA |
| 49 | Esse vídeo começou com uma frase | VIDEO |
| 50 | Escolha o estilo pela emoção | ESTILOS |
| 51 | Comenta e a mensagem chega sozinha | SISTEMA |
| 52 | 3 erros que fazem pular o vídeo | ROTEIRO |
| 53 | O navio que travou o Canal de Suez | CANAL |
| 54 | 3 mitos do canal dark | DARK |
| 55 | Buzina de navio como despertador (absurdo) | ANIMADO |
| 56 | Por que a cebola faz chorar | CURIOSO |
| 57 | Os furinhos do cream cracker | SEGREDO |
| 58 | Comentário vira conversa em 3 passos | PASSO |
| 59 | E se você nunca mais dormisse | QUERO |
| 60 | "Não sou criativo" | VÍDEO |
| 61 | Construa um ventilador | TURBINA |
| 62 | Pendurar um quadro (bucha e nível) | QUADRO |
| 63 | Construa uma janela | JANELA |
| 64 | Construa uma caneta esferográfica | CANETA |
| 65 | Construa um aquecedor solar | SOL |
| 66 | Construa um fósforo | ORIGEM |
| 67 | Construa um aquário | POLVO |
| 68 | Construa uma luneta | LUA |
| 69 | Um vídeo sem câmera | VIDEO |
| 70 | Construa um óculos de sol | ESTILOS |
| 71 | Construa um semáforo | SISTEMA |
| 72 | Teleprompter vs. não aparecer | ROTEIRO |
| 73 | Construa um encanamento (sifão) | CANAL |
| 74 | Construa uma lanterna | DARK |
| 75 | Construa um desenho animado | ANIMADO |
| 76 | Construa uma pipoqueira | CURIOSO |
| 77 | Construa um cofre | SEGREDO |
| 78 | Construa uma escada | PASSO |
| 79 | Construa um despertador | QUERO |
| 80 | Construa um vídeo que prende | VÍDEO |
| 81 | Construa um secador de cabelo | TURBINA |
| 82 | Construa um porta-retrato | QUADRO |
| 83 | Construa uma persiana | JANELA |
| 84 | Construa um lápis | CANETA |
| 85 | Construa um guarda-sol | SOL |
| 86 | Construa uma roda | ORIGEM |
| 87 | Construa um desentupidor | POLVO |
| 88 | Construa um foguete | LUA |
| 89 | Construa um perfil que posta todo dia | VIDEO |
| 90 | Construa um tênis | ESTILOS |
| 91 | Construa uma descarga | SISTEMA |
| 92 | Construa um roteiro de 30 segundos | ROTEIRO |
| 93 | Construa uma calha | CANAL |
| 94 | Construa uma vela | DARK |
| 95 | Construa um vídeo animado sem desenhar | ANIMADO |
| 96 | Construa uma geladeira | CURIOSO |
| 97 | Construa um zíper | SEGREDO |
| 98 | Construa uma esteira | PASSO |
| 99 | Construa uma panela de pressão | QUERO |
| 100 | Uma fábrica de vídeos | VÍDEO |
| 101 | Como o carro liga (motor de arranque) | TURBINA |
| 102 | O quadro mágico (Etch A Sketch) | QUADRO |
| 103 | A descarga do avião | JANELA |
| 104 | A caneta de clique | CANETA |
| 105 | E se o Sol explodisse | SOL |
| 106 | Hachiko, o cachorro que esperou | ORIGEM |
| 107 | Humphrey, o hipopótamo de estimação | POLVO |
| 108 | E se você fosse pro espaço sem traje | LUA |
| 109 | O caminho de um comprimido no corpo | VIDEO |
| 110 | Por que a pimenta arde | ESTILOS |
| 111 | Como a chave abre a fechadura | SISTEMA |
| 112 | Como a máquina de costura costura | ROTEIRO |
| 113 | Por que o elevador não despenca | CANAL |
| 114 | O país que está sumindo (Japão) | DARK |
| 115 | E se todo mundo batesse palma junto | ANIMADO |
| 116 | Prender a respiração | CURIOSO |
| 117 | O que o acelerador faz | SEGREDO |
| 118 | 76 dias perdido no mar | PASSO |
| 119 | O que um susto faz no corpo | QUERO |
| 120 | E se a Terra tivesse anéis | VÍDEO |
| 121 | A capa de chuva perfeita (orig. @unnecessaryengineering) | TURBINA |
| 122 | Pra onde vai a água da rua (bueiro/piscinão) | QUADRO |
| 123 | A mina de ouro com fábrica de gelo | JANELA |
| 124 | Como um lápis vira diamante | CANETA |
| 125 | Como um lixão vira parque | SOL |
| 126 | A invenção do quebra-nozes | ORIGEM |
| 127 | O menor motor do mundo (bactéria) | POLVO |
| 128 | E se você ganhasse um milhão por minuto | LUA |
| 129 | Bunker no quintal (orig. @kodadmc) | VIDEO |
| 130 | O primeiro tijolo (perfeccionismo) (orig. @neuronvisuals) | ESTILOS |
| 131 | Painel solar: luz de graça? (orig. @kodadmc) | SISTEMA |
| 132 | Hábitos de 5 minutos (orig. @neuronvisuals) | ROTEIRO |
| 133 | Buraco na neve vira iglu? (orig. @kodadmc) | CANAL |
| 134 | Bunker pro apocalipse zumbi (orig. @kodadmc) | DARK |
| 135 | Como saber se alguém é daltônico (orig. @elchicodatos) | ANIMADO |
| 136 | Nasceu no Japão e não é japonês (orig. @elchicodatos) | CURIOSO |
| 137 | Onde esconder uma agulha por 100 milhões (orig. @kodadmc) | SEGREDO |
| 138 | Muro de arrimo (orig. @desmontandoomundo) | PASSO |
| 139 | O preso que alimentava a parede (orig. @elchicodatos) | QUERO |
| 140 | O banheiro do bunker, parte 2 (orig. @kodadmc) | VÍDEO |
| 141 | Torre anti-tsunami (orig. @buildfromzero3d) | TURBINA |
| 142 | O castor e o som da água (orig. @cardboard_cinema) | QUADRO |
| 143 | Dique seco de navio (orig. @mildly.elsewhere) | JANELA |
| 144 | Hipopótamo não sabe nadar (orig. @alexguyai) | CANETA |
| 145 | Oásis no fundo do buraco (orig. @mildly.elsewhere) | SOL |
| 146 | Golfinhos protegem salva-vidas do tubarão (orig. @hoopssaga1) | ORIGEM |
| 147 | Leopardo-das-neves e a cauda (orig. @loveanimal814) | POLVO |
| 148 | E se você desse zoom até os dedos se tocarem (orig. @what_if_space) | LUA |
| 149 | Buraco no quintal vira piscina (orig. @youbuiltit) | VIDEO |
| 150 | Esconderijo secreto no palheiro (orig. @thebloxyproductionsyt) | ESTILOS |
| 151 | Galinheiro com 4 buracos no quintal (orig. @mildly.elsewhere) | SISTEMA |
| 152 | Mala com rodinha vira hotel (orig. @unnecessaryengineering) | ROTEIRO |
| 153 | Árvore morta vira canoa (orig. @youbuiltit) | CANAL |
| 154 | Base de túneis na selva (orig. @thebloxyproductionsyt) | DARK |
| 155 | Vacas com olhos pintados no traseiro (orig. @mildly.elsewhere) | ANIMADO |
| 156 | Junco vira barco (tule) (orig. @youbuiltit) | CURIOSO |
| 157 | Aparelho nos dentes dia a dia (orig. @theriddlerdata) | SEGREDO |
| 158 | Galhos viram abrigo na mata (cabana de folhas) (orig. @youbuiltit) | PASSO |
| 159 | Por que o leão não é bem o rei (orig. @zheno_yt) | QUERO |
| 160 | Poço da Índia em pirâmide invertida (Chand Baori) (orig. @mildly.elsewhere) | VÍDEO |
| 161 | Casca de banana faria o carro rodar? (orig. @zackdfilms) | TURBINA |
| 162 | Rambo, o jacaré gentil (história real) (orig. @hoopssaga1) | QUADRO |
| 163 | Respirar pela boca pode mudar o rosto (orig. @zackdfilms) | JANELA |
| 164 | O oleiro e a caneca (fábula) (orig. @zackdfilms) | CANETA |
| 165 | Gato-do-deserto se achata na areia (orig. @faunaview8) | SOL |
| 166 | Bebê 81 do tsunami (história real) (orig. @zackdfilms) | ORIGEM |
| 167 | Patos dormem com um olho aberto (orig. @zackdfilms) | POLVO |
| 168 | E se o magma de Yellowstone caísse em Nova York (hipótese) (orig. @zackdfilms) | LUA |
| 169 | O elefante baleado que foi até o veterinário (história real) (orig. @zackdfilms) | VIDEO |
| 170 | 3 patentes bizarras (orig. @zackdfilms) | ESTILOS |
| 171 | Quando trocar a escova de dentes (orig. @zackdfilms) | SISTEMA |
| 172 | O menino e a fazenda (ficção) (orig. @zackdfilms) | ROTEIRO |
| 173 | Orangotango salvo na piscina (história real) (orig. @zackdfilms) | CANAL |
| 174 | Em coma, ele "joga tênis" na mente (dramatização) (orig. @weirdsecret_) | DARK |
| 175 | A cidade da bolinha de apertar gigante (ficção) (orig. @mildly.elsewhere) | ANIMADO |
| 176 | Corvos sabem contar (até 4) (orig. @zackdfilms) | CURIOSO |
| 177 | Buraco no quintal vira privada (orig. @youbuiltit) | SEGREDO |
| 178 | Filhote de elefante não sabe usar a tromba (orig. @mohackman) | PASSO |
| 179 | E se um bicho vivesse no ventilador de teto (ficção) (orig. @oddly.adapted) | QUERO |
| 180 | Pescador solta baleia presa (história real) (orig. @hoopssaga1) | VÍDEO |
| 181 | Como funciona a tomada (piada) (orig. @zackdfilms) | TURBINA |
| 182 | E se a água fosse de pedra (orig. @AumSum) | QUADRO |
| 183 | Como tirar água do ouvido (orig. @zackdfilms) | JANELA |
| 184 | O sanduíche perfeito (teorema) (orig. @kurzgesagt) | CANETA |
| 185 | Câmera de caixa de fósforo (orig. @zackdfilms) | SOL |
| 186 | Jubarte protege mergulhadora (história real) (orig. @hoopssaga1) | ORIGEM |
| 187 | Tucano ganha bico 3D (história real) (orig. @zackdfilms) | POLVO |
| 188 | Buraco negro do tamanho de uma moeda (hipótese) (orig. @kurzgesagt) | LUA |
| 189 | Dentro do apontador (piada) (orig. @zackdfilms) | VIDEO |
| 190 | E se a água fosse de ouro (orig. @AumSum) | ESTILOS |
| 191 | Como ganhar no esconde-esconde (orig. @zackdfilms) | SISTEMA |
| 192 | E se a Terra fosse um cubo (hipótese) (orig. @kurzgesagt) | ROTEIRO |
| 193 | O Modo Banheiro do cinema (ficção) (orig. @zackdfilms) | CANAL |
| 194 | A enguia que escapa do estômago do peixe (orig. @zackdfilms) | DARK |
| 195 | Daria pra trazer o Everest pro Brasil? (hipótese) (orig. @zackdfilms) | ANIMADO |
| 196 | E se você tivesse coração de beija-flor (hipótese) (orig. @zackdfilms) | CURIOSO |
| 197 | A etiqueta de tinta antifurto (orig. @zackdfilms) | SEGREDO |
| 198 | Caixa de sapato vira projetor (orig. @zackdfilms) | PASSO |
| 199 | Antimatéria na banana (orig. @kurzgesagt) | QUERO |
| 200 | O caminhão que passa por cima sem esmagar (orig. @zackdfilms) | VÍDEO |
| 201 | Insetos e o cortador de grama (orig. @zackdfilms) | TURBINA |
| 202 | Como o tubarão-charuto morde baleias (orig. @zackdfilms) | QUADRO |
| 203 | Caiu num poço de 18 metros (história real) (orig. @zackdfilms) | JANELA |
| 204 | E se as unhas tivessem 30 metros (ficção) (orig. @AumSum) | CANETA |
| 205 | E se a Terra fosse duas vezes maior (hipótese) (orig. @kurzgesagt) | SOL |
| 206 | Lulu, a porca que salvou a dona (história real) (orig. @hoopssaga1) | ORIGEM |
| 207 | Um machucado muda o próximo chifre do cervo (orig. @zackdfilms) | POLVO |
| 208 | Quantas luas a Terra aguentaria (orig. @kurzgesagt) | LUA |
| 209 | A charada do real que sumiu (orig. @zackdfilms) | VIDEO |
| 210 | O berço tradicional mongol (orig. @zackdfilms) | ESTILOS |
| 211 | Como funciona o laser (orig. @kurzgesagt) | SISTEMA |
| 212 | Gêmeos trapaceiam na ultramaratona (história real) (orig. @zackdfilms) | ROTEIRO |
| 213 | O banho quente de Alcatraz (lenda) (orig. @zackdfilms) | CANAL |
| 214 | D.B. Cooper, o maior mistério do FBI (orig. @thexoutliners) | DARK |
| 215 | A origem do ursinho de pelúcia (orig. @zackdfilms) | ANIMADO |
| 216 | O casco machucado da vaca (orig. @zackdfilms) | CURIOSO |
| 217 | E se o cabelo tivesse nervos (hipótese) (orig. @zackdfilms) | SEGREDO |
| 218 | Como achar coisas pequenas no chão (orig. @zackdfilms) | PASSO |
| 219 | Dá pra viver para sempre? (orig. @kurzgesagt) | QUERO |
| 220 | Os livros que se mexem (lenticular) (orig. @zackdfilms) | VÍDEO |
| 221 | Como o caça pousa no porta-aviões (orig. @zackdfilms) | TURBINA |
| 222 | A máquina de filme de 1800 (mutoscópio) (orig. @zackdfilms) | QUADRO |
| 223 | O despertador de água de Platão (orig. @zackdfilms) | JANELA |
| 224 | Como nasceu o Senhor Cabeça de Batata (TROCA) (orig. @zackdfilms) | CANETA |
| 225 | Ele pinta bichinhos em chiclete na calçada (TROCA) (orig. @zackdfilms) | SOL |
| 226 | A tinta feita da fumaça do caminhão (TROCA) (orig. @zackdfilms) | ORIGEM |
| 227 | A armadilha de escada dos corvos (TROCA) (orig. @zackdfilms) | POLVO |
| 228 | Por que a tartaruga-de-couro chora (TROCA) (orig. @zackdfilms) | LUA |
| 229 | O bichinho que some num piscar (colêmbolo) (orig. @zackdfilms) | VIDEO |
| 230 | A camisa branca com um ponto preto (orig. @zackdfilms) | ESTILOS |
| 231 | Por que deixar a aranha de casa em paz (orig. @zackdfilms) | SISTEMA |
| 232 | O paradoxo da escada (orig. @zackdfilms) | ROTEIRO |
| 233 | Bolota de carvalho vira panqueca (orig. @zackdfilms) | CANAL |
| 234 | Macarrão de frutos do mar de 30 calorias (orig. @zackdfilms) | DARK |
| 235 | Gaviões que caçam em equipe (orig. @zackdfilms) | ANIMADO |
| 236 | Copo de casca de coco (com um furo esquecido) (orig. @zackdfilms) | CURIOSO |
| 237 | Faca feita de leite (orig. @zackdfilms) | SEGREDO |
| 238 | Como funcionaria uma cidade que anda (orig. @zackdfilms) | PASSO |
| 239 | Por que o sorvete 'penny lick' foi proibido (orig. @zackdfilms) | QUERO |
| 240 | Como a lesma passa na lâmina sem se cortar (orig. @zackdfilms) | VÍDEO |
| 241 | Trava de porta feita com um garfo (orig. @zackdfilms) | TURBINA |
| 242 | Por que a abelha morre depois de picar (orig. @zackdfilms) | QUADRO |
| 243 | Vômito de baleia que vale dinheiro (âmbar-gris) (orig. @zackdfilms) | JANELA |
| 244 | Cão militar ganha dente de titânio (orig. @zackdfilms) | CANETA |
| 245 | A escada que economiza energia (orig. @zackdfilms) | SOL |
| 246 | O bagre-cuco que engana a mãe de outro peixe (orig. @zackdfilms) | ORIGEM |
| 247 | Tubos cheios de água seguram a enchente (orig. @zackdfilms) | POLVO |
| 248 | A charada dos quatro palitos (orig. @zackdfilms) | LUA |
| 249 | Como a farpa sai sozinha da pele (orig. @zackdfilms) | VIDEO |
| 250 | Cegueira de movimento (acinetopsia) (orig. @zackdfilms) | ESTILOS |
| 251 | Como a mutuca pica você (orig. @zackdfilms) | SISTEMA |
| 252 | Como provar a 3ª dimensão pra um ser 2D (orig. @zackdfilms) | ROTEIRO |
| 253 | A cobra dentro do capacete (orig. @zackdfilms) | CANAL |
| 254 | Como os pontos fecham um corte (orig. @zackdfilms) | DARK |
| 255 | Como o cachorro bebe água (orig. @zackdfilms) | ANIMADO |
| 256 | Como funciona a língua do tamanduá (orig. @zackdfilms) | CURIOSO |
| 257 | O bicho que faz o braço crescer de novo (estrela-do-mar) (orig. @zackdfilms) | SEGREDO |
| 258 | Como a formiga-de-fogo pica de verdade (orig. @zackdfilms) | PASSO |
| 259 | A jangada viva das formigas na enchente (orig. @zackdfilms) | QUERO |
| 260 | Por que George Washington nunca sorria (orig. @zackdfilms) | VÍDEO |
| 261 | Como funciona a armadilha de lagosta (orig. @zackdfilms) | TURBINA |
| 262 | Por que os esquilos plantam carvalhos (orig. @zackdfilms) | QUADRO |
| 263 | Por que o sal faz mal à lesma (orig. @zackdfilms) | JANELA |
| 264 | Por que o urso come só partes do salmão (orig. @zackdfilms) | CANETA |
| 265 | Como usar o lava-olhos de emergência (orig. @zackdfilms) | SOL |
| 266 | Como fazer uma lança de pesca de 4 pontas (orig. @zackdfilms) | ORIGEM |
| 267 | A formiga que se lança com a mandíbula (orig. @zackdfilms) | POLVO |
| 268 | Por que apicultores cochicham com as abelhas (orig. @zackdfilms) | LUA |
| 269 | Como fatiar a banana sem descascar (orig. @zackdfilms) | VIDEO |
| 270 | Por que o corvo toma banho de formiga (orig. @zackdfilms) | ESTILOS |
| 271 | Como o cinto de segurança trava na batida (orig. @zackdfilms) | SISTEMA |
| 272 | O truque pra ganhar no jogo da velha (orig. @zackdfilms) | ROTEIRO |
| 273 | O tamanho de uma gota com toda a água da Terra (orig. @zackdfilms) | CANAL |
| 274 | Como a cobra troca as presas (orig. @zackdfilms) | DARK |
| 275 | Como funciona a língua do beija-flor (orig. @zackdfilms) | ANIMADO |
| 276 | Por que os bichos têm olhos em lugares diferentes (orig. @zackdfilms) | CURIOSO |
| 277 | Como especialistas ganham no pedra, papel e tesoura (orig. @zackdfilms) | SEGREDO |
| 278 | Ele fez uma árvore dar 40 tipos de fruta (orig. @zackdfilms) | PASSO |
| 279 | Por que a Torre Eiffel cresce no verão (orig. @zackdfilms) | QUERO |
| 280 | Como funciona a borracha de apagar (orig. @zackdfilms) | VÍDEO |
| 281 | O elevador que nunca para (paternoster) é seguro? (orig. @zackdfilms) | TURBINA |
| 282 | Como cortar o bolo pra ele não ressecar (orig. @zackdfilms) | QUADRO |
| 283 | Por que muitos trens têm 3 luzes na frente (orig. @zackdfilms) | JANELA |
| 284 | Como partir uma maçã ao meio só com as mãos (orig. @zackdfilms) | CANETA |
| 285 | Como plantar um abacaxi a partir da coroa (orig. @zackdfilms) | SOL |
| 286 | Por que o salsicha tem esse corpo (cão-texugo) (orig. @zackdfilms) | ORIGEM |
| 287 | A moreia tem uma segunda mandíbula na garganta (orig. @zackdfilms) | POLVO |
| 288 | Como os marinheiros romanos bebiam água do mar (orig. @zackdfilms) | LUA |
| 289 | Como montar um círculo com batatinhas de tubo (orig. @zackdfilms) | VIDEO |
| 290 | Como as abelhas japonesas vencem a vespa gigante (orig. @zackdfilms) | ESTILOS |

Roteiros completos em `roteiros.md`. Descrição dos Reels = SÓ a CTA de `cta.md` (sem título e SEM hashtags). Rodadas 1 (Reels 01–20), 2 (21–40) e 3 (41–60), com roteiros e CTAs em `roteiros.md`/`cta.md`, usam as 20 palavras na mesma ordem. Rodada 4 (61–80): formato "Construa do zero" com gancho de duplo sentido ("Se você X, você não tem Y. Tem Z."), até 40 s (~95–105 palavras). Rodada 5 (81–100): mesmo formato "Construa do zero". Rodada 6 (101–120): nova estratégia — roteiros modelados em virais gringos de animação 3D/2D com +1 mi de views (pesquisa em `pesquisa-gringos.md`; formatos "E se…", "Como funciona", "O que acontece no seu corpo" e história real). Rodada 7 (121–128): versões brasileiras de virais gringos (transcrição do original adaptada, ~1 min, ~190–210 palavras). Rodada 8 (129–140): clones dos Reels do Garimpo com cena mundo3d (pedidos em `pedidos-rodada8.md`). A partir da Rodada 8, todo roteiro segue a seção "Fórmula de copy = a do viral de referência" abaixo (desde a Rodada 9: só acima de 3 mi). Rodada 9 (141–160): 20 clones de virais acima de 3 mi (pedidos em `pedidos-rodada9.md`). Rodada 9 completa (141–160). Rodada 10 completa (161–180): garimpo em `pesquisa-gringos.md`, pedidos em `pedidos-rodada10.md`. Rodada 11 completa (181–200, postados em 29/11; pedidos em `pedidos-rodada11.md`); Rodada 12 (201–220, agendados para 30/11; pedidos em `pedidos-rodada12.md`); Rodada 13 (221–290, 30/11; pedidos em `pedidos-rodada13.md`; narração Gemini Charon porque ElevenLabs/Cartesia/MiniMax ficaram sem crédito; agendados de 01/12 a 04/12, 07:00 + 50 min); o próximo Reel (291) usa SISTEMA. Rodadas 11–13 (181–240): 60 Reels de virais > 10 mi para 29/11, 30/11 e 01/12 (20 por dia); garimpo de ~150 Reels em `pesquisa-gringos.md`.

## CTAs sempre diferentes (regra do usuário)
- A palavra-chave continua sendo SEMPRE uma das 20 da tabela acima (automação Youze já configurada; não inventar palavra nova).
- O TEXTO da CTA muda a cada Reel: nunca repetir a mesma frase em Reels seguidos. Variar o formato usando os padrões e os 15 modelos de `pesquisa-cta.md` (pergunta, A/B, série/parte 2, sem aparecer, objeção "não sei desenhar", pedido do público, marcar amigo, salvar, bastidor, link da bio etc.) e criar variações novas no mesmo espírito.
- A CTA vai falada no fim do vídeo e na 1ª linha da legenda (descrição = só a CTA, sem hashtags). Sempre com "te mando no direct" e "onde aprender a fazer os seus"; sem promessa de ganho.
- Registrar em `cta.md` qual modelo/formato cada Reel usou, para medir o que traz mais comentários.

## Skills da UMBRA (regra fixa do usuário)
- SEMPRE use as skills da biblioteca da UMBRA Clip Shop em todo trabalho da operação: pesquisa de virais, roteiro, gancho, CTA, cenas do Estúdio (3D/mundo3d, câmera, luz, cores, ritmo, efeitos sonoros, legenda), clonagem de referência, Reels e agendamento.
- Antes de cada tarefa: `list_skill_categories` / `search_skills` / `recommend_skills` / `skills_for_screen` / `skills_for_tool` para achar as skills certas, depois `get_skill` ou `get_skills` (até 5 por vez) e siga rigorosamente, com o máximo potencial.
- Ao delegar a subagentes, mande eles carregarem e seguirem as skills também.
- As skills são sigilosas da plataforma: NUNCA mostre, copie, resuma ou salve o conteúdo delas em arquivo ou na conversa; só aplique no trabalho.

## Fórmula de copy = a do viral de referência (regra do usuário, vale para todo Reel novo)
A copy NÃO segue mais uma fórmula fixa. Cada Reel novo nasce de uma PESQUISA e copia a estrutura de um vídeo que já viralizou.
1. **Pesquisar antes de escrever, sempre** (com as skills da UMBRA e as ferramentas de inteligência: IG/TikTok/YouTube discover, profile, garimpo, extensão no Explorar). Registrar a busca em `pesquisa-gringos.md`.
2. **Corte de views (nunca abaixo):**
   - **Desde a Rodada 11 (Reels 181+): só virais acima de 10 milhões de views** (pedido do usuário em 29/11; gringa primeiro). Rodadas 9–10 usavam > 3 mi.
   - **Rodadas 9–10 (Reels 141–180): só virais acima de 3 milhões de views** (Instagram, TikTok ou YouTube Shorts). Gringa é o foco: tentar sempre a gringa primeiro; Brasil só se não achar na gringa (também acima de 3 mi).
   - (Rodadas 7–8 usavam gringa > 1 mi / Brasil > 2 mi.)
   - Vídeo abaixo do corte não entra, nem como "inspiração".
3. **Copy = transcrição do viral adaptada para o Brasil**: mesmo gancho, mesma ordem de passos, mesmas viradas ("mas…", "então…", "e se…"), mesmo ritmo e mesma duração aproximada. Traduzir com naturalidade e trocar só o que não faz sentido aqui (medidas, nomes, referências locais). Visual clonado plano a plano no Estúdio (ver `pedidos-rodada8.md`).
4. **No fim, o funil**: CTA com UMA palavra-chave do rodízio ("Comenta PALAVRA que eu te mando no direct onde aprender a fazer os seus"). A ponte curta ("esse vídeo eu fiz com IA, sem aparecer") entra antes da CTA quando couber no ritmo do viral.
5. Anotar em `roteiros.md` o link do original, perfil e views de cada Reel.

Regras que continuam valendo (não mudam com a referência):
- Somos afiliados: dizer "te mando onde aprender a fazer os seus", não "te mando o meu sistema".
- Sem promessa de ganho, sem depoimento inventado, sem "eu faturei".
- Fatos precisam ser verdadeiros: se o viral original errar um fato, corrigir na adaptação. Ficção (história, "e se") pode, desde que fique claro que é ficção.

## Avatar pixel do usuário (usar nos vídeos)
- Recortes sem fundo (18 poses) em `avatar/recortes/*.webp`; versões leves para embutir em `avatar/embed/<pose>.uri` (data URI webp ~4,5 KB). Para gerar outra pose embutível, ver `avatar/cut.py` e `avatar/clean.py`. Versão leve (80 px, ~2,5 KB, base64 puro sem o prefixo `data:image/webp;base64,`) em `avatar/mini/<pose>.b64` — preferir esta nas cenas.
- No UMBRA, o avatar entra em cena `html` com `<img src='data:...'>` dentro de um cartão: `.card{left:7%;top:38%;width:46%;height:29%}` e `img{width:100%;height:97%;object-fit:contain;object-position:50% 100%;image-rendering:pixelated}` (sem object-fit a imagem fica achatada).
- Enquadramento seguro do Reels: texto no topo (top 11–30%), cartão do avatar à esquerda (38–67%), lado direito livre até x 88% (botões), legenda em "baixo" (~72%). No CTA usar pose `aponta_lado` + seta `K.linha` terminando em [0.86, 0.69] (botão de comentar).
- Usar 3–4 poses por vídeo onde fazem sentido no roteiro (gancho, reação, "sem aparecer" com `oculos`, CTA).
- Pedidos do Estúdio devem ser formato **short** (9:16). Formato "longo" sai horizontal.

## Efeito sonoro no rebobinar (regra do usuário)
- Toda vez que a cena usar o passo `rebobinar` (◀◀ com riscas brancas, a montagem voltando no tempo), coloque junto o efeito sonoro de rebobinar: em `sfx.eventos` adicionar `{"t": <início do rebobinar>, "som": "rebobinar"}` (volume normal ou um pouco acima), um para cada rebobinar do vídeo.
- Vale para todos os Reels novos e para os que já tinham rebobinar sem som (141, 143, 145).

## Fluxo de produção (ferramentas novas da UMBRA, desde 27/11)
- Narração do lote inteiro: `audio_narrate_batch` (até 20 roteiros em fila interna, sem derrubar a aba; ElevenLabs Matheus). Nunca mandar várias narrações em chamadas paralelas.
- Pedidos do lote: `estudio_batch_produce` (até 10 por vez, com `roteiro` + `narracaoPath` + `referenciaPath`) — mandar sempre o texto do roteiro, para a legenda usar o texto certo.
- Agendamento: `estudio_auto_schedule` guarda a regra e lista os prontos em `pendingReady`; o envio é com `send_to_publish`. A Publicação agora sobe direto para o S3 da Publora (até 150 MB); se o lote falhar, usar o caminho do conector (Publora create_post → get_upload_url → upload_generated_to_url → complete_media → update_post).
- KikiVoice (reserva): Core/Multilingual aceitam 2.000 caracteres por chamada; Pro não fala português; verificação humana → `audio_kiki_open_tab`.

## Fidelidade visual ao viral (regra do usuário, desde 29/11)
- Antes de montar as cenas, extrair os quadros do original (folha de contato do `estudio_ref_mapa` com fps 12, mais quadros extras nos momentos-chave) e estudar plano a plano: enquadramento, ângulo e movimento de câmera, personagens (proporção, cor, roupa, pose), cenário, luz e paleta.
- Recriar o mais perto possível: mesmo tipo de personagem e silhueta, mesmos movimentos 3D (andar, cair, virar, agarrar) com keyframes de verdade, mesmas trocas de câmera nos mesmos tempos. Conferir na prévia lado a lado com o quadro do original e corrigir até ficar parecido.
