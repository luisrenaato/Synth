# 🤟 Synth — Libras ao Vivo

Aplicativo web que reconhece o alfabeto manual de Libras pela câmera, mostra a letra na tela e a fala em voz alta — incluindo as letras com movimento e um modo treino.

![JavaScript](https://img.shields.io/badge/JavaScript--F7DF1E?style=flat&logo=javascript&logoColor=black) ![MediaPipe](https://img.shields.io/badge/MediaPipe-Hands-0097A7?style=flat) ![Web Speech API](https://img.shields.io/badge/Web Speech API-voz-blue?style=flat)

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
| Calibração pessoal | Grava até 30 amostras por letra para o sistema aprender o sinal de cada pessoa; as amostras ficam salvas no navegador |
| Painel do alfabeto | Grade com todas as letras, o significado de cada sinal e a indicação de quais têm movimento |
| Tema claro e escuro | Acompanha a preferência do sistema |


---

## 🖐️ As letras com movimento

| Letra | Como é o sinal |
|---|---|
| J | Mindinho para cima, desenhando um J |
| K | Dois dedos em V, subindo |
| H | Dois dedos girando |
| Ç | Mão em C balançando |
| Z | Indicador desenhando um Z |

Faça o movimento de forma ampla e sem pressa, com a mão inteira visível.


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

## 📌 Status

Protótipo funcional e em evolução, com reconhecimento, treino e calibração pessoal operando no navegador.
