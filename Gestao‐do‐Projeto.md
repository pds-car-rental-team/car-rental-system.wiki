# Gestão do Projeto

O **Karter** foi desenvolvido pelo **Grupo 19**, com 6 integrantes.

## Metodologia

Usamos o **Scrum**, com a gestão feita no **Jira** e o código num único repositório do **GitHub**.

- O trabalho foi organizado em **histórias de usuário**, cada uma quebrada em **tarefas** técnicas (migration, entidade, service, endpoint, testes, tela, integração).
- As **tarefas** foram estimadas em **story points** (1, 2, 3 e 5), comparando o tamanho de uma com a outra; o tamanho de cada história é a soma das suas tarefas.
- Cada sprint terminou com uma **entrega funcionando**, apresentada em vídeo.
- Os commits seguem o padrão *Conventional Commits* e citam o código do Jira (ex.: `feat(locacoes): ... (SCRUM-39)`), o que liga cada mudança no código a uma tarefa do board.
- O desenvolvimento de cada história foi feito em *branch* própria e integrado à `main` por *pull request*.

## Papéis

| Integrante | Papel |
| --- | --- |
| Vitor Dias Oliveira | **Product Owner (PO)**: definiu e priorizou o backlog, escreveu as histórias e critérios de aceite e conduziu as plannings e reviews |
| Adriano Ferro de Oliveira Filho | Desenvolvedor |
| Ariany Barbosa Silva | Desenvolvedora |
| Davi Maia Alves Araújo | Desenvolvedor |
| Isaque Araujo Gonçalves | Desenvolvedor |
| Ygor Gaspar da Silva | Desenvolvedor |

## Números do projeto

*Dados extraídos do Jira (projeto SCRUM, board "SCRUM board").*

| Item | Valor |
| --- | --- |
| Integrantes | **6** (1 PO e 5 desenvolvedores) |
| Início da sprint 1 | **28/10/2026** |
| Kick-off do projeto (definido pela professora) | **21/10/2026** |
| Workshop de requisitos | 26/10/2026 |
| Reunião do grupo para fechar ferramentas e histórias | 02/11/2026 |
| Fim do projeto (sprint 4 concluída) | **01/12/2026** |
| Sprints | **4** |
| Histórias de produto | **8** (todas entregues) + 1 história de preparação na sprint 1 |
| Tarefas | **53** (4 na sprint 1 e 49 nas histórias de produto), todas concluídas |
| Story points entregues | **147** (11 + 60 + 43 + 33) |
| Pull requests | 3 |
| Testes automatizados | **142** (92 back-end + 50 front-end) |
| Migrations de banco | 5 |

### Sprints

| Sprint | Início | Fim planejado | Concluída em | Objetivo | Histórias | Tarefas | Pontos |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Sprint 1** | 28/10 | 02/11 | 02/11 | Preparação: repositório, tecnologias, definição do sistema e escrita do backlog | SCRUM-6 | 4 | 11 |
| **Sprint 2** | 04/11 | 11/11 | 13/11 | Cadastros básicos: clientes, veículos e disponibilidade da frota | SCRUM-11, 12, 13 | 18 | 60 |
| **Sprint 3** | 13/11 | 21/11 | 24/11 | Fechar o ciclo da locação: alugar, devolver e consultar | SCRUM-14, 15, 18 | 18 | 43 |
| **Sprint 4** | 24/11 | 28/11 | 01/12 | Financeiro e painel de indicadores | SCRUM-16, 17 | 13 | 33 |

**Velocidade média** nas sprints de desenvolvimento (2 a 4): cerca de **45 pontos por sprint**. A queda de pontos da sprint 2 para a 4 foi planejada: a sprint 2 incluiu a criação dos projetos do back-end e do front-end e do design system, e a sprint 4, a última, foi dimensionada com folga para integração e ajustes finais.

### Distribuição do trabalho (tarefas no Jira)

| Integrante | Histórias | Tarefas |
| --- | --- | --- |
| Isaque Araujo Gonçalves | SCRUM-11, 14, 16 | 25 |
| Vitor Dias Oliveira | SCRUM-12, 15 | 12 |
| Ariany Barbosa Silva | SCRUM-17, 18 | 8 |
| Adriano Ferro de Oliveira Filho | SCRUM-13 | 4 |

