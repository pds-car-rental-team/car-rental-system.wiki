<img width="500" alt="karter-logo" src="https://github.com/user-attachments/assets/126d706c-d783-4174-8249-50eeac80be5d" />

# Karter: sistema de gestão para locadoras de veículos

Projeto do **Grupo 19** da disciplina **Processos e Desenvolvimento de Software**.

**Integrantes:** Adriano Ferro de Oliveira Filho, Ariany Barbosa Silva, Davi Maia Alves Araújo, Isaque Araujo Gonçalves, Vitor Dias Oliveira (Product Owner) e Ygor Gaspar da Silva.

Repositório: [pds-car-rental-team/car-rental-system](https://github.com/pds-car-rental-team/car-rental-system)

## O que é o sistema

O **Karter** é uma aplicação web de uso interno para funcionários e gestores de uma locadora de veículos. Ele reúne num só lugar as operações do dia a dia:

- **Clientes:** cadastro, edição e consulta, com validação de CPF e bloqueio de CPF duplicado.
- **Veículos:** cadastro da frota, com placa única (padrão antigo e Mercosul), categoria, valor da diária e situação.
- **Disponibilidade da frota:** visão rápida de quantos veículos estão disponíveis, alugados ou em manutenção, com filtros.
- **Locações:** registro da retirada de um veículo disponível por um cliente, com cálculo do valor previsto.
- **Devoluções:** encerramento da locação, cálculo do valor final pelos dias usados e liberação do veículo (disponível ou em manutenção).
- **Histórico de locações:** lista com filtros (abertas, finalizadas, atrasadas) e busca por cliente ou placa.
- **Financeiro:** registro de receitas e despesas. A receita de cada locação é gerada **automaticamente** na devolução.
- **Painel de indicadores:** página inicial com os números da frota, das locações e do financeiro, e um gráfico de receitas × despesas dos últimos 6 meses.

## Motivação

Locadoras pequenas e médias ainda controlam boa parte da operação em planilhas e anotações: quem está com qual carro, quando ele volta, quanto foi cobrado. Isso gera erros comuns, como alugar um carro que está na oficina, esquecer uma devolução atrasada ou não saber o faturamento do mês.

Escolhemos esse domínio porque:

- é um problema **real e fácil de entender**, o que facilitou escrever histórias com regras de negócio claras;
- tem um **ciclo completo** (cadastro → locação → devolução → financeiro → indicadores) que se divide naturalmente em sprints, cada uma entregando algo utilizável;
- envolve regras interessantes de implementar e testar, como disponibilidade do veículo, cálculo de diárias, locações atrasadas e geração automática de receita.

## Telas do Karter

### Painel de indicadores
Página inicial do sistema, com os principais indicadores da operação.

<img width="900" alt="painel" src="https://github.com/user-attachments/assets/0e793375-135c-48af-bc2d-badd436e6224" />

### Locações
Visualização das locações, seus status e a opção de registrar devoluções.

<img width="900" alt="locacoes" src="https://github.com/user-attachments/assets/440d51ab-8ede-4e6e-8746-22fbe1ddc0bc" />

### Financeiro
Controle de receitas e despesas, incluindo os lançamentos gerados automaticamente pelas devoluções.

<img width="900" alt="financeiro" src="https://github.com/user-attachments/assets/233b1d2d-2ae1-4191-9263-548844636df8" />

### Disponibilidade da frota
Consulta da situação dos veículos, identificando os disponíveis, alugados e em manutenção.

<img width="900" alt="disponibilidade" src="https://github.com/user-attachments/assets/96e63e29-853a-4f8c-bac7-4cdc1c9b7f90" />


## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Back-end | Java 21, Spring Boot 4, Spring Data JPA, Flyway, springdoc (Swagger) |
| Banco de dados | PostgreSQL 17 |
| Front-end | React 19, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query, React Hook Form, Zod |
| Testes | JUnit 5, Mockito, Testcontainers, Vitest, Testing Library |
| Gestão | Jira (Scrum), GitHub |

## Identidade visual

A logo do Karter combina a letra **K** com linhas de velocidade e uma estrada (a perna inferior do K, com a faixa tracejada), remetendo a veículos em movimento. O laranja é a cor principal da interface do sistema.

<img width="150" height="150" alt="karter-icone" src="https://github.com/user-attachments/assets/d66e859d-4678-4704-9e37-8e962924d368" />


## Navegação

- [Requisitos](Requisitos)
- [Gestão do Projeto](Gestao‐do‐Projeto)
- [Análise e Projeto do Software](Analise‐e‐Projeto)
- [Conclusão](Conclusao)
