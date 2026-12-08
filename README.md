# Global Azure 2026 | UniAnchieta

Este repositório reúne os materiais, demonstrações e referenciais da oficina realizada no evento Global Azure 2026, na UniAnchieta em Jundiaí/SP, com o tema: "Criando seu primeiro AI Agent com Azure OpenAI".

## Informações do evento

- Evento: Global Azure 2026 | UniAnchieta
- Local: Jundiaí/SP
- Data: 18 de abril de 2026
- Organização: comunidade de tecnologia, Azure e inovação local
- Referência do evento: [Global Azure 2026 | UniAnchieta em Jundiaí - Sympla](https://www.sympla.com.br/evento/global-azure-2026-unianchieta/3349019?referrer=sympla.queue-it.net)

## Oficina

### Tema

Criando seu primeiro AI Agent com Azure OpenAI

### Palestrantes

- Gustavo Bigardi
  - CTO na Clarus IT
  - 6x Microsoft MVP
  - Especialista em .NET, Node.js, Azure e IA

- Marcio Nizzola
  - Principal Architect na CI&T
  - Professor na Etec de Itu
  - Microsoft MVP em Developer Technologies 2022-2026
  - Atua com .NET, Azure e IA

## Objetivo da oficina

A proposta da aula foi ir além do conceito e construir algo real: uma aplicação web .NET utilizando Azure OpenAI como agente de atendimento.

O foco não era apenas responder mensagens em texto, mas permitir que o agente:

- compreenda o contexto da conversa;
- decida quando consultar informações;
- decida quando executar uma ação;
- utilize ferramentas para enriquecer a resposta;
- simular interações reais de atendimento.

A ideia central era demonstrar como um agente pode agir como assistente inteligente, com suporte para consulta de base de conhecimento e execução de ações como abertura ou consulta de ticket.

## Agenda da oficina

- Abertura e alinhamento
- Demo do projeto pronto
- Visão da arquitetura
- Setup Azure e configuração local
- Hands-on guiado
- Testes e refinamento
- Fechamento e próximos passos

## Visão da arquitetura

A solução apresentada na apresentação mostra um fluxo prático em camadas:

```text
Usuário
  ─▶ Razor Page
  ─▶ AgentService
  ─▶ Azure OpenAI (modelo)
        │
        │
        ├─▶ decide chamar tools
        │
        ├─▶ Tool: KnowledgeBase (JSON local)
        │
        └─▶ Tool: Ticket (simulado em memória)
```

### Comportamento da aplicação

O agente era responsável por:

- receber a mensagem do usuário;
- interpretar a intenção;
- consultar a base de conhecimento quando necessário;
- decidir se deve abrir ou consultar um ticket;
- responder de forma contextualizada e executando ações com base em regras do negócio.

## Repositório de referência

A oficina também apontou um repositório com exemplo prático de implementação:

- GitHub: [gab-2026-ua-dotnet-azure-ai](https://github.com/gustavobigardi/gab-2026-ua-dotnet-azure-ai)
- Branch base: `main`
- Branch com a demo pronta: `demo-finalizada`

O material do README do projeto de referência inclui os detalhes do lab e da execução do exercício.

## Apresentação da oficina

A apresentação usada na sessão está disponível na pasta de documentação deste repositório:

- [Slides da oficina](./docs/Slides%20-%20GlobalAzure%202026.pptx)

A apresentação consolida a visão geral da palestra, a agenda, a arquitetura proposta e os passos de demonstração da solução.

## Estrutura deste repositório

```text
GlobalAzure2026/
├── README.md
├── docs/
│   └── Slides - GlobalAzure 2026.pptx
├── pictures/
├── src/
│   ├── ConsoleAgentFramework/
│   ├── FoundryAgent/
│   ├── MCPServerSample/
│   ├── MCPServerSampleHttp/
│   └── Directory.Packages.props
└── ...
```

O conteúdo aqui presente reúne exemplos de aplicação com agentes, Azure OpenAI, Microsoft Agents, MCP e arquitetura de fluxos de IA, alinhados ao tema da oficina.

## Tecnologias e conceitos abordados

- Azure OpenAI
- Agentes de IA
- Ferramentas (tools)
- Base de conhecimento local em JSON
- Simulação de tickets e ações
- Aplicações .NET com integração de IA
- Arquitetura orientada a serviços e fluxo de decisão
- MCP (Model Context Protocol) e integração de agentes

## Objetivo do material

Este repositório serve como referência para:

- estudo do tema de agentes com Azure OpenAI;
- apoio à apresentação e ao lab da oficina;
- demonstração de uma solução prática em .NET;
- material de aprendizado para pessoas que desejam começar a construir agentes inteligentes em Azure.

## Próximos passos

Para quem quiser continuar a partir da oficina, boas trilhas são:

- explorar o uso de ferramentas e chamadas estruturadas;
- evoluir a base de conhecimento para dados reais;
- implementar integrações com APIs e serviços externos;
- adicionar observabilidade, logs e monitoramento;
- testar cenários de atendimento e orquestração de agentes.

## Referências

- [Global Azure 2026 | UniAnchieta em Jundiaí - Sympla](https://www.sympla.com.br/evento/global-azure-2026-unianchieta/3349019?referrer=sympla.queue-it.net)
- [Slides da apresentação](./docs/Slides%20-%20GlobalAzure%202026.pptx)
- [Repositório de referência da demo](https://github.com/gustavobigardi/gab-2026-ua-dotnet-azure-ai)

---

Este README foi elaborado com base no evento Global Azure 2026, na descrição da oficina, nos dados públicos do Sympla e no conteúdo da apresentação disponível na pasta `docs`.