### Cerimônias

- **Sprint planning:** no início de cada sprint, escolha das histórias, quebra em tarefas e estimativa. Registrada em vídeo (entregas E1 e E3).
- **Sprint review:** no fim de cada sprint, apresentação do board, do status das histórias e do sistema funcionando (entregas E2 e posteriores).
- **Acompanhamento:** atualização do *scrum board* conforme as tarefas avançavam e conversas do grupo sobre bloqueios.
- **Retrospectiva:** ao fim de cada sprint, o que funcionou e o que ajustar (ver [Conclusão](Conclusao)).

### Gráficos

Burndown das sprints de desenvolvimento, montado com as datas de conclusão das tarefas no Jira:

<img width="1000" alt="burndown-sprints" src="https://github.com/user-attachments/assets/9175a208-d048-4fbf-9f37-be7c498e4bdd" />

O gráfico cai em degraus porque as tarefas eram movidas para "Concluído" no Jira em lote, perto do fim de cada sprint, embora o código tenha sido feito ao longo dela (como mostram os commits). Essa é uma das lições aprendidas do projeto.

**Produtividade do time** (média de histórias entregues por sprint): 9 histórias ÷ 4 sprints = **2,25 histórias por sprint**.

### Situação final das atividades no Jira

O relatório de status do Jira apresenta as **62 issues do projeto**, incluindo histórias de usuário e tarefas técnicas, todas com status **Concluído**. O gráfico evidencia a finalização das atividades planejadas ao longo das quatro sprints.

<img width="1000" alt="relatorio-work-itens" src="https://github.com/user-attachments/assets/19604f3c-e6f6-4db3-81b0-932090b4bbc2" />



## Transbordos

**Não houve transbordo de histórias nem de tarefas entre sprints:** no Jira, cada uma das 62 issues do projeto pertence a uma única sprint, e todas foram concluídas na sprint em que foram planejadas.

Houve, porém, **atraso no fechamento das sprints 2, 3 e 4**: parte das histórias foi concluída um ou dois dias depois do fim planejado, e as sprints foram encerradas no Jira só depois disso.

| Sprint | Fim planejado | Últimas histórias concluídas | Sprint encerrada |
| --- | --- | --- | --- |
| 2 | 11/11 | SCRUM-12 em 12/11 | 13/11 |
| 3 | 21/11 | SCRUM-15 e SCRUM-18 em 23/11 | 24/11 |
| 4 | 28/11 | SCRUM-16 e SCRUM-17 em 30/11 | 01/12 |

O motivo principal foi a **integração no fim da sprint**: as histórias dependentes (devolução × histórico de locações; financeiro × painel) só puderam ser ligadas depois que as duas partes ficaram prontas. Como melhoria, o grupo passou a combinar mais cedo os pontos de integração entre histórias.

## Backlog inicial × backlog final

**Backlog inicial (fim da sprint 1, 02/11):** 8 histórias de produto, de SCRUM-11 a SCRUM-18, todas criadas em 02/11, além da história de preparação SCRUM-6 da sprint 1.

**Backlog final:** as mesmas 8 histórias, todas concluídas, com 49 tarefas. Nenhuma história foi adicionada ou removida depois do kick-off. O escopo planejado foi executado, com alguns ajustes de detalhe feitos durante o desenvolvimento:

| Planejado | Executado | Motivo |
| --- | --- | --- |
| Ordem original: 16 (financeiro) antes de 18 (histórico) | O histórico (18) foi puxado para a sprint 3 e o financeiro (16) foi para a sprint 4 | O financeiro depende de locações e devoluções existirem; o histórico completava o ciclo da locação |
| Multa por atraso na devolução | Valor final calculado pelos dias efetivamente usados, sem multa separada | O atraso já é cobrado em diárias extras; a regra da multa ficou como melhoria futura |
| Status "Ativa / Encerrada" | Status "Aberta / Finalizada / Cancelada", e "Atrasada" como filtro calculado | Atrasada depende da data atual, então não é guardada no banco |
| Receita lançada manualmente | Receita da locação **gerada automaticamente** na devolução e protegida contra exclusão | Evita esquecimento e inconsistência entre locações e financeiro |
