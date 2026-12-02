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
```mermaid
graph LR
    A[Entrada do Usuário: Chat / Webhook] --> B[n8n: AI Agent Node]
    B <--> C[Memória de Contexto: Window Buffer]
    B <--> D[LLM: Groq API]
    B --> E[Resposta Personalizada / Integração WhatsApp]

Como funciona na prática:
Este segundo fluxo implementa um agente conversacional projetado para atendimento corporativo humanizado, capaz de manter o histórico da conversa em tempo real.

    Raciocínio e Baixa Latência: Conectado à API da Groq, permitindo respostas rápidas para simular um atendimento fluido.

    Memória Conversacional (Context Window): Configuração de módulo de memória no agente para reter informações fornecidas durante a sessão (como o nome do cliente e o histórico recente da conversa), garantindo personalização contínua sem repetir perguntas.

    Evolução de Canal (WhatsApp): A arquitetura central e as regras de negócio do agente foram validadas em ambiente de chat/webhook como etapa preparatória (MVP) para a integração final com a API do WhatsApp, isolando a lógica da IA das restrições de homologação do canal de mensageria.

Stack Tecnológica e Integrações

    Orquestração de Fluxos: n8n (AI Agent, Webhooks, nós de lógica condicional)

    Inteligência Artificial e Inferência: Groq API (modelos de linguagem de alta velocidade) e gestão de memória de sessão (Buffer Memory)

    Protocolos e Integrações: APIs REST, Webhooks e manipulação de payloads em JSON

    Canais Integrados: Google Forms, Gmail e arquitetura preparada para WhatsApp Business API

Decisões Técnicas, Segurança e Qualidade

    Desacoplamento entre Inteligência e Canal: Ao validar o agente conversacional com memória antes de finalizar o acoplamento complexo com a API do WhatsApp, garanti que a regra de negócio e o comportamento da IA pudessem ser testados de forma isolada e segura.

    Engenharia de Prompt e Guardrails: O prompt do agente foi estruturado com instruções de sistema rígidas para capturar dados-chave (como o nome do usuário), manter o tom institucional e evitar respostas fora do escopo comercial.

    Validação de Payload (JSON): Antes do acionamento das APIs de envio (e-mail ou mensageria), o fluxo valida a existência e a formatação dos campos recebidos para evitar falhas de execução em cascata.

    Segurança de Credenciais: Uso de gerenciamento nativo de credenciais do n8n para isolamento de chaves de API (como a chave da Groq).

Melhorias Futuras (Roadmap)

    Conclusão da Integração WhatsApp (Meta Cloud API / Evolution API): Finalizar o conector de entrada e saída para produção no WhatsApp, aproveitando o agente e a memória já validados.

    Persistência em Banco Relacional (MySQL): Migrar a memória volátil de sessão para um banco de dados estruturado, permitindo recuperar o histórico de clientes recorrentes entre diferentes dias.

    Observabilidade e Tratamento de Erros: Implementar fluxo paralelo (Error Trigger) com logs e alertas em caso de indisponibilidade ou limite de requisições (rate limit) da API externa.
