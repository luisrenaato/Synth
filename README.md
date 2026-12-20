# 🤟 Synth — Libras ao Vivo

Aplicativo web que reconhece o alfabeto manual de Libras pela câmera, mostra a letra na tela e a fala em voz alta — incluindo as letras com movimento e um modo treino.

<a href="https://developer.mozilla.org/pt-BR/docs/Web/JavaScript"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="30" alt="JavaScript"></a> <a href="https://developers.google.com/mediapipe"><img src="https://cdn.jsdelivr.net/npm/simple-icons@v13/icons/mediapipe.svg" width="30" alt="MediaPipe"></a>

![Web Speech API](https://img.shields.io/badge/Web Speech API-voz-blue?style=flat)

## 📋 Sobre

O Libras ao Vivo usa a câmera do computador ou do celular para acompanhar os pontos da mão em tempo real e classificar o sinal feito. Quando uma letra é reconhecida com estabilidade, ela aparece em destaque na tela e é falada em voz alta pela síntese de voz do navegador.

Além das letras estáticas, o projeto reconhece as letras que exigem movimento — Ç, H, J, K e Z — analisando a trajetória recente da mão. E como cada pessoa faz os sinais de um jeito, o sistema permite **ensinar as próprias letras**: o usuário grava amostras do seu sinal e o classificador passa a reconhecê-lo.


---

## ✨ Funcionalidades

| Funcionalidade | Descrição |
|---|---|
| Reconhecimento em tempo real | Acompanha os 21 pontos da mão e desenha o esqueleto sobre o vídeo |
| Alfabeto completo | Letras estáticas e as letras com movimento (Ç, H, J, K, Z) |
| Voz alta | Fala a letra reconhecida e as frases do treino |
| Modo treino | Sorteia uma letra, confere o sinal do usuário e conta os acertos |
| Calibração pessoal | Grava amostras do sinal de cada pessoa (30 por gravação, até 120 guardadas por letra) para o sistema aprender o jeito dela; as amostras ficam salvas no navegador |
| Painel do alfabeto | Grade com todas as letras, o significado de cada sinal e a indicação de quais têm movimento |
| Tema claro e escuro | Acompanha a preferência do sistema |


---

## 🤟 Alfabeto em Libras

O alfabeto do Synth tem 27 sinais: as 26 letras de A a Z e o Ç. O reconhecimento funciona de dois jeitos:

- **Pela pose (22 letras):** o sistema mede o estado de cada dedo — esticado, meio curvado ou fechado — junto com a posição do polegar e a orientação da mão (para cima, para baixo ou de lado). A letra só é confirmada quando a mesma pose se repete por 10 quadros seguidos (a trava de estabilidade), para não trocar de letra a cada tremida da mão.
- **Pelo movimento (5 letras: Ç, H, J, K e Z):** essas começam numa pose conhecida e são confirmadas pela trajetória da mão nos instantes seguintes — o desenho no ar, a subida, a rotação ou o balanço. Se a mão está se mexendo numa pose que pode virar letra com movimento, o sistema espera o movimento terminar antes de aceitar a letra estática.

Por cima das regras, vale a calibração pessoal: quem grava amostras de uma letra (30 por gravação, até 120 guardadas por letra, salvas no navegador) passa a ser reconhecido pela comparação com as próprias amostras, e não mais pela regra geral. Nas letras com movimento, a calibração grava a pose base (o J, por exemplo, grava o I).

O projeto está em desenvolvimento e o reconhecimento vai sendo refinado letra a letra. Pares parecidos — como D e G, U e R, T e W — se diferenciam por detalhes finos de posição, e é nesses casos que a calibração pessoal mais ajuda.

| Letra | Como fazer | No Synth |
|---|---|---|
| A | Punho fechado, com o polegar esticado para cima. | Pose: os quatro dedos fechados e o polegar afastado. |
| B | Mão aberta, dedos juntos para cima e polegar dobrado sobre a palma. | Pose: os quatro dedos esticados e o polegar recolhido junto à palma. |
| C | Mão curvada em forma de C. | Pose: os quatro dedos meio curvados, com o polegar a meia distância da ponta do indicador. |
| Ç | Mão em C, balançando levemente. | Movimento: a pose do C se mantém enquanto o pulso balança de um lado para o outro, sem sair do lugar. A calibração grava a pose base (C). |
| D | Indicador para cima; os outros dedos fechados e o polegar encostado neles. | Pose: só o indicador esticado, com a ponta do polegar encostada no dedo médio. |
| E | Punho fechado, com o polegar dobrado por baixo dos dedos. | Pose: punho fechado com o polegar recolhido, sem cruzar na frente dos dedos (se cruzar, vira S). |
| F | Polegar e indicador formam um círculo; os outros dedos esticados para cima. | Pose: pinça entre polegar e indicador, com médio, anelar e mindinho esticados. |
| G | Indicador para cima, com os outros dedos e o polegar fechados ao lado. | Pose: só o indicador esticado, com o polegar longe do dedo médio (é o detalhe que separa o G do D). |
| H | Indicador e médio esticados, girando. | Movimento: a pose do V (ou do U) se mantém enquanto a mão gira; o sistema mede a rotação. A calibração grava a pose base (V). |
| I | Punho fechado com o mindinho para cima. | Pose: só o mindinho esticado e o polegar recolhido. |
| J | Mindinho para cima, desenhando um J no ar. | Movimento: a pose do I se mantém enquanto a ponta do mindinho desenha o J; o sistema acompanha o caminho do dedo. A calibração grava a pose base (I). |
| K | Indicador e médio esticados e separados, subindo. | Movimento: a pose do V (ou do U) se mantém enquanto a mão sobe; o sistema mede o deslocamento para cima. A calibração grava a pose base (V). |
| L | Indicador para cima e polegar para o lado, formando um L. | Pose: só o indicador esticado, com o polegar bem afastado. |
| M | Mão virada para baixo, com três dedos esticados (indicador, médio e anelar). | Pose com orientação: a mão apontando para baixo, com três dedos esticados. |
| N | Mão virada para baixo, com dois dedos esticados (indicador e médio). | Pose com orientação: a mão apontando para baixo, com dois dedos esticados. |
| O | Dedos curvados tocando o polegar, formando um O. | Pose: pinça entre polegar e indicador, com os demais dedos fechados. |
| P | Mão de lado, com indicador e médio esticados apontando para o lado. | Pose com orientação: a mão de lado, na horizontal, com dois dedos esticados. |
| Q | Mão virada para baixo, com o indicador apontando para baixo. | Pose com orientação: a mão apontando para baixo, com só o indicador esticado. |
| R | Indicador e médio cruzados, para cima. | Pose: dois dedos esticados e juntos, com o cruzamento detectado pela posição relativa das pontas (é o que separa o R do U). |
| S | Punho fechado, com o polegar cruzado na frente dos dedos. | Pose: punho fechado com o polegar atravessado na frente dos dedos (é o que separa o S do A e do E). |
| T | Dedos esticados juntos para cima, com o polegar dobrado na frente. | Pose: indicador, médio e anelar esticados, com indicador e médio bem juntos (é o que separa o T do W). |
| U | Indicador e médio esticados e juntos, para cima. | Pose: dois dedos esticados e unidos, sem cruzar. |
| V | Indicador e médio esticados e separados, em V. | Pose: dois dedos esticados e afastados um do outro. |
| W | Indicador, médio e anelar esticados e separados. | Pose: três dedos esticados, com indicador e médio afastados (é o que separa o W do T). |
| X | Mão de lado, com o indicador dobrado em gancho e os outros dedos fechados. | Pose: o indicador meio curvado, em gancho, e os outros dedos fechados. |
| Y | Polegar e mindinho esticados, com os outros dedos fechados. | Pose: só o mindinho esticado, com o polegar bem afastado (é o que separa o Y do I). |
| Z | Indicador para cima, desenhando um Z no ar. | Movimento: a pose do D (ou do G) se mantém enquanto a ponta do indicador desenha um Z; o sistema confere se o caminho passou pelos quatro cantos do desenho. A calibração grava a pose base (D). |

Nas letras com movimento, faça o gesto de forma ampla e sem pressa, com a mão inteira visível para a câmera.


---

## 🗂️ Estrutura do repositório

| Caminho | O que é |
|---|---|
| `index.html` | O aplicativo inteiro: interface, reconhecimento, classificação, treino e calibração |
| `teste-camera.html` | Página simples para testar se a câmera abre |
| `README.md` | Este arquivo |


---

## 🛠️ Tecnologias

| Tecnologia | Uso |
|---|---|
| JavaScript (puro) | Reconhecimento, classificação dos sinais e interface |
| MediaPipe Hands | Detecção dos pontos da mão na imagem da câmera |
| Web Speech API | Síntese de voz que fala as letras |
| HTML5 e CSS3 | Interface (vídeo em tela cheia, painel lateral e avisos) |
| Google Fonts | Fonte Outfit |


---

## 🚀 Como executar

A câmera não funciona abrindo o arquivo direto (file://); é preciso servir a página:

1. Clone o repositório e abra a pasta no VS Code.
2. Instale a extensão **Live Server** (Ritwick Dey).
3. Clique com o botão direito em `index.html` e escolha **Open with Live Server**.
4. Clique em "Ligar a câmera" e mostre a mão.

Se a câmera não abrir, teste o `teste-camera.html` do mesmo jeito para isolar o problema.


---

---

## 🎯 Como usar bem (passo a passo)

1. **Ligue a câmera** e deixe a mão inteira dentro do quadro, com luz de frente — o esqueleto de 21 pontos desenhado sobre o vídeo confirma que a mão foi encontrada.
2. **Faça a letra e segure um instante.** A confirmação pede a mesma pose por 10 quadros seguidos; se você trocar rápido demais, o sistema entende que ainda está no meio do gesto.
3. **Nas letras com movimento (Ç, H, J, K, Z)**, comece pela pose base e faça o desenho amplo e sem pressa — é a trajetória, e não a pose parada, que confirma a letra.
4. **Se uma letra confunde sempre com outra** (os pares difíceis são D×G, U×R e T×W), abra a calibração, grave as amostras do seu jeito de fazer aquela letra e teste de novo: a partir daí vale a comparação com as suas amostras.
5. **No modo treino**, o sistema sorteia a letra e confere o seu sinal — é o jeito de praticar o alfabeto inteiro e ver onde você erra, com a voz falando cada acerto.

## 🔒 Privacidade

- A câmera é pedida **só com vídeo, sem áudio** (`audio: false`), e o reconhecimento roda no próprio navegador.
- As amostras da calibração pessoal ficam salvas **no navegador de quem gravou** (até 120 por letra) — não são enviadas para servidor nenhum; apagar os dados do site apaga as amostras junto.
- Para funcionar, a página carrega o MediaPipe Hands e a fonte Outfit de CDN pública (jsDelivr e Google Fonts), então a primeira abertura precisa de internet.

## ⚠️ Limites conhecidos

- É um protótipo de **alfabeto manual** (datilologia), não um tradutor de Libras: sinais de palavras e frases têm gramática própria e não estão no escopo.
- Luz fraca, mão cortada no quadro ou fundo muito movimentado derrubam a qualidade dos pontos e, com ela, o reconhecimento.
- Pares parecidos (D×G, U×R, T×W) dependem de detalhe fino de posição — a calibração pessoal é o caminho previsto para esses casos.
- A voz usa a síntese do navegador; a qualidade e o idioma dependem das vozes instaladas no aparelho.

## 📌 Status

Protótipo funcional e em evolução, com reconhecimento, treino e calibração pessoal operando no navegador.

## 🎤 Roteiro de apresentação (1 minuto)

1. **Problema (10s):** quem está aprendendo o alfabeto manual de Libras treina sozinho e não sabe se a pose está certa.
2. **Cena (30s):** ligue a câmera, faça uma letra estática e segure — o esqueleto de 21 pontos aparece, a letra é confirmada e a voz fala. Depois faça uma letra com movimento (J ou Z), desenhando amplo.
3. **Treino (10s):** abra o modo treino: o sistema sorteia a letra e confere o seu sinal, então dá para praticar o alfabeto inteiro vendo onde erra.
4. **Limite honesto (10s):** é protótipo de alfabeto manual, não tradutor de Libras; luz fraca e pares parecidos (D×G, U×R, T×W) ainda pedem calibração pessoal.

## ❓ Perguntas frequentes

- **Precisa instalar alguma coisa?** Não há build: sirva a página (Live Server, por exemplo), porque a câmera não abre em `file://`. A primeira abertura precisa de internet para carregar MediaPipe Hands e a fonte Outfit de CDN.
- **O vídeo da câmera sai do aparelho?** Não: a câmera é pedida só com vídeo, sem áudio, e o reconhecimento roda no próprio navegador. As amostras de calibração ficam salvas no navegador de quem gravou.
- **Por que a letra demora um instante para confirmar?** A confirmação pede a mesma pose por 10 quadros seguidos, para não registrar o meio do gesto como se fosse a letra.
- **E as letras com movimento?** Ç, H, J, K e Z são confirmadas pela trajetória: comece pela pose base e desenhe o movimento amplo e sem pressa.
- **Uma letra confunde sempre com outra. E agora?** Os pares difíceis são D×G, U×R e T×W. Grave amostras do seu jeito de fazer a letra na calibração pessoal e teste de novo.
- **Isso traduz Libras?** Não: é um protótipo de alfabeto manual (datilologia). Sinais de palavras e frases têm gramática própria e estão fora do escopo.
- **E a acessibilidade?** O HUD usa `aria-live="polite"`, os botões de voz/menu/fechar e cada letra do alfabeto têm `aria-label` (o de voz também `aria-pressed`), e `prefers-reduced-motion` desliga as transições — tudo conferido em `index.html`. Limite honesto: ainda não foi testado com usuário de leitor de tela, e o reconhecimento em si depende de enxergar a própria mão no quadro.
- **A câmera não abre. Como descubro o motivo?** Abra o `teste-camera.html`: ele mostra se o endereço é seguro (https/localhost), quantas câmeras foram encontradas e, se der erro, traduz o nome dele — `NotAllowedError` é permissão negada, `NotReadableError` é outro programa usando a câmera e `NotFoundError` é nenhuma câmera detectada (conferido em `teste-camera.html`).
- **Como a voz escolhe o idioma?** Ela procura uma voz `pt-BR` (depois qualquer voz em português), fala a 0,95× e cancela a fala anterior antes de falar a letra nova, para não enfileirar letras atrasadas (conferido em `index.html`).
- **Dá para mostrar as duas mãos?** Não: o rastreamento está configurado para **uma mão** (`maxNumHands: 1`, confiança mínima de detecção 0,6 e de rastreio 0,5), e a tecla **Esc** fecha o painel lateral aberto (conferido em `index.html`).
- **Por que a imagem aparece espelhada?** De propósito, como num espelho: vídeo e esqueleto ficam dentro de `.mirror` com `transform: scaleX(-1)`, para a mão na tela acompanhar o seu movimento. A câmera pedida é a frontal (`facingMode: "user"`), com reserva para qualquer câmera se a frontal não responder — sempre só vídeo, sem áudio (conferido em `index.html`).
- **Como funciona o placar do modo treino?** Cada acerto soma 1 e trava a contagem por 1,6 segundo antes de sortear a próxima letra, para a mesma pose não contar duas vezes; o sorteio nunca repete a letra anterior e avisa "Essa tem movimento" nas letras de trajetória. O placar zera ao começar um treino novo e não é salvo — fechar a página apaga a pontuação (conferido em `index.html`).
- **Dá para apagar a calibração?** Sim: "Apagar essa" remove só as amostras da letra selecionada (nas letras com movimento, as da posição base) e "Apagar tudo" limpa todas; a exclusão vale na hora no navegador, sem servidor envolvido (conferido em `index.html`).
- **Como a calibração decide a letra?** Ela compara a pose atual com todas as amostras gravadas, pega as **5 mais próximas** e faz uma votação ponderada (amostra mais perto pesa mais, `1/(distância+0,05)`). Se nem a amostra mais próxima estiver perto o bastante (distância acima de 1,3), nenhuma letra aprendida é aceita. Quando há letra aprendida, ela vale antes das regras fixas — e uma letra que já tem amostras suas não volta a ser reconhecida pela regra genérica, só pelas suas amostras (conferido em `index.html`).
- **Como a gravação da calibração funciona?** Ao gravar, o sistema espera **2 segundos** para você preparar o sinal (sem mão visível, ele pede para tentar de novo) e captura **30 quadros** da pose, mostrando a contagem na tela. Cada letra guarda no máximo **120 amostras**: passando disso, a mais antiga sai para a nova entrar. O salvamento no navegador acontece só no fim da gravação (conferido em `index.html`).
- **E se a calibração salva estiver corrompida ou o navegador estiver sem espaço?** A página não quebra: a leitura das amostras é protegida (`try/catch`) e, se o dado salvo não puder ser lido, ela começa com a calibração vazia; se o salvamento falhar (por exemplo, armazenamento cheio), o erro é ignorado e o reconhecimento segue funcionando na sessão — só as amostras novas é que não ficam guardadas para a próxima abertura (conferido em `index.html`, chave `libras-samples-v2`).
- **A câmera deu erro na tela inicial. E agora?** A mensagem já diz o motivo em português e o botão vira "Tentar de novo": permissão bloqueada pede liberar no cadeado ao lado do endereço; endereço inseguro pede https ou localhost (não abrir direto do arquivo); nenhuma câmera encontrada e câmera ocupada por outro programa têm aviso próprio. Se a câmera abrir mas o leitor de mãos (MediaPipe, via CDN) não carregar, o aviso é outro — verificar a internet e recarregar — porque são duas etapas separadas (conferido em `index.html`, `CAM_ERRORS` e `loadTracker`).
- **Tem modo escuro e funciona no celular com notch?** O tema acompanha o aparelho automaticamente (`prefers-color-scheme: dark` troca cartão, tinta, linhas e destaque, sem botão próprio), a página usa `viewport-fit=cover` e respeita as áreas seguras (`env(safe-area-inset-top)`) no HUD e nos botões, e quem navega por teclado vê o foco com contorno de 3px (`:focus-visible`) — tudo conferido em `index.html`.
- **E se eu virar/girar a tela com a câmera ligada?** O desenho do esqueleto se reajusta sozinho: ao redimensionar a janela, o canvas volta a ocupar a largura e a altura atuais (`fitCanvas` no evento `resize`, em `index.html`). O reconhecimento também não empilha quadros: enquanto um quadro está sendo processado, o próximo espera (`busy` no laço `loop`), então aparelho lento perde quadro em vez de atrasar tudo.
- **A voz já vem ligada? Dá para desligar de vez?** Ela vem ligada a cada abertura da página (`voiceOn` começa `true`) e o botão de voz desliga na hora, cancelando inclusive a fala em andamento. A escolha não é salva: o único dado guardado no navegador são as amostras de calibração, então recarregar a página religa a voz (conferido em `index.html`).
