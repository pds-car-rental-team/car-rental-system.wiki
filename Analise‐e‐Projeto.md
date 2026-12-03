# Análise e Projeto do Software

## Projeto arquitetural

O Karter segue uma arquitetura **cliente-servidor em três camadas**, num **monorepo** com o front-end e o back-end separados:

```mermaid
flowchart LR
    U([Funcionário / Gestor]) --> N[Navegador]
    N --> F["Front-end<br/>React + TypeScript (Vite)<br/>localhost:5173"]
    F -- "HTTP / JSON<br/>API REST /api/v1" --> B["Back-end<br/>Spring Boot (Java 21)<br/>localhost:8080"]
    B -- "JPA / JDBC" --> D[("PostgreSQL 17<br/>(Docker)")]
    FW["Flyway<br/>migrations V1–V5"] -. versiona o esquema .-> D
    B -. "documentação" .-> S["Swagger UI"]
```

- **Front-end:** só apresentação. Valida formulários para dar retorno rápido ao usuário, mas **não contém regra de negócio**.
- **Back-end:** API REST, única dona das regras de negócio e do acesso ao banco.
- **Banco:** PostgreSQL, com o esquema alterado **apenas por migrations Flyway**.

### Camadas do back-end

```mermaid
flowchart TB
    C["Controller<br/>(HTTP, recebe e devolve DTOs)"] --> S["Service<br/>(regras de negócio, transações)"]
    S --> R["Repository<br/>(Spring Data JPA)"]
    R --> E["Entidade JPA"]
    S -. "usa outro módulo<br/>pelo Service" .-> S2["Service de outro módulo"]
    C -. erros .-> H["GlobalExceptionHandler<br/>(respostas de erro padronizadas)"]
```

Regras de dependência adotadas pelo grupo:

- **Controller → Service → Repository**, sem pular camadas.
- A **entidade nunca sai do Service**: o Controller trabalha só com DTOs (`Request` / `Response`).
- **Um módulo usa outro pelo Service**, nunca pelo Repository do outro (ex.: `LocacaoService` usa `ClienteService` e `VeiculoService`).
- O pacote `shared` (back) e a pasta `lib` (front) não dependem de nenhum módulo.

## Projeto de componentes

O código é organizado **por módulo de negócio** (e não por tipo técnico), com a mesma divisão nos dois lados:

```mermaid
flowchart LR
    subgraph FE["Front-end (features/)"]
        fcli[clientes]
        fvei[veiculos]
        floc[locacoes]
        ffin[financeiro]
        find[indicadores]
        fcomp["components/ (design system)<br/>lib/ (http, formatadores)"]
    end
    subgraph BE["Back-end (br.com.carrental)"]
        cli[cliente]
        vei[veiculo]
        loc[locacao]
        fin[financeiro]
        ind[indicador]
        sh["shared<br/>(exceções, paginação, util)"]
    end
    fcli --> cli
    fvei --> vei
    floc --> loc
    ffin --> fin
    find --> ind
    loc --> cli
    loc --> vei
    loc --> fin
    ind --> vei
    ind --> loc
    ind --> fin
```

| Módulo | Responsabilidade | Endpoints principais | Tela |
| --- | --- | --- | --- |
| `cliente` | Cadastro e consulta de clientes | `/api/v1/clientes` | Clientes |
| `veiculo` | Cadastro da frota e disponibilidade | `/api/v1/veiculos`, `/api/v1/veiculos/disponibilidade` | Veículos, Disponibilidade |
| `locacao` | Registro, devolução e histórico de locações | `POST` e `GET /api/v1/locacoes`, `PATCH /api/v1/locacoes/{id}/devolucao` | Locações |
| `financeiro` | Lançamentos de receitas e despesas | `/api/v1/lancamentos` (+ `/resumo`) | Financeiro |
| `indicador` | Consolidação dos indicadores | `GET /api/v1/indicadores` | Painel |
| `shared` | Exceções de negócio, tratamento global de erros, paginação | — | — |

### Pacotes

```
backend/src/main/java/br/com/carrental/
├── cliente/      Cliente, ClienteController, ClienteService, ClienteRepository, dto/
├── veiculo/      Veiculo, CategoriaVeiculo, SituacaoVeiculo, VeiculoController, VeiculoService, ...
├── locacao/      Locacao, StatusLocacao, FiltroStatusLocacao, LocacaoController, LocacaoService, ...
├── financeiro/   Lancamento, TipoLancamento, CategoriaLancamento, LancamentoController, LancamentoService, ...
├── indicador/    IndicadorController, IndicadorService, dto/
├── dev/          DadosFicticios (dados de exemplo no perfil de desenvolvimento)
└── shared/       exception/, web/ (paginação), util/

frontend/src/
├── app/          roteador, layout, páginas gerais
├── components/   design system (DataTable, FormModal, PageHeader, PeriodFilter, ...) e ui/ (shadcn)
├── features/     clientes/, veiculos/, locacoes/, financeiro/, indicadores/
│                 cada uma com api.ts, schema.ts, components/ e pages/
└── lib/          cliente HTTP, formatadores, utilitários
```

### Diagrama de classes (modelo de domínio)

