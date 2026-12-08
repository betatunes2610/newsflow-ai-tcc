# NewsFlow AI — Redação Assistida de Notas de Mercado

## Problema de negócio

Veículos especializados no mercado publicitário recebem muitos press releases. A transformação de cada release em uma nota curta e um post social consome tempo de apuração e edição.

## Objetivo

Projetar um sistema multiagente que receba releases, classifique a relevância editorial, produza rascunhos de notas e posts, verifique afirmações com base na fonte original e encaminhe o material para decisão de um editor humano, sem publicação automática.

## Arquitetura proposta

```mermaid
flowchart TD
    A[Formulário n8n: release] --> B[WF-01: Recepção e validação]
    B --> C{Campos válidos?}
    C -->|Não| X[Registrar entrada inválida]
    C -->|Sim| D[WF-02: Agente de Triagem]
    D --> E{Jornalístico e relevante?}
    E -->|Não ou incerto| F[Sinalizar para avaliação humana]
    E -->|Sim| G[WF-03: Agente Redator]
    G --> H[WF-04: Agente Revisor]
    R[(WF-06: Base RAG do manual)] -.-> G
    R -.-> H
    H --> I{Pendências de apuração?}
    I -->|Sim| J[Aguardando apuração]
    I -->|Não| K[Aguardando editor]
    F --> L[WF-05: Gestão de pauta / Google Sheets]
    J --> L
    K --> L
    L --> M[Editor humano: aprovar, ajustar ou rejeitar]
```


## Workflows previstos

| Workflow | Responsabilidade |
|---|---|
| WF-01 — Entrada de Releases | Formulário, validação e padronização |
| WF-02 — Triagem Editorial | Editoria, relevância e publicidade disfarçada |
| WF-03 — Redação IA | Rascunho da nota e post social |
| WF-04 — Revisão Editorial | Evidências factuais, estilo e pendências |
| WF-05 — Gestão de Pauta | Registro de resultados, status e decisão editorial |
| WF-06 — Base RAG | Preparação e atualização do manual editorial |

## Skills dos agentes

| Agente | Competências | Documentação |
|---|---|---|
| Triagem Editorial | Classificar, priorizar e sinalizar conteúdo promocional | [Skills da Triagem](docs/checkpoint-01/skills/agente_triagem.md) |
| Redator Jornalístico | Sintetizar releases e produzir nota e post sem inventar fatos | [Skills do Redator](docs/checkpoint-01/skills/agente_redator.md) |
| Revisor Editorial | Verificar evidências, consultar manual RAG e apontar pendências | [Skills do Revisor](docs/checkpoint-01/skills/agente_revisor.md) |

## Ferramentas

n8n local, n8n Form Trigger, Execute Sub-workflow, Google Gemini, AI Agent, RAG/Vector Store, embeddings, Structured Output Parser, Google Sheets e GitHub.

**[Lista detalhada de ferramentas e justificativas](docs/checkpoint-01/ferramentas/ferramentas_utilizadas.md)**

## Dados e critérios de avaliação planejados

- Manual de redação simulado, exemplos editoriais e 30 releases fictícios.
- Produção de 10 notas e 10 posts para avaliação.
- Meta de zero afirmações factuais sem suporte no release.
- Meta de pelo menos 8 das 10 notas aprovadas com ajustes mínimos.
- Meta de sinalizar todos os casos publicitários presentes na amostra de teste.
- Revisão e decisão editorial humanas obrigatórias.

## Escopo do Checkpoint 1

Este checkpoint apresenta **a arquitetura proposta**, **as ferramentas previstas** e **as Skills planejadas**. Não constitui evidência de workflows implementados ou metas atingidas.

