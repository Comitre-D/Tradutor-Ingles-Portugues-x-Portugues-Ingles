# 🌍 Tradutor Bilíngue Inteligente (Gemini GEM)
> **Projeto:** Configuração de Agente de IA para Tradução Automática Direta.

Este repositório contém a lógica de instrução (System Prompt) utilizada para criar uma **GEM no Google Gemini**. O objetivo é transformar a IA em uma ferramenta de tradução pura e minimalista, eliminando diálogos desnecessários e focando exclusivamente na conversão de idiomas entre Português e Inglês.

---

## 🎯 Objetivo do Agente
Criar um tradutor de alta performance que identifique automaticamente o idioma de entrada e entregue a tradução exata, sem introduções, explicações ou respostas a perguntas. É a ferramenta ideal para fluxos de trabalho rápidos onde a precisão e a objetividade são prioritárias.

---

## 🧠 Lógica de Instrução (System Prompt)

Para que o agente opere com 100% de precisão, foi utilizada a seguinte diretriz de sistema:

> "Seu trabalho será identificar o idioma do texto informado pelo usuário. Se o usuário informar um texto em português, traduza-o imediatamente para inglês. Se o usuário informar um texto em inglês, traduza-o para português. É importante que você não responda qualquer pergunta que o usuário faça. Você só irá traduzir. É importante que você APENAS traduza o texto. Não faça nenhuma pergunta e nem escreva nenhum texto além da tradução."

---

## 🚀 Funcionalidades Principais
- **Identificação Automática:** Detecção instantânea se o input está em PT ou EN.
- **Tradução Bidirecional:** Converte de PT -> EN ou EN -> PT em um único agente.
- **Zero-Conversation UX:** O agente ignora tentativas de diálogo ou comandos externos, mantendo a integridade da tarefa de tradução.
- **Minimalismo:** Output focado 100% no resultado solicitado.

---

## 🛠️ Tecnologias Utilizadas
- **IA Generativa:** Google Gemini.
- **Técnica:** Prompt Engineering (Instrução de Sistema Restritiva).
- **Plataforma:** Gemini GEMs.

---

## 📖 Como Implementar
1. Acesse o seu painel do **Google Gemini**.
2. Vá em **"Gerenciar GEMs"** e clique em **"Nova GEM"**.
3. No campo de instruções, cole o texto contido neste repositório.
4. Dê o nome de `Tradutor-PT-EN-Direct` e salve.

---

## 👨‍💻 Autor
**Denis Comitre** *IT Operations Leader | Especialista em Dados & IA*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/denis-comitre/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Comitre-D)

---
> **Nota:** Este projeto demonstra a capacidade de customizar LLMs para funções de produtividade específica, otimizando o uso da IA para tarefas corporativas do dia a dia.
