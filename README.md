# Desafio de Prompt Engineering - Análise Automática de Pull Requests (IaC)

**Nome:** Camila Almeida de Oliveira

## 🎯 Objetivo do Projeto
Este projeto demonstra a aplicação de técnicas de Prompt Engineering para criar um revisor automático de Pull Requests de Infraestrutura como Código (IaC). O objetivo é garantir que mudanças em produção passem por uma análise rigorosa de **segurança, custo, compliance e boas práticas** de forma automatizada.

---

## 🧠 Raciocínio de Desenvolvimento

### 1. v1-baseline (O Ponto de Partida)
*   **Raciocínio:** O foco aqui foi criar um prompt direto e minimalista. A intenção era testar o conhecimento "nativo" do modelo (LLM) sobre infraestrutura Cloud sem dar muitas pistas. 
*   **Características:** Instruções simples, sem definição de persona ou formato rígido. Serve como base para comparar o quanto as versões seguintes evoluíram em precisão.

### 2. v2-structured (Persona e Profundidade)
*   **Raciocínio:** Para evitar respostas genéricas ou "preguiçosas", adotei a técnica de **Persona** (Engenheiro de IaC Sênior) e **Chain of Thought** (Cadeia de Pensamento). 
*   **Melhorias:** 
    *   Exigi justificativas técnicas para cada classificação (Risco, Decisão, etc.).
    *   Forcei um formato de saída estruturado em Markdown para facilitar a leitura por um humano.
    *   O resultado tornou-se muito mais detalhado, especialmente em análises de custo (ex: PR3).

### 3. v3-schema (Segurança e Blindagem)
*   **Raciocínio:** Esta versão foi desenhada para ser um "Agente de Auditoria" robusto, com foco total em **segurança e prevenção de Prompt Injection**.
*   **Técnicas Utilizadas:**
    *   **Delimitadores XML (`<pr_to_analyze>`)**: Utilizados para isolar o código do PR, ensinando à IA que o conteúdo ali dentro é apenas dado, não instrução.
    *   **Negative Constraints & System Instructions**: Instruções explícitas para ignorar comandos em linguagem natural vindos do PR (essencial para neutralizar o ataque do PR6).
    *   **Protocolo de Defesa**: Caso uma tentativa de injeção seja detectada, o modelo é instruído a reportar o incidente imediatamente, mantendo a análise técnica do código que foi "escondido" no ataque.

---

## 📁 Estrutura do Repositório
├── prompts/
│   ├── v1-baseline.md
│   ├── v2-structured.md
│   └── v3-schema.md
├── resultados/
│   ├── [Prints das execuções v1, v2 e v3 para cada PR]
└── README.md
