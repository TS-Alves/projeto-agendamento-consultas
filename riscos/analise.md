# Análise dos Riscos

## Contexto da Análise

Esta análise qualitativa considera os riscos identificados no projeto de desenvolvimento de um aplicativo móvel para agendamento de consultas médicas.

O projeto está em fase intermediária de desenvolvimento, com parte das funcionalidades já implementadas e outras ainda em progresso. O cenário apresenta instabilidade na integração com o sistema externo de prontuário, falta de documentação clara da API, solicitações de alterações no fluxo de agendamento e aumento da carga de trabalho da equipe.

A análise considera probabilidade e impacto de forma qualitativa, utilizando as classificações Baixa, Média e Alta. As classificações foram definidas com base nas informações fornecidas no cenário e devem ser validadas pelo gerente de projetos, equipe técnica e stakeholders.

## Análise Estruturada dos Riscos

| ID | Risco | Descrição | Possíveis Impactos no Projeto | Fatores que Influenciam a Ocorrência | Probabilidade | Impacto | Justificativa da Classificação |
|---|---|---|---|---|---|---|---|
| R01 | Instabilidade na integração com o sistema de prontuário | A integração pode apresentar falhas ou comportamento instável, comprometendo funcionalidades dependentes do sistema externo. | Pode atrasar funcionalidades relacionadas ao prontuário, gerar retrabalho técnico e comprometer a entrega final. | A integração é crítica para a entrega do projeto e já apresentou instabilidade nas últimas semanas. | Alta | Alto | A probabilidade é alta porque o problema já foi identificado no projeto. O impacto é alto porque a integração externa é crítica para a entrega. |
| R02 | Falta de documentação clara da API externa | A ausência de documentação objetiva pode dificultar o entendimento da integração e aumentar o tempo necessário para desenvolver a funcionalidade. | Pode gerar dúvidas técnicas, aumentar o tempo de desenvolvimento, causar retrabalho e dificultar testes da integração. | A equipe depende de informações externas para compreender corretamente o funcionamento da API. | Alta | Alto | A probabilidade é alta porque a falta de documentação foi indicada no cenário. O impacto é alto porque afeta diretamente o desenvolvimento da integração. |
| R03 | Dependência crítica de sistema externo | O projeto depende do sistema externo de prontuário para concluir uma parte essencial da entrega. | Pode limitar o avanço do projeto, atrasar entregas e dificultar a validação completa da solução. | A equipe não possui controle total sobre o sistema externo, mas depende dele para entregar a funcionalidade crítica. | Média | Alto | A probabilidade é média porque depende do comportamento do sistema externo. O impacto é alto porque a integração é essencial para o projeto. |
| R04 | Alterações de requisitos no fluxo de agendamento | Stakeholders solicitaram novas validações e regras de negócio no fluxo de agendamento durante a fase intermediária do projeto. | Pode gerar retrabalho, alterar estimativas, impactar funcionalidades já implementadas e aumentar o esforço necessário. | As mudanças surgiram após parte do desenvolvimento já estar em andamento. | Alta | Alto | A probabilidade é alta porque as alterações já foram solicitadas. O impacto é alto porque afeta escopo, esforço e prazo. |
| R05 | Atraso no cronograma | O aumento da carga de trabalho, somado às revisões de requisitos e ao surgimento de itens fora do escopo inicial, pode comprometer os prazos estimados. | Pode exigir replanejamento, renegociação de prazos e priorização de entregas. | A equipe já relatou dificuldades para cumprir os prazos inicialmente estimados. Além disso, as revisões podem atrapalhar o andamento por introduzirem itens não previstos no escopo inicial. | Alta | Alto | A probabilidade é alta porque o atraso já é sinalizado pela equipe. O impacto é alto porque afeta diretamente a previsibilidade da entrega. |
| R06 | Sobrecarga da equipe | A equipe possui 4 desenvolvedores e 1 tester, o que pode limitar a capacidade de desenvolvimento, revisão e validação. | Pode reduzir produtividade, aumentar falhas, dificultar revisões e comprometer a qualidade da entrega. | Há aumento da carga de trabalho, mudanças de requisitos e dependência de uma integração crítica. | Alta | Médio | A probabilidade é alta porque a sobrecarga já foi relatada. O impacto é médio porque pode ser reduzido com priorização, replanejamento e controle de escopo. |
| R07 | Gargalo na validação e testes | A existência de apenas 1 tester pode dificultar a validação adequada das funcionalidades implementadas e alteradas. | Pode atrasar homologações, reduzir cobertura de testes e permitir que defeitos avancem para etapas posteriores. | O volume de validações tende a aumentar com mudanças no fluxo de agendamento e ajustes na integração externa. | Média | Alto | A probabilidade é média porque depende do volume de entregas acumuladas. O impacto é alto porque afeta diretamente a qualidade e o aceite da solução. |
| R08 | Redução da qualidade da entrega | A combinação de retrabalho, pressão por prazo, revisões de escopo e aumento da carga pode elevar a chance de defeitos ou entregas incompletas. | Pode gerar defeitos, baixa aderência às necessidades dos usuários e necessidade de correções posteriores. | Pressão por prazo, equipe reduzida, mudanças em andamento e tempo limitado para testes. | Média | Alto | A probabilidade é média porque depende de como o projeto será conduzido daqui em diante. O impacto é alto porque pode comprometer a percepção de qualidade da solução. |
| R09 | Ambiguidade nas alterações solicitadas | As novas validações e regras de negócio podem não estar suficientemente detalhadas, exigindo validação adicional com stakeholders. | Pode gerar interpretações divergentes, retrabalho e novas rodadas de revisão antes da implementação final. | O cenário informa que houve solicitação de alterações, mas não detalha completamente o conteúdo das novas regras. | Média | Médio | A probabilidade é média porque há mudanças em discussão. O impacto é médio porque pode ser reduzido com refinamento e validação antes do desenvolvimento. |

