# Estratégias de Resposta aos Riscos

## Contexto

Esta etapa apresenta estratégias de resposta para os riscos mais relevantes identificados e analisados no projeto de desenvolvimento do aplicativo móvel para agendamento de consultas médicas.

As estratégias foram definidas com base no cenário apresentado, considerando a fase intermediária do projeto, a integração crítica com o sistema externo de prontuário, as alterações solicitadas no fluxo de agendamento e a capacidade atual da equipe.

As respostas consideram quatro abordagens principais:

- Evitar: alterar o plano para eliminar o risco.
- Mitigar: reduzir a probabilidade ou o impacto do risco.
- Transferir: compartilhar ou deslocar parte da responsabilidade para terceiros.
- Aceitar: acompanhar o risco de forma consciente, quando ele estiver dentro de um limite tolerável.

## Estratégias Propostas

| ID | Risco | Estratégia Proposta | Justificativa da Escolha | Possíveis Ações Associadas |
|---|---|---|---|---|
| R01 | Instabilidade na integração com o sistema de prontuário | Mitigar | A integração é crítica para a entrega, mas não pode ser totalmente controlada pela equipe do aplicativo. Por isso, a melhor resposta é reduzir o impacto da instabilidade. | Criar testes específicos para a integração; registrar falhas encontradas; acompanhar a estabilidade do sistema externo; definir critérios mínimos para considerar a integração pronta. |
| R02 | Falta de documentação clara da API externa | Mitigar | A falta de documentação pode aumentar o tempo de desenvolvimento da funcionalidade e gerar retrabalho. Como não é possível eliminar totalmente essa dependência, a equipe deve reduzir a incerteza técnica. | Levantar dúvidas técnicas; documentar internamente os comportamentos identificados; validar premissas com os responsáveis pelo sistema externo; registrar decisões técnicas tomadas durante a integração. |
| R03 | Dependência crítica de sistema externo | Mitigar | Como a integração com o prontuário é essencial para a entrega, aceitar o risco sem ação poderia comprometer o projeto. A mitigação permite maior controle sobre impactos e dependências. | Mapear funcionalidades dependentes do prontuário; priorizar testes da integração; definir plano de acompanhamento; sinalizar aos stakeholders os impactos da dependência externa. |
| R04 | Alterações de requisitos no fluxo de agendamento | Mitigar | As mudanças já foram solicitadas em uma fase intermediária, podendo gerar retrabalho. A mitigação reduz o impacto por meio de refinamento e controle das alterações. | Refinar as novas regras com stakeholders; avaliar impacto antes da implementação; atualizar backlog e critérios de aceite; priorizar somente alterações necessárias para a entrega. |
| R05 | Atraso no cronograma | Mitigar | O atraso pode ocorrer não apenas pelo aumento da carga de trabalho, mas também pelas revisões e itens que surgiram fora do escopo inicial. A mitigação permite replanejar antes que o impacto aumente. | Reavaliar prazos; renegociar escopo e prioridades; separar itens essenciais de melhorias; comunicar impactos de prazo; ajustar o planejamento conforme a capacidade real da equipe. |
| R06 | Sobrecarga da equipe | Mitigar | A equipe é reduzida e já relatou aumento da carga de trabalho. Mitigar é adequado para reduzir pressão e evitar queda de produtividade. | Redistribuir tarefas; limitar trabalho em paralelo; revisar prioridades; evitar novas demandas sem análise de impacto; proteger tempo da equipe para correções e testes. |
| R07 | Gargalo na validação e testes | Mitigar | Há apenas 1 tester, e o volume de validações pode aumentar com mudanças de requisitos e integração externa. A mitigação reduz o risco de atraso e defeitos. | Priorizar testes das funcionalidades críticas; antecipar cenários de teste; envolver desenvolvedores em validações iniciais; planejar homologações por partes. |
| R08 | Redução da qualidade da entrega | Mitigar | A pressão por prazo, o retrabalho e o acúmulo de demandas podem comprometer a qualidade. A resposta deve reduzir a chance de defeitos e entregas incompletas. | Definir critérios mínimos de qualidade; revisar funcionalidades alteradas; garantir testes nos fluxos críticos; evitar entregas sem validação adequada. |
| R09 | Ambiguidade nas alterações solicitadas | Evitar | Se as novas regras forem implementadas sem clareza, podem gerar retrabalho. O risco pode ser evitado ao impedir o início da implementação antes da validação dos requisitos. | Realizar refinamento com stakeholders; registrar as regras aprovadas; confirmar critérios de aceite; não iniciar desenvolvimento de regras ambíguas sem validação. |

## Priorização das Ações

As ações mais urgentes devem se concentrar nos riscos classificados como críticos na análise qualitativa:

1. Instabilidade na integração com o prontuário.
2. Falta de documentação clara da API externa.
3. Alterações no fluxo de agendamento.
4. Possível atraso no cronograma.

Esses riscos devem receber atenção prioritária porque afetam diretamente a entrega do projeto, o esforço da equipe e a previsibilidade dos prazos.

## Justificativa Geral

A estratégia predominante escolhida foi a mitigação, pois a maioria dos riscos não pode ser completamente eliminada neste momento do projeto. A integração externa, por exemplo, é crítica e faz parte do escopo, portanto não pode simplesmente ser removida sem afetar a entrega.

No caso das alterações de requisitos, a mitigação também é a resposta mais adequada, pois permite controlar o impacto das mudanças sem ignorar as necessidades dos stakeholders.

Para o risco de ambiguidade nas alterações solicitadas, a estratégia escolhida foi evitar, pois iniciar o desenvolvimento sem entendimento claro das novas regras aumentaria a chance de retrabalho e atraso.

## Observação sobre o Uso de IA

As estratégias propostas foram organizadas com apoio de IA Generativa, mas devem ser avaliadas pelo gerente de projetos, pela equipe técnica e pelos stakeholders antes de serem aplicadas.

A escolha final da estratégia depende do contexto real do projeto, das restrições existentes e do nível de risco que a organização está disposta a aceitar.