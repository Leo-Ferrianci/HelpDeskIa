# HelpDesk AI

**Aplicação web inteligente para gestão de chamados internos, com triagem assistida por IA.**

![OutSystems ODC](https://img.shields.io/badge/OutSystems-ODC-E01F26?style=for-the-badge)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-3.5%20Flash--Lite-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![Low-Code](https://img.shields.io/badge/Low--Code-Web%20App-6C4FE0?style=for-the-badge)

[Acessar a aplicação](https://personal-qdqr570b-dev.outsystems.app/HelpDeskAI/) · [Repositório](https://github.com/Leo-Ferrianci/HelpDeskIa) · [Vídeo Pitch](https://youtu.be/LBUQPcNQcqE) · [Capturas de tela](#7-capturas-de-tela) · [Como testar](#8-como-testar--links)

## Sumário

1. [Resumo do Projeto](#1-resumo-do-projeto)
2. [Problema e Solução Proposta](#2-problema-e-solução-proposta)
3. [Principais Funcionalidades](#3-principais-funcionalidades)
4. [Arquitetura Canvas e Estrutura de Dados](#4-arquitetura-canvas-e-estrutura-de-dados)
5. [Tecnologias Utilizadas](#5-tecnologias-utilizadas)
6. [Recurso de IA e Automação](#6-recurso-de-ia-e-automação)
7. [Capturas de Tela](#7-capturas-de-tela)
8. [Como Testar / Links](#8-como-testar--links)
9. [Autor](#9-autor)

## 1. Resumo do Projeto

O **HelpDesk AI** centraliza a abertura, o acompanhamento e a análise de chamados internos de suporte. Construído em OutSystems Developer Cloud (ODC), ele reúne um dashboard executivo, a gestão de tickets com histórico e uma integração com o Google Gemini que sugere categoria, prioridade, resumo e resposta para cada chamado.

| | |
|---|---|
| **Curso** | Graduação em IA e Automação Digital (2º Semestre) |
| **Disciplina** | Desenvolvimento de Aplicações Web Low Code |
| **Plataforma** | OutSystems Developer Cloud (ODC) |
| **Entrega** | Dezembro de 2026 |

## 2. Problema e Solução Proposta

### Problema

Muitas empresas ainda gerenciam chamados internos por planilhas, e-mails e controles manuais. Com isso, o histórico de atendimento fica fragmentado, os prazos são difíceis de acompanhar e os gestores não têm uma visão consolidada da operação.

### Solução

Uma aplicação web inteligente em ODC que reúne chamados, histórico, métricas e triagem automatizada por IA em um só lugar. O projeto é autoral e **não é uma cópia do projeto "Fale Conosco"** desenvolvido nas aulas.

### Público-alvo

| Perfil | Uso principal |
|---|---|
| **Solicitantes internos** | Abertura de chamados de Hardware, Software, Access e Network |
| **Agentes de suporte/TI** | Triagem, execução e resolução dos chamados |
| **Gestores** | Acompanhamento de indicadores, SLA e atrasos |

## 3. Principais Funcionalidades

- **Dashboard executivo** ([Figura 1](#figura-1)): KPIs de Total de Tickets, Abertos e Resolvidos; gráficos por Status, por Prioridade e de Tendência do Tempo de Resolução; e tabelas de acompanhamento.
- **Gestão completa de tickets** ([Figura 2](#figura-2)): listagem com busca, ordenação, paginação e filtros por status, prioridade e categoria.
- **Detalhes do ticket (`TicketDetail`)** ([Figura 3](#figura-3)): informações organizadas nas abas **Ticket**, **Histórico do Ticket** e **Análises de IA**.
- **Análise com IA sob demanda**: o botão **Gerar Análise com IA** usa o `ButtonLoading` para exibir o carregamento e impedir cliques duplicados.
- **Feedback visual imediato** ([Figura 4](#figura-4)): notificação de sucesso com o componente **Custom Toast Notification**, do OutSystems Forge.
- **Leitura facilitada**: a coluna **Resumo** usa truncagem CSS (*ellipsis*), com o texto completo disponível em tooltip.

Implementação no ODC Studio: **fluxo da ação** ([Figura 5](#figura-5)) e **estrutura de dados** ([Figura 6](#figura-6)).

## 4. Arquitetura Canvas e Estrutura de Dados

A aplicação segue os princípios da Arquitetura Canvas, separando responsabilidades em três camadas:

| Camada | Elementos | Responsabilidade |
|---|---|---|
| **Interface** | `Dashboard`, `Tickets`, `TicketDetail` (com `ToastNotification` e `ButtonLoading`) | Telas e interação com o usuário |
| **Core** | `Ticket`, `TicketHistory`, `AIAnalysis` e a Server Action `GenerateAIAnalysis` | Dados transacionais, auditoria e regras de negócio |
| **Foundation** | `SLARule`, static entities (`Category`, `Priority`, `Status`), Custom Toast Notification e integração REST `PostGeminiflashlatest` | Configuração, domínio e serviços reutilizáveis |

### Entidades principais

| Entidade | Função | Decisões de modelagem |
|---|---|---|
| `Ticket` | Entidade central de chamados | Referencia `Category`, `Priority`, `Status` e `User` (solicitante obrigatório e responsável opcional) |
| `TicketHistory` | Auditoria das alterações | Delete Rule em **Protect**, para preservar a trilha de auditoria |
| `AIAnalysis` | Sugestões geradas pela IA | Permite múltiplas análises por ticket; categoria e prioridade são opcionais |
| `SLARule` | Regras de prazo por prioridade | Índice único em `PriorityId`, para evitar regras duplicadas |

### Relacionamentos

```mermaid
erDiagram
    Category ||--o{ Ticket : classifica
    Priority ||--o{ Ticket : prioriza
    Status ||--o{ Ticket : define
    User ||--o{ Ticket : solicita
    Ticket ||--o{ TicketHistory : registra
    User ||--o{ TicketHistory : altera
    Ticket ||--o{ AIAnalysis : recebe
    Category |o--o{ AIAnalysis : sugerida
    Priority |o--o{ AIAnalysis : sugerida
    Priority ||--o| SLARule : determina
```

**Legenda:** `||` exatamente um · `|o` / `o|` zero ou um · `o{` zero ou muitos.

- **`TicketHistory.TicketId`** (1:N): um ticket pode ter vários registros de histórico. A Delete Rule em **Protect** impede excluir um ticket que tenha histórico, preservando a trilha de auditoria.
- **`SLARule.PriorityId`** (1:0..1): cada prioridade tem no máximo uma regra de SLA. O **índice único** evita regras duplicadas por prioridade.

A estrutura de dados no ODC Studio pode ser vista na [Figura 6](#figura-6).

## 5. Tecnologias Utilizadas

| Tecnologia | Uso no projeto |
|---|---|
| **OutSystems Developer Cloud (ODC)** | Interface, lógica, banco de dados e publicação da aplicação |
| **Google Gemini API** | Modelo `gemini-3.5-flash-lite`, consumido via REST |
| **OutSystems Forge: Custom Toast Notification** | Notificações visuais (Marcelo Ferreira, v1.1.0) |

## 6. Recurso de IA e Automação

### Fluxo da análise

O fluxo da ação de tela está ilustrado na [Figura 5](#figura-5).

1. O usuário clica em **Gerar Análise com IA** e `IsGeneratingAI` passa a `True`, ativando o spinner.
2. A Server Action `GenerateAIAnalysis` monta o prompt e chama o Gemini via REST.
3. O JSON retornado é desserializado, e a categoria e a prioridade são mapeadas para as static entities.
4. A sugestão é gravada em `AIAnalysis` e a lista de análises é atualizada.
5. O toast confirma a conclusão e `IsGeneratingAI` volta a `False`.

### Prompt e configuração

O prompt restringe a resposta a um JSON compacto, com limites que controlam o consumo de tokens e o tempo de resposta:

| Parâmetro | Valor |
|---|---|
| Descrição do ticket enviada | até 1000 caracteres |
| `summary` | até 150 caracteres |
| `suggestedResponse` | até 400 caracteres |
| `MaxOutputTokens` | 1024 |
| `ThinkingBudget` (`ThinkingConfig`) | 0 |

Exemplo ilustrativo dos principais campos da resposta:

```json
{
  "suggestedCategory": "Software",
  "suggestedPriority": "High",
  "summary": "Exportação de faturas gera páginas em branco no PDF.",
  "suggestedResponse": "Olá! Identificamos o problema relatado e estamos verificando a causa."
}
```

### Mapeamento das sugestões

A conversão para as static entities ignora diferenças entre maiúsculas e minúsculas (*case-insensitive*). Se um valor não puder ser mapeado, o campo fica vazio sem interromper o fluxo.

| Campo | Valores aceitos |
|---|---|
| `suggestedCategory` | Hardware, Access, Software, Network |
| `suggestedPriority` | Low, Medium, High, Critical |

### Escolha do modelo

Durante a validação, o modelo anterior atingiu o limite gratuito de **20 requisições por dia (RPD)**. A migração para o `gemini-3.5-flash-lite`, com **500 RPD** no plano gratuito, resolveu o bloqueio de cota e reduziu a latência e os timeouts.

### Tratamento de exceções

Os handlers `CommunicationException` (por exemplo, em um *504 Gateway Timeout*) e `AllExceptions` exibem uma mensagem ao usuário e garantem a reposição de `IsGeneratingAI = False`, para que o botão nunca fique travado em carregamento.

### Uso responsável (*Human-in-the-loop*)

As saídas da IA são registradas em `AIAnalysis` apenas como **sugestões** e não sobrescrevem o ticket automaticamente. A decisão final é sempre de uma pessoa.

## 7. Capturas de Tela

<a id="figura-1"></a>

### Figura 1: Dashboard executivo

![Dashboard com KPIs, gráficos e tabela de últimos tickets resolvidos](images/dashboard.png)

*KPIs, gráficos por status e prioridade, tendência do tempo de resolução e últimos tickets resolvidos.*

<a id="figura-2"></a>

### Figura 2: Lista de tickets

![Tela Tickets com busca, filtros e listagem paginada](images/lista-de-tickets.png)

*Listagem com busca, filtros, ordenação e paginação.*

<a id="figura-3"></a>

### Figura 3: Aba Análises de IA

![Aba Análises de IA com categoria, prioridade, resumo e resposta sugeridos](images/analises-de-ia.png)

*Análise com categoria Software, prioridade High, resumo truncado e resposta sugerida.*

<a id="figura-4"></a>

### Figura 4: Toast de sucesso

![Toast "Análise de IA concluída!" sobre uma lista com três análises do mesmo ticket](images/toast-analise-concluida.png)

*Notificação exibida após a geração, em um ticket com múltiplas análises registradas.*

<a id="figura-5"></a>

### Figura 5: Fluxo da ação no ODC Studio

![Fluxo com IsGeneratingAI, GenerateAIAnalysis, Refresh, ShowToast e handlers de exceção](images/fluxo-gerar-analise-ia.png)

*Controle de carregamento, chamada à IA, atualização dos dados, toast e tratamento de exceções.*

<a id="figura-6"></a>

### Figura 6: Estrutura de dados no ODC Studio

![Aba Data do ODC Studio com as entidades e a estrutura AIAnalysisJSON](images/estrutura-de-dados-odc.png)

*Entidades da aplicação e estrutura `AIAnalysisJSON`, usada para desserializar a resposta do Gemini.*

## 8. Como Testar / Links

- **Aplicação (ODC):** <https://personal-qdqr570b-dev.outsystems.app/HelpDeskAI/>
- **Repositório / README.md:** <https://github.com/Leo-Ferrianci/HelpDeskIa>
- **Vídeo Pitch:** <https://youtu.be/LBUQPcNQcqE>

### Passo a passo

1. Acesse o [link da aplicação](https://personal-qdqr570b-dev.outsystems.app/HelpDeskAI/).
2. Navegue pelo **Dashboard** e confira os KPIs, gráficos e tabelas.
3. Abra o menu **Tickets** e selecione um ticket.
4. Vá até a aba **Análises de IA**.
5. Clique em **Gerar Análise com IA**.
6. Confira o resultado:
   - o spinner aparece no botão durante o processamento;
   - uma nova linha é criada com categoria, prioridade, resumo e resposta sugerida;
   - o toast de sucesso é exibido no canto superior direito.

> A geração depende da disponibilidade e da cota diária gratuita da API do Gemini. Se ocorrer um erro, aguarde alguns instantes e tente novamente.

## 9. Autor

**Leonardo Souza Ferrianci**

Graduação em IA e Automação Digital, 2º Semestre — Dezembro de 2026