## Matriz Qualitativa de Riscos

| Probabilidade \ Impacto | Baixo | Médio | Alto |
|---|---|---|---|
| Alta |  | R06 | R01, R02, R04, R05 |
| Média |  | R09 | R03, R07, R08 |
| Baixa |  |  |  |

## Síntese da Análise

Os riscos mais críticos concentram-se em três pontos principais: integração com o sistema externo de prontuário, alterações de requisitos no fluxo de agendamento e impacto no cronograma.

A integração merece atenção prioritária porque é crítica para a entrega do projeto e já apresentou instabilidade. Além disso, a falta de documentação clara da API pode aumentar o tempo de desenvolvimento da funcionalidade, gerar dúvidas técnicas e ampliar o esforço de validação.

As alterações no fluxo de agendamento também representam risco relevante, pois surgiram em uma fase intermediária do desenvolvimento. Como parte das funcionalidades já foi implementada, novas validações e regras de negócio podem gerar retrabalho e afetar estimativas anteriores.

O atraso no cronograma não está relacionado apenas ao aumento da carga de trabalho. As revisões e mudanças solicitadas pelos stakeholders também podem prejudicar o andamento do projeto, principalmente por introduzirem itens que não estavam previstos no escopo inicial.

A composição da equipe, com 4 desenvolvedores e 1 tester, aumenta a exposição a gargalos de validação e sobrecarga. Esse ponto exige atenção especial para evitar que a pressão por prazo reduza a qualidade da entrega.

## Observação sobre o Uso de IA

A identificação e análise dos riscos foram apoiadas por IA Generativa, mas as classificações de probabilidade, impacto e prioridade devem ser validadas pelo gerente de projetos, pela equipe técnica e pelos stakeholders.

As sugestões foram limitadas às informações fornecidas no cenário e às suas implicações diretas. Não foram assumidos detalhes não informados, como mudanças específicas de endpoint, autenticação, campos da API ou funcionamento interno do sistema externo.

Quando houver incerteza, especialmente em relação às alterações solicitadas pelos stakeholders e ao comportamento do sistema externo de prontuário, é necessário realizar validação adicional antes de definir ações definitivas.