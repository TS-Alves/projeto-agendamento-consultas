# Identificação de Riscos

## Contexto

O projeto consiste no desenvolvimento de um aplicativo móvel para agendamento de consultas médicas. O sistema inclui cadastro de usuários, gestão de agenda médica, agendamento de consultas, notificações e integração com um sistema externo de prontuário.

O projeto está em fase intermediária de desenvolvimento, com parte das funcionalidades já implementadas e outras ainda em progresso. Nas últimas semanas, foram identificados desafios relacionados à instabilidade da integração com o prontuário, falta de documentação clara da API externa, alterações de requisitos no fluxo de agendamento e aumento da carga de trabalho da equipe.

## Riscos Identificados

| ID | Categoria | Risco | Descrição | Contexto de Ocorrência |
|---|---|---|---|---|
| R01 | Técnico | Instabilidade na integração com o sistema de prontuário | A integração pode apresentar falhas ou comportamento instável, comprometendo funcionalidades dependentes do sistema externo. | Durante o desenvolvimento, testes ou uso das funcionalidades que dependem do prontuário. |
| R02 | Técnico | Falta de documentação clara da API externa | A ausência de documentação objetiva pode dificultar o entendimento da integração, gerar dúvidas técnicas e aumentar o tempo necessário para desenvolver a funcionalidade. | Durante o desenvolvimento, ajustes, correções e validações da comunicação entre o aplicativo e o sistema externo. |
| R03 | Dependência externa | Dependência crítica de sistema externo | Como a integração com o prontuário é crítica para a entrega, qualquer limitação externa pode impactar diretamente o projeto. | Quando a equipe depende do funcionamento, disponibilidade ou esclarecimentos sobre o sistema externo. |
| R04 | Escopo | Alterações de requisitos no fluxo de agendamento | Novas validações e regras de negócio podem gerar retrabalho e alterar o esforço inicialmente previsto. | Após solicitações dos stakeholders durante a fase intermediária do desenvolvimento. |
| R05 | Prazo | Atraso no cronograma | O aumento da carga de trabalho, somado às revisões de requisitos e ao surgimento de itens que não estavam previstos no escopo inicial, pode comprometer os prazos estimados. | Em períodos com acúmulo de novas demandas, revisões, correções e funcionalidades ainda em progresso. |
| R06 | Organizacional | Sobrecarga da equipe | A equipe possui 4 desenvolvedores e 1 tester, o que pode limitar a capacidade de desenvolvimento, revisão e validação. | Quando há simultaneamente integração instável, mudanças de requisito e pressão por prazo. |
| R07 | Qualidade | Gargalo na validação e testes | A existência de apenas 1 tester pode dificultar a validação adequada das funcionalidades implementadas e alteradas. | Durante a homologação do fluxo de agendamento, integração externa e funcionalidades em progresso. |
| R08 | Qualidade | Redução da qualidade da entrega | A combinação de retrabalho, pressão de prazo, revisões de escopo e aumento de carga pode elevar a chance de defeitos ou entregas incompletas. | Quando a equipe precisa acelerar entregas sem tempo suficiente para análise, testes e ajustes. |
| R09 | Escopo/Comunicação | Ambiguidade nas alterações solicitadas | As novas validações e regras de negócio podem não estar suficientemente detalhadas, exigindo validação adicional com stakeholders antes da implementação. | Durante o refinamento das mudanças solicitadas para o fluxo de agendamento. |