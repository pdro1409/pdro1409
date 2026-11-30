<p align="center">
  <img src="assets/banner.png" alt="AI Engineer · LLM Agents" width="100%" />
</p>

<p align="center">
  <a href="#en">🇺🇸 English</a> · <a href="#pt">🇧🇷 Português</a>
</p>

<a id="en"></a>

# Pedro Augusto

**AI Engineer** focused on LLM agents running in production.

I lead AI and architecture for MaquinIA's CRM, used by nearly 80 real estate agencies. Its core product is an agent that handles leads 24/7 on WhatsApp and on agency websites: it understands what the client is looking for, searches properties, answers questions, books viewings, and hands the lead off to the right agent.

## In production today

| | |
|---|---|
| 🤖 **Lead-handling agent** | ~3k leads per month, ~30 s median first response, 332 viewings booked by the AI |
| 🖼️ **Computer vision** | 177k property photos classified by room type, under 1% corrected by agents |
| 🎙️ **Audio transcription** | ~28k WhatsApp voice messages transcribed per month |
| 📊 **Lead scoring** | ~6k leads scored automatically per month |
| 🔎 **Internal agents** | code review and production monitoring |

## How I build with AI

- **Business rules in code, not in the prompt.** The model interprets and writes; decisions like price, availability and hand-off live in testable code, called through tool calling with structured outputs.
- **Measure before shipping.** A conversation simulator and automated evals run on every agent change.
- **The right model for each task.** OpenAI, Claude and Gemini chosen by quality, cost and latency.
- **AI is part of the system, not an add-on.** Multi-tenant database with per-account isolation (RLS), queues, observability and deploys like any other service.

## Open source

**[grounded-agent](https://github.com/pdro1409/grounded-agent)**: a runnable version of the pattern I use in production. The LLM understands and writes, plain code decides, and a deterministic guardrail blocks any reply with a number that isn't in the database. Python, evals in CI, offline mode with no API key.

## Stack

**AI:** OpenAI API · Claude API · Gemini · tool calling · RAG · evals · MCP · Claude Code<br>
**Backend:** TypeScript · Node.js · NestJS · Python · queues and async processing<br>
**Data:** PostgreSQL · Supabase · Redis · RLS and multi-tenancy<br>
**Front end:** React · Next.js · Tailwind<br>
**Infra:** Docker · Linux · Nginx · Oracle Cloud · CI/CD

> The CRM codebase is private. Public repositories here are study projects and earlier work.

---

<a id="pt"></a>

# 🇧🇷 Português

**AI Engineer** focado em agentes de IA com LLM que rodam em produção.

Sou responsável pela IA e pela arquitetura do CRM da MaquinIA, usado por quase 80 imobiliárias. O principal produto é um agente que atende leads 24 horas no WhatsApp e no site: entende o que o cliente procura, busca imóveis, responde dúvidas, agenda visitas e passa o lead para o corretor certo.

## O que já está em produção

| | |
|---|---|
| 🤖 **Agente de atendimento** | ~3 mil leads por mês, primeira resposta em ~30 s (mediana), 332 visitas agendadas pela IA |
| 🖼️ **Visão computacional** | 177 mil fotos de imóveis classificadas por ambiente, menos de 1% corrigidas pelo corretor |
| 🎙️ **Transcrição de áudio** | ~28 mil áudios de WhatsApp transcritos por mês |
| 📊 **Lead score** | ~6 mil leads pontuados automaticamente por mês |
| 🔎 **Agentes internos** | revisão de código e monitoramento de produção |

## Como eu trabalho com IA

- **Regra de negócio em código, não no prompt.** O modelo interpreta e redige; decisões como preço, disponibilidade e para quem transferir ficam em código testável, chamadas por tool calling com saída estruturada.
- **Medir antes de publicar.** Simulador de conversas e evals automáticos rodam a cada mudança do agente.
- **Modelo certo para cada tarefa.** OpenAI, Claude e Gemini escolhidos por qualidade, custo e latência.
- **IA é parte do sistema, não um anexo.** Banco multi-tenant com isolamento por conta (RLS), filas, observabilidade e deploy como qualquer outro serviço.

## Código aberto

**[grounded-agent](https://github.com/pdro1409/grounded-agent)**: versão executável do padrão que uso em produção. O LLM entende e redige, código decide, e uma validação determinística bloqueia qualquer resposta com número que não está no banco. Python, evals no CI, modo offline sem chave de API.

## Stack

**IA:** OpenAI API · Claude API · Gemini · tool calling · RAG · evals · MCP · Claude Code<br>
**Backend:** TypeScript · Node.js · NestJS · Python · filas e processamento assíncrono<br>
**Dados:** PostgreSQL · Supabase · Redis · RLS e multi-tenant<br>
**Front:** React · Next.js · Tailwind<br>
**Infra:** Docker · Linux · Nginx · Oracle Cloud · CI/CD

> O código do CRM é privado. Os repositórios públicos aqui são projetos de estudo e trabalhos anteriores.

---

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,nodejs,nestjs,python,postgres,supabase,redis,react,nextjs,docker,linux&theme=dark" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/pdro1409p"><img src="https://img.shields.io/badge/LinkedIn-pdro1409p-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:panuness1010@gmail.com"><img src="https://img.shields.io/badge/E--mail-panuness1010%40gmail.com-6366F1?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>
