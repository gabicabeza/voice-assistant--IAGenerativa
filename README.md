# Voice Assistant com IA Generativa (Whisper + ChatGPT + gTTS)

## Descrição do Projeto

Este projeto foi desenvolvido como parte do Bootcamp GENAI (DIO + Bradesco) com o objetivo de integrar diferentes tecnologias de Inteligência Artificial para criar um fluxo completo de interação por voz.

A aplicação realiza:

1. Gravação de áudio pelo navegador (via Python e JavaScript no Google Colab)
2. Transcrição automática utilizando Whisper (OpenAI)
3. Processamento da transcrição com modelo de linguagem (API ChatGPT)
4. Conversão da resposta em áudio utilizando Google Text-to-Speech (gTTS)

O resultado é um mini assistente virtual capaz de ouvir, interpretar e responder ao usuário por voz.

---

## 🏗️ Arquitetura do Projeto

Fluxo da aplicação:

Usuário → Gravação de Áudio → Whisper (Speech-to-Text)  
→ Modelo LLM (Processamento de Linguagem Natural)  
→ gTTS (Text-to-Speech) → Resposta em Áudio

---

## 🛠️ Tecnologias Utilizadas

- Python
- Google Colab
- JavaScript (MediaStream Recording API)
- Whisper (OpenAI)
- OpenAI ChatCompletion API
- gTTS (Google Text-to-Speech)
- IPython Display

---

## 🎤 1. Gravação de Áudio

A gravação é feita utilizando Python e JavaScript dentro do Google Colab através da MediaStream Recording API.

O áudio capturado é:
- Convertido para Base64
- Decodificado em Python
- Salvo como arquivo `.wav`

Essa abordagem permite capturar áudio diretamente do navegador.

---

## 2. Transcrição com Whisper

Foi utilizado o modelo `small` do Whisper para realizar a transcrição do áudio gravado.

O modelo converte automaticamente fala em texto considerando o idioma configurado (pt).

---

## 3. Processamento com Modelo de Linguagem

A transcrição é enviada para a API da OpenAI (ChatCompletion), que gera uma resposta contextual baseada no conteúdo falado pelo usuário.

Modelo utilizado no desenvolvimento:
- GPT-4

Observação: Para execução real é necessário possuir API Key válida com billing ativo.

---

## 4. Conversão de Texto em Voz

A resposta gerada pelo modelo é convertida novamente em áudio utilizando a biblioteca gTTS.

O áudio final é reproduzido automaticamente para o usuário.

---

## Objetivo Técnico

Este projeto demonstra:

- Integração entre front-end (JavaScript) e back-end (Python)
- Uso de modelos de IA para Speech-to-Text
- Uso de LLM para processamento de linguagem natural
- Conversão Text-to-Speech
- Orquestração de múltiplas APIs em um único fluxo

---

## Observação Importante

Atualmente, a API da OpenAI exige billing ativo para execução das requisições.

Por esse motivo, o código encontra-se estruturado e documentado, porém a execução completa depende de uma API Key válida com créditos disponíveis.

---

## Aprendizados

Durante o desenvolvimento foram explorados conceitos como:

- Manipulação de áudio em ambientes interativos
- Processamento assíncrono com JavaScript
- Integração com APIs externas
- Boas práticas de organização de código
- Tratamento de variáveis de ambiente para segurança