```mermaid
classDiagram
    class Cliente {
        Long id
        String nome
        String cpf
        String email
        String telefone
    }
    class Veiculo {
        Long id
        String placa
        String modelo
        CategoriaVeiculo categoria
        BigDecimal valorDiaria
        SituacaoVeiculo situacao
        alterarSituacao(SituacaoVeiculo)
    }
    class Locacao {
        Long id
        LocalDate dataRetirada
        LocalDate dataPrevistaDevolucao
        LocalDate dataDevolucao
        BigDecimal valorDiaria
        BigDecimal valorPrevisto
        BigDecimal valorFinal
        StatusLocacao status
        devolver(LocalDate, BigDecimal)
    }
    class Lancamento {
        Long id
        TipoLancamento tipo
        CategoriaLancamento categoria
        String descricao
        BigDecimal valor
        LocalDate data
    }
    class SituacaoVeiculo {
        <<enumeration>>
        DISPONIVEL
        ALUGADO
        EM_MANUTENCAO
    }
    class StatusLocacao {
        <<enumeration>>
        ABERTA
        FINALIZADA
        CANCELADA
    }
    class TipoLancamento {
        <<enumeration>>
        RECEITA
        DESPESA
    }
    Cliente "1" <-- "0..*" Locacao : cliente
    Veiculo "1" <-- "0..*" Locacao : veiculo
    Locacao "0..1" <-- "0..*" Lancamento : locacao
    Veiculo --> SituacaoVeiculo
    Locacao --> StatusLocacao
    Lancamento --> TipoLancamento
```

### Implantação

```mermaid
flowchart LR
    subgraph PC["Máquina do usuário / desenvolvedor"]
        BR[Navegador]
        VITE["Servidor Vite<br/>:5173"]
        API["API Spring Boot<br/>:8080"]
        subgraph DK["Docker"]
            PG[("PostgreSQL 17<br/>:5432")]
        end
    end
    BR --> VITE
    VITE -- "proxy /api" --> API
    API --> PG
```

Para rodar: `docker compose up -d` (banco), `./mvnw spring-boot:run` (API) e `pnpm dev` (interface). Nos testes de integração, o **Testcontainers** sobe um PostgreSQL temporário automaticamente.

## Fluxo principal: locação e devolução

```mermaid
sequenceDiagram
    actor F as Funcionário
    participant UI as Front-end
    participant L as LocacaoService
    participant V as VeiculoService
    participant Fin as LancamentoService
    F->>UI: Nova locação (cliente, veículo, datas)
    UI->>L: POST /api/v1/locacoes
    L->>V: obter veículo e checar se está DISPONÍVEL
    L-->>UI: locação ABERTA, veículo ALUGADO
    F->>UI: Registrar devolução (data, situação do veículo)
    UI->>L: PATCH /api/v1/locacoes/{id}/devolucao
    L->>L: calcula diárias usadas e valor final
    L->>V: veículo DISPONÍVEL ou EM_MANUTENÇÃO
    L->>Fin: registrarReceitaDeLocacao()
    L-->>UI: locação FINALIZADA
```

## Propriedades de projeto

**Coesão e responsabilidade única.** Cada classe tem um papel só: o Controller trata HTTP, o Service concentra a regra, o Repository acessa dados. Cada módulo agrupa tudo o que é de uma funcionalidade.

**Baixo acoplamento.** Os módulos se comunicam apenas pelos Services. A devolução, por exemplo, gera a receita chamando o `LancamentoService`, sem conhecer a tabela de lançamentos:

```java
@Transactional
public LocacaoResponse devolver(Long id, DevolucaoRequest request) {
    Locacao locacao = repository.findById(id)
        .orElseThrow(() -> new RecursoNaoEncontradoException("Locação não encontrada."));

    if (locacao.getStatus() != StatusLocacao.ABERTA) {
        throw new ConflitoException("Esta locação não está aberta.");
    }
    // ... validações da data e da situação do veículo

    long diarias = Math.max(1L, ChronoUnit.DAYS.between(locacao.getDataRetirada(), request.dataDevolucao()));
    BigDecimal valorFinal = locacao.getValorDiaria().multiply(BigDecimal.valueOf(diarias));

    locacao.devolver(request.dataDevolucao(), valorFinal);
    locacao.getVeiculo().alterarSituacao(request.situacaoVeiculo());
    lancamentoService.registrarReceitaDeLocacao(locacao);

    return LocacaoResponse.de(locacao);
}
```

**Encapsulamento.** A entidade não expõe *setters* soltos: mudanças de estado passam por métodos com significado de negócio (`locacao.devolver(...)`, `veiculo.alterarSituacao(...)`). E a entidade nunca chega ao Controller: a API expõe só DTOs.

**Transações.** Os métodos que alteram mais de uma entidade são `@Transactional`: na devolução, a locação, o veículo e o lançamento são gravados juntos ou nada é gravado.

**Tratamento de erros centralizado.** Exceções de negócio (`ConflitoException`, `DadosInvalidosException`, `RecursoNaoEncontradoException`) são convertidas em respostas HTTP padronizadas por um único `GlobalExceptionHandler`, com mensagens em português.

**Defesa em profundidade dos dados.** As regras são validadas no Service e reforçadas no banco com *constraints*, por exemplo:

```sql
CONSTRAINT ck_locacao_datas CHECK (data_prevista_devolucao >= data_retirada),
CONSTRAINT ck_lancamento_valor_positivo CHECK (valor > 0)
```

**Reuso no front-end.** Um design system próprio (`DataTable`, `FormModal`, `PageHeader`, `PeriodFilter`, `ConfirmDialog`...) é usado por todas as telas, o que deixou a interface consistente e acelerou as últimas sprints.
