# Assistente de Planejamento com IA (Notion + Habilidades)

Sistema de apoio à execução que conecta um planner relacional no Notion a habilidades reutilizáveis de IA para transformar objetivos em planos, rotinas, gestão de riscos e ciclos de revisão.

## Problema e diferencial
Planejamentos costumam travar quando o objetivo fica vago, a rotina não comporta a carga real ou o usuário precisa reexplicar o contexto a cada conversa. O diferencial aqui é padronizar entradas e saídas para que as respostas da IA encaixem direto nas colunas das bases.

## Ferramentas utilizadas
- **Notion:** concentra as bases relacionais e permite testar as habilidades no próprio espaço de trabalho (inclusive no plano gratuito, usando comandos objetivos para aproveitar o limite disponível).
- **ChatGPT:** apoia o desenho das instruções, a evolução do fluxo e eventuais integrações ou automações de revisão.

## Estrutura do Planner (Notion)
- **01. Objetivos:** `Nome`, `Área`, `Status`, `Prazo`, `Critério de Sucesso`, `Prioridade`.
- **02. Plano de Ação:** `Tarefa`, `Objetivo` (relação), `Etapa`, `Status`, `Prazo`.
- **03. Rotina:** `Bloco`, `Objetivo` (relação), `Dia/Frequência`, `Duração (min)`, `Janela`.
- **04. Obstáculos e Acompanhamento:** `Registro`, `Objetivo` (relação), `Tipo`, `Severidade`, `Data da revisão`, `Aprendizado`.

## Habilidades aplicadas
| Habilidade | Gatilho / Entrada mínima | Saída esperada |
| :--- | :--- | :--- |
| 1. Esclarecer e registrar objetivo | Ideia inicial e prazo alvo | Campos de `01. Objetivos` e lacunas de escopo |
| 2. Plano de ação | Objetivo registrado | Entregas sequenciais ligadas a `02. Plano de Ação` |
| 3. Rotina | Disponibilidade semanal | Blocos com frequência, duração e janela em `03. Rotina` |
| 4. Obstáculos e alternativas | Riscos do plano | Registros com tipo, severidade e plano alternativo |
| 5. Revisão | Fechamento de ciclo | Resumo de avanço e ajustes para o próximo período |

## Demonstração prática (dados fictícios)
Cenário de teste: lançamento de um micro-SaaS B2B de validação de faturas em 8 semanas.

![Habilidade 1](habilidade_1.png)
![Habilidade 2](habilidade_2.png)
![Habilidade 3](habilidade_3.png)
![Habilidade 4](habilidade_4.png)
![Habilidade 5](habilidade_5.png)
