# IaMob Helper

SaaS de IA conversacional que qualifica leads pelo WhatsApp oficial e os entrega ao time comercial. Criei e opero o produto de ponta a ponta.

> Este repositório é um estudo de caso. O código do produto é privado.

## O problema

No mercado imobiliário, o lead chega pelo WhatsApp a qualquer hora e esfria enquanto espera um corretor. A equipe também perde tempo com quem ainda não está pronto para comprar.

## Como funciona

```mermaid
flowchart LR
  A["Lead no WhatsApp"] --> B["API oficial da Meta"]
  B --> C["IaMob Helper"]
  C --> D["Agente de IA"]
  D --> C
  C --> E["CRM"]
  C --> F["Atendente humano"]
```

## O que construí

- **Agentes por cliente**, cada um com instruções e base de conhecimento próprias
- **Versões de prompt**, com autor e nota da mudança, para saber o que mudou em cada ajuste
- **Campanhas de disparo** agendadas, com modelos aprovados pela Meta
- **Integração com CRM**, com mensagens disparadas quando o lead muda de etapa
- **Passagem para atendimento humano**, com texto, áudio e mídia

## Decisões técnicas

- **Isolamento no banco:** vários clientes usam o mesmo sistema. A separação é feita com Row Level Security no Postgres, para que um erro de tela não exponha dados de outro cliente.
- **Modelo configurável:** modelos de IA são descontinuados. Já precisei trocar o que estava em uso, e hoje o modelo é uma configuração.
- **Segurança:** depois de um pentest, conduzi as correções. O site chegou à nota A no securityheaders.com.

## Um problema real

Um cliente relatou que os leads tinham parado de responder às campanhas. Fui aos dados antes de mexer no prompt: os leads respondiam, mas as conversas ficavam sem responsável e não apareciam para a equipe.

| Mês | Conversas de campanha sem responsável |
|---|---|
| Agosto de 2026 | 760 de 1.007 |
| Setembro de 2026, após a correção | 2 de 634 |

## Números

5,6 mil leads e 28 mil mensagens na base, em dezembro de 2026.

## Tecnologias

Next.js, TypeScript, Supabase (PostgreSQL), Vercel, WhatsApp Cloud API, LLMs (Llama e Gemini)

---

[Outros projetos](https://github.com/yclaudy/portfolio) · [LinkedIn](https://www.linkedin.com/in/yuri-claudy)
