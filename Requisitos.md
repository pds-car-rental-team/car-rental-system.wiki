# Requisitos do Karter

## Histórias de usuário

O backlog do produto teve **8 histórias** (SCRUM-11 a SCRUM-18), quebradas em **49 tarefas**. **Todas foram entregues.** Além delas, a sprint 1 teve a história de preparação SCRUM-6, *Ajustes iniciais do projeto*.

As estimativas foram feitas em **story points nas tarefas**; os pontos de cada história são a soma das suas tarefas.

| História | Descrição | Sprint | Responsável | Tarefas | Pontos | Entregue |
| --- | --- | --- | --- | --- | --- | --- |
| **SCRUM-11** Cadastrar e consultar clientes | Como funcionário, quero cadastrar e consultar clientes para manter seus dados de identificação e contato disponíveis. | 2 | Isaque | 8 | 31 | ✅ |
| **SCRUM-12** Cadastrar e gerenciar veículos | Como funcionário, quero cadastrar e atualizar veículos para controlar os dados e a situação da frota. | 2 | Vitor | 6 | 19 | ✅ |
| **SCRUM-13** Consultar disponibilidade da frota | Como funcionário, quero filtrar veículos por situação para localizar rapidamente veículos disponíveis, alugados ou em manutenção. | 2 | Adriano | 4 | 10 | ✅ |
| **SCRUM-14** Registrar uma locação | Como funcionário, quero associar cliente e veículo a uma locação para registrar a retirada e calcular o valor estimado. | 3 | Isaque | 8 | 20 | ✅ |
| **SCRUM-15** Registrar a devolução de um veículo | Como funcionário, quero registrar a devolução para encerrar a locação e atualizar a situação do veículo. | 3 | Vitor | 6 | 13 | ✅ |
| **SCRUM-18** Consultar histórico de locações | Como funcionário, quero consultar o histórico por cliente ou veículo para recuperar locações anteriores. | 3 | Ariany | 4 | 10 | ✅ |
| **SCRUM-16** Registrar receitas e despesas | Como administrador, quero registrar movimentações financeiras para acompanhar receitas, despesas e saldo simplificado. | 4 | Isaque | 8 | 21 | ✅ |
| **SCRUM-17** Visualizar painel de indicadores | Como administrador, quero visualizar indicadores da frota e um resumo financeiro para acompanhar a operação. | 4 | Ariany | 5 | 12 | ✅ |
| **Total** | | | | **49** | **136** | **8 de 8** |

### Principais regras de negócio implementadas

- **Clientes:** CPF válido e único; e-mail e telefone obrigatórios.
- **Veículos:** placa única no padrão antigo (ABC1234) ou Mercosul (ABC1D23); diária maior que zero; situação *Disponível*, *Alugado* ou *Em manutenção*.
- **Locação:** só aceita veículo **Disponível**; a retirada não pode ser no passado e a devolução prevista não pode ser antes da retirada. A diária é gravada na locação, para que uma mudança de preço não altere contratos já feitos. Ao registrar, o veículo passa para **Alugado**.
- **Devolução:** só para locações **abertas**; o valor final é calculado pelos dias efetivamente usados (mínimo de 1 diária); o veículo volta como **Disponível** ou **Em manutenção**.
- **Atrasada:** locação aberta cuja data prevista de devolução já passou.
- **Financeiro:** a categoria precisa corresponder ao tipo (receita ou despesa); valor maior que zero; a receita da locação é **gerada automaticamente na devolução** e **não pode ser excluída**.
- **Indicadores:** frota por situação, locações abertas e atrasadas, receitas, despesas e saldo do período, e série dos últimos 6 meses.

## Requisitos não-funcionais

| Requisito | Como foi atendido |
| --- | --- |
| **Usabilidade** | Interface em português, design system próprio (componentes padronizados de tabela, formulário em modal, filtros e confirmação), mensagens de erro claras e validação imediata nos formulários. |
| **Integridade dos dados** | Regras validadas no back-end e reforçadas no banco com *constraints* (CPF e placa únicos, formatos, valores positivos, datas coerentes, chaves estrangeiras). |
| **Manutenibilidade** | Código organizado por módulo de negócio, camadas separadas (Controller → Service → Repository), padrões documentados em `docs/`. |
| **Testabilidade** | **142 testes automatizados**: 92 no back-end (unitários com Mockito e de integração com Testcontainers e PostgreSQL real) e 50 no front-end (Vitest + Testing Library). |
| **Evolução do banco** | Esquema versionado com migrations Flyway (V1 a V5); nenhuma alteração manual no banco. |
| **Desempenho** | Listagens paginadas e índices nas colunas usadas em filtros e ordenação. |
| **Portabilidade** | Banco de desenvolvimento em Docker (`docker compose up -d`); roda em Windows, Linux e macOS. |
| **Documentação da API** | Swagger disponível em `/swagger-ui.html`. |
| **Segurança** | Banco exposto só na máquina local; credenciais exclusivas do ambiente de desenvolvimento. |
