# Conclusão

O grupo entregou as **8 histórias** planejadas no kick-off (53 tarefas e 147 story points no total), em **4 sprints**, com o ciclo completo do **Karter** funcionando: cadastro de clientes e veículos, locação, devolução, financeiro e painel de indicadores, cobertos por **142 testes automatizados**.

## Lições aprendidas

**Processo**

- **Quebrar a história em tarefas pequenas** (migration, entidade, service, endpoint, testes, tela, integração) deixou claro o que faltava e facilitou dividir o trabalho e acompanhar o board.
- **Ordenar o backlog pelas dependências** foi decisivo. Ao perceber que o financeiro dependia de locações e devoluções, trocamos a ordem das histórias e evitamos construir algo sem dados reais.
- **Story points medem tamanho relativo, não horas.** Estimar comparando as histórias entre si foi mais rápido e mais consistente do que tentar adivinhar horas.
- **Ligar commits ao Jira** (código SCRUM no commit) tornou fácil mostrar a relação entre o board e o código nas reviews.
- **Critérios de aceite escritos antes de codar** evitaram retrabalho e viraram a base dos testes.

**Desenvolvimento**

- **Testes automatizados dão segurança para integrar.** Ao juntar o trabalho dos colegas na reta final, rodar os 142 testes confirmou rapidamente que nada tinha quebrado.
- **Padrões documentados no repositório** (`docs/` e `AGENTS.md`) fizeram com que código escrito por pessoas diferentes ficasse com a mesma estrutura.
- **Migrations versionadas** permitiram que todos tivessem o mesmo banco, sem scripts manuais.
- **Design system desde o início** custou tempo na sprint 2, mas acelerou as telas das sprints 3 e 4.
- **Branches e pull requests** reduziram conflitos e permitiram revisar o código antes de ir para a `main`.

## Dificuldades encontradas

- **Ambiente de desenvolvimento:** os testes de integração usam Testcontainers e exigem o **Docker** rodando. Em máquinas sem Docker ativo, 31 testes davam erro sem ser problema de código, até identificarmos a causa.
- **Diferenças entre sistemas operacionais:** comandos como `./mvnw` não funcionam igual no PowerShell do Windows (`.\mvnw.cmd`), e os comandos precisam rodar na pasta certa do monorepo.
- **Estimativas:** no começo houve dúvida sobre onde colocar os story points (na história ou nas subtarefas) e sobre como estimar trabalho que o grupo ainda não conhecia.
- **Regras de negócio em aberto:** detalhes como a multa por atraso e os nomes dos status precisaram ser decididos durante o desenvolvimento, porque não estavam fechados na planning.
- **Integração do trabalho em paralelo:** histórias dependentes (devolução e histórico de locações) foram feitas ao mesmo tempo por pessoas diferentes e precisaram de coordenação para ligar o botão "Devolver" ao modal da outra história.
- **Prazos curtos entre sprints**, conciliados com as demais disciplinas. As sprints 2, 3 e 4 foram encerradas de 1 a 3 dias depois do fim planejado, porque a integração entre histórias ficou concentrada no final.

## Próximos passos (melhorias futuras)

- Multa configurável por atraso na devolução.
- Autenticação e perfis de acesso (funcionário × gestor).
- Reserva de veículos com antecedência.
- Relatórios financeiros exportáveis (PDF/planilha).
