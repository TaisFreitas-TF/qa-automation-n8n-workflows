# 📦 Workflows n8n

Este repositório contém **workflows do n8n** desenvolvidos com foco em **QA, Automação de Testes e Integrações entre Sistemas**.

O projeto tem como objetivo demonstrar, de forma prática, conhecimentos em **automação de processos, validação de fluxos, integração de APIs e testes de ponta a ponta**, utilizando o **n8n** como ferramenta principal de orquestração.

---

## 🚀 O que é o n8n?

O **n8n** é uma ferramenta de automação de fluxos de trabalho (workflow automation) que permite integrar APIs, bancos de dados, serviços web, ferramentas de comunicação e sistemas internos de forma visual e flexível.

Principais vantagens:

* 🔹 Open source
* 🔹 Alta capacidade de customização
* 🔹 Integrações com centenas de serviços
* 🔹 Suporte a JavaScript em nós personalizados

---

## 🧩 Estrutura do Repositório

```
workflows-n8n/
├── workflows/
│   ├── nome-do-workflow.json
│   ├── integracao-api.json
│   └── automacao-processo.json
├── docs/
│   └── descricao-dos-workflows.md
├── .gitignore
└── README.md
```

---

## 📂 Workflows Disponíveis

| Workflow                  | Descrição                                                  | Foco em QA / Automação      |
| ------------------------- | ---------------------------------------------------------- | --------------------------- |
| Teste de API Automatizado | Validação de status code, payload e regras de negócio      | Testes de API               |
| Integração de Sistemas    | Integração entre sistemas distintos com validação de dados | Integrações                 |
| Automação de Processos    | Execução automática de tarefas com condições e regras      | Automação                   |
| Monitoramento de Fluxos   | Detecção de falhas e alertas automáticos                   | Qualidade e Observabilidade |

> ⚠️ Os workflows estão disponíveis em formato `.json` e podem ser importados diretamente no n8n.

---

## 🧪 Descrição Padrão dos Workflows (Modelo)

### 📌 Nome do Workflow

**Teste de API – Validação de Dados e Regras de Negócio**

### 🎯 Objetivo

Automatizar a validação de uma API REST, garantindo que as respostas atendam aos requisitos funcionais, regras de negócio e padrões de qualidade esperados.

### 🔄 Descrição do Fluxo

Este workflow executa chamadas automáticas a uma API, valida o **status code**, estrutura do **payload**, tipos de dados retornados e regras de negócio definidas. Em caso de falha, o fluxo pode registrar logs ou acionar alertas automáticos.

### 🧩 Principais Etapas

* Disparo automático (Webhook ou Cron)
* Requisição HTTP para API
* Validação de status code (200, 201, 400, etc.)
* Validação de campos obrigatórios e tipos de dados
* Verificação de regras de negócio
* Tratamento de erros e respostas inválidas

### 🛠️ Tecnologias e Recursos Utilizados

* n8n
* HTTP Request Node
* Function Node (JavaScript)
* JSON
* Webhooks

### 🧪 Tipo de Teste Aplicado

* Teste de API
* Teste Funcional
* Validação de Integração

### 📈 Benefícios

* Redução de testes manuais
* Detecção rápida de falhas em integrações
* Padronização de validações
* Aumento da confiabilidade dos sistemas integrados

---

---

## 📥 Como Importar um Workflow no n8n

1. Acesse o painel do n8n
2. Clique em **Import workflow**
3. Selecione o arquivo `.json` desejado
4. Configure as credenciais necessárias
5. Ative o workflow

---

## 🔐 Credenciais e Segurança

Por segurança:

* Nenhuma credencial sensível é armazenada neste repositório
* Tokens, chaves de API e senhas devem ser configurados diretamente no n8n
* Utilize variáveis de ambiente sempre que possível

---

## 🛠️ Tecnologias Utilizadas

* n8n
* APIs REST
* Webhooks
* JSON
* JavaScript (Function Nodes)
* Conceitos de QA (validação, cenários, regras de negócio)
* Automação de processos e integrações

---

## 📌 Objetivos do Projeto

* Demonstrar competências técnicas relevantes para vagas de **QA**, **QA Automation** e **Integrações**
* Criar fluxos automatizados para **validação de dados**, **testes de integrações** e **processos automatizados**
* Aplicar conceitos de **testes funcionais**, **testes de API** e **validação de regras de negócio**
* Desenvolver workflows reutilizáveis, organizados e documentados
* Servir como **portfólio profissional** voltado ao mercado de tecnologia

---

## 📈 Próximos Passos

* Adicionar novos workflows
* Documentar fluxos com diagramas
* Criar exemplos de uso real
* Versionar workflows por tipo de automação

---

## 👩‍💻 Autora

**Taís dos Santos Freitas**
Graduada em Análise e Desenvolvimento de Sistemas
Foco em QA, Automação e Integrações

---

## ⭐ Contribuições

Sugestões e melhorias são bem-vindas!
Sinta-se à vontade para abrir issues ou pull requests.

---

📌 *Este repositório faz parte do meu portfólio profissional.*
