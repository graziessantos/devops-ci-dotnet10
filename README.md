# DevOps CI .NET 10

API mínima em **ASP.NET Core (.NET 10)** criada para demonstrar uma pipeline de **Integração Contínua (CI)** com **GitHub Actions**: a cada push ou pull request na branch `main`, o código é restaurado, compilado e testado automaticamente.

## Tecnologias

- [.NET 10](https://dotnet.microsoft.com/) / ASP.NET Core Minimal API
- [xUnit](https://xunit.net/) para testes unitários
- [coverlet](https://github.com/coverlet-coverage/coverlet) para cobertura de código
- [GitHub Actions](https://docs.github.com/actions) para CI

## Estrutura do projeto

```
.
├── .github/workflows/ci.yml          # Pipeline de CI
├── src/
│   └── DevOps.Api/                   # API
│       ├── Program.cs                # Endpoints e configuração
│       └── Services/
│           └── CalculadoraService.cs # Regras de negócio (Somar, EhPar)
├── tests/
│   └── DevOps.Api.Tests/             # Testes unitários (xUnit)
│       └── CalculadoraServiceTests.cs
└── DevOpsCi.slnx                     # Solution
```

## Pré-requisitos

- [.NET SDK 10.0](https://dotnet.microsoft.com/download/dotnet/10.0) ou superior

Verifique a instalação:

```bash
dotnet --version
```

## Como executar

```bash
# Restaurar dependências
dotnet restore

# Compilar
dotnet build

# Executar a API
dotnet run --project src/DevOps.Api
```

Por padrão, a API fica disponível em `http://localhost:5290` (perfil `http`) ou em `https://localhost:7254` (perfil `https`):

```bash
dotnet run --project src/DevOps.Api --launch-profile https
```

## Endpoints

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/` | Verificação de status da API |
| `GET` | `/api/calculadora/somar/{primeiroNumero}/{segundoNumero}` | Soma dois números inteiros |

### Exemplos

**Status da API**

```bash
curl http://localhost:5290/
```

```json
{
  "mensagem": "API da atividade de Integração Contínua",
  "status": "ok"
}
```

**Somar dois números**

```bash
curl http://localhost:5290/api/calculadora/somar/2/3
```

```json
{
  "primeiroNumero": 2,
  "segundoNumero": 3,
  "resultado": 5
}
```

> Os parâmetros da rota são restritos a inteiros (`:int`). Valores não inteiros retornam `404`.

## Testes

Execute todos os testes da solution:

```bash
dotnet test
```

Com cobertura de código (coverlet):

```bash
dotnet test --collect:"XPlat Code Coverage"
```

Os testes cobrem o `CalculadoraService`:

- `Somar` retorna a soma de dois números;
- `EhPar` identifica corretamente números pares e ímpares (`[Theory]` com vários casos).

## Integração Contínua

A pipeline está definida em [`.github/workflows/ci.yml`](.github/workflows/ci.yml) e é executada em:

- `push` na branch `main`
- `pull_request` direcionado à `main`

Etapas do job **Build e testes** (`ubuntu-latest`, timeout de 10 minutos):

1. Baixar o código (`actions/checkout`)
2. Configurar o .NET 10 (`actions/setup-dotnet`)
3. Exibir a versão do .NET
4. Restaurar dependências (`dotnet restore`)
5. Compilar em `Release` (`dotnet build`)
6. Executar os testes (`dotnet test`) gerando um relatório `.trx`
7. Publicar os resultados como artefato `resultados-dos-testes`

A pipeline usa permissões mínimas (`contents: read`).
