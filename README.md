# Agente Inteligente de Triagem e Qualificação Comercial (n8n + IA)

Sistema de automação de atendimento desenvolvido para eliminar o gargalo da triagem manual de leads e padronizar o levantamento inicial de requisitos comerciais por meio de Inteligência Artificial generativa e integrações via APIs REST.

---

## Problema Resolvido

Em fluxos comerciais tradicionais, o tempo entre o primeiro contato do cliente (via formulário ou mensagem) e a resposta da equipe gera perda de oportunidades, além de resultar em coletas de requisitos incompletas ou despadronizadas. Esta solução automatiza o primeiro atendimento, interpreta a necessidade do usuário e conduz a qualificação inicial de forma imediata.

---

## Arquitetura da Solução

O projeto foi dividido em dois fluxos principais orquestrados no **n8n**, utilizando comunicação assíncrona via Webhooks e requisições HTTP (JSON):

### Fluxo 1: Qualificação Automatizada via Formulário e E-mail

```mermaid
graph LR
    A[Cliente preenche Google Forms] -->|Trigger / Webhook| B[n8n: Captura e Validação JSON]
    B --> C[API de LLM: Análise e Personalização]
    C --> D[API Gmail: Disparo de E-mail Detalhado]

### Fluxo 2: Agente Conversacional com Memória Contextual (n8n + Groq API)

graph LR
    A[Entrada do Usuário: Chat / Webhook] --> B[n8n: AI Agent Node]
    B <--> C[Memória de Contexto: Window Buffer]
    B <--> D[LLM: Groq API]
    B --> E[Resposta Personalizada / Integração WhatsApp]
