<a href="https://migueldecarlo.github.io/"><img src="https://raw.githubusercontent.com/migueldecarlo/migueldecarlo/main/assets/banner.svg?v=20" width="100%" alt="Miguel de Carlo Gomes, desenvolvedor back-end .NET. Estagiário no BNE, ADS na UTP, Curitiba." /></a>

# Miguel de Carlo Gomes

**Desenvolvedor Back-end .NET** · Estagiário no BNE (Banco Nacional de Empregos) · ADS na UTP · Curitiba, PR

Desenvolvo APIs em C#, ASP.NET Core, Entity Framework Core e SQL Server, e também as telas em Next.js.

**[Portfólio](https://migueldecarlo.github.io/)** · **[LinkedIn](https://www.linkedin.com/in/migueldecarlo/)** · **[Currículo em PDF](https://migueldecarlo.github.io/miguel-de-carlo-gomes-cv.pdf)** · **[E-mail](mailto:migueldecarlogomes22@gmail.com)**

## [Stack](https://migueldecarlo.github.io/stack/)

| | |
|---|---|
| [**Back-end**](https://migueldecarlo.github.io/stack/#back-end) | <a href="https://migueldecarlo.github.io/stack/csharp/"><img src="https://raw.githubusercontent.com/migueldecarlo/migueldecarlo/main/assets/stack/csharp.svg?v=9" width="20" alt="" /> C#</a> &nbsp; <a href="https://migueldecarlo.github.io/stack/dotnet/"><img src="https://raw.githubusercontent.com/migueldecarlo/migueldecarlo/main/assets/stack/dotnet.svg?v=9" width="20" alt="" /> .NET</a> &nbsp; <a href="https://migueldecarlo.github.io/stack/aspnet-core/"><img src="https://raw.githubusercontent.com/migueldecarlo/migueldecarlo/main/assets/stack/aspnet-core.svg?v=9" width="20" alt="" /> ASP.NET Core</a> &nbsp; <a href="https://migueldecarlo.github.io/stack/entity-framework/"><img src="https://raw.githubusercontent.com/migueldecarlo/migueldecarlo/main/assets/stack/entity-framework.svg?v=9" width="20" alt="" /> Entity Framework Core</a> &nbsp; <a href="https://migueldecarlo.github.io/stack/nodejs/"><img src="https://raw.githubusercontent.com/migueldecarlo/migueldecarlo/main/assets/stack/nodejs.svg?v=9" width="20" alt="" /> Node.js</a> |
| [**Banco de dados**](https://migueldecarlo.github.io/stack/#banco-de-dados) | <a href="https://migueldecarlo.github.io/stack/sql-server/"><img src="https://raw.githubusercontent.com/migueldecarlo/migueldecarlo/main/assets/stack/sql-server.svg?v=9" width="20" alt="" /> SQL Server</a> &nbsp; <a href="https://migueldecarlo.github.io/stack/postgresql/"><img src="https://raw.githubusercontent.com/migueldecarlo/migueldecarlo/main/assets/stack/postgresql.svg?v=9" width="20" alt="" /> PostgreSQL</a> |
| [**Front-end**](https://migueldecarlo.github.io/stack/#front-end) | <a href="https://migueldecarlo.github.io/stack/nextjs/"><img src="https://raw.githubusercontent.com/migueldecarlo/migueldecarlo/main/assets/stack/nextjs.svg?v=9" width="20" alt="" /> Next.js</a> &nbsp; <a href="https://migueldecarlo.github.io/stack/react/"><img src="https://raw.githubusercontent.com/migueldecarlo/migueldecarlo/main/assets/stack/react.svg?v=9" width="20" alt="" /> React</a> &nbsp; <a href="https://migueldecarlo.github.io/stack/typescript/"><img src="https://raw.githubusercontent.com/migueldecarlo/migueldecarlo/main/assets/stack/typescript.svg?v=9" width="20" alt="" /> TypeScript</a> &nbsp; <a href="https://migueldecarlo.github.io/stack/react-native/"><img src="https://raw.githubusercontent.com/migueldecarlo/migueldecarlo/main/assets/stack/react-native.svg?v=9" width="20" alt="" /> React Native</a> |
| [**Ferramentas**](https://migueldecarlo.github.io/stack/#ferramentas) | <a href="https://migueldecarlo.github.io/stack/azure-devops/"><img src="https://raw.githubusercontent.com/migueldecarlo/migueldecarlo/main/assets/stack/azure-devops.svg?v=9" width="20" alt="" /> Azure DevOps</a> &nbsp; <a href="https://migueldecarlo.github.io/stack/git/"><img src="https://raw.githubusercontent.com/migueldecarlo/migueldecarlo/main/assets/stack/git.svg?v=9" width="20" alt="" /> Git</a> &nbsp; <a href="https://migueldecarlo.github.io/stack/github-actions/"><img src="https://raw.githubusercontent.com/migueldecarlo/migueldecarlo/main/assets/stack/github-actions.svg?v=9" width="20" alt="" /> GitHub Actions</a> &nbsp; <a href="https://migueldecarlo.github.io/stack/claude-code/"><img src="https://raw.githubusercontent.com/migueldecarlo/migueldecarlo/main/assets/stack/claude-code.svg?v=9" width="20" alt="" /> Claude Code</a> &nbsp; <a href="https://migueldecarlo.github.io/stack/rider/"><img src="https://raw.githubusercontent.com/migueldecarlo/migueldecarlo/main/assets/stack/rider.svg?v=9" width="20" alt="" /> JetBrains Rider</a> |

Também uso Dapper, xUnit, Testcontainers e Docker. Cada nome abre uma página que conta como eu uso a tecnologia.

## [Projetos](https://migueldecarlo.github.io/projetos/)

### [Expense Tracker API](https://migueldecarlo.github.io/projetos/expense-tracker/)

API REST pública de controle de gastos. C#, .NET 10, ASP.NET Core, EF Core, SQL Server e Dapper. [Código](https://github.com/migueldecarlo/expense-tracker-api) · [Documentação](https://migueldecarlo.github.io/expense-tracker-api/)

- 16 endpoints em camadas, com erros em ProblemDetails e documentação OpenAPI.
- Relatórios em LINQ e uma stored procedure em T-SQL (CTE, RANK e SUM OVER) chamada com Dapper.
- 42 testes em xUnit. Os de integração sobem a API contra um SQL Server real em container.
- Docker e GitHub Actions, que roda os testes e publica a imagem.

### [MoveOn](https://migueldecarlo.github.io/projetos/moveon/) (estágio no BNE)

Sistema interno de gestão de pessoas. C#, ASP.NET Core 8, EF Core, SQL Server e Next.js.

- **Organograma:** a API monta a árvore de liderança, corta ciclos com um HashSet e devolve nós e arestas. A tela usa React Flow e Dagre e, acima de 150 nós, só renderiza o que está visível.
- **Importação por CSV:** prévia com validação de cada linha, tabelas de apoio em memória e transação com savepoint por linha.
- **Dashboard de RH:** troquei várias consultas por mês (N+1) por poucas consultas com AsNoTracking.
- **Erros:** um único ponto traduz exceções do EF Core e do SQL Server em status HTTP e mensagem por campo.

### [SnackPay](https://migueldecarlo.github.io/projetos/snackpay/) (estágio no BNE, em equipe)

Geladeira de lanches de autoatendimento, com reconhecimento facial num tablet e pagamento por Pix. ASP.NET Core 8, SQL Server e Next.js.

- **Reconhecimento facial, desenvolvido em equipe:** liguei o cadastro e o login pelo rosto ao login central da empresa e fiz a tela de cadastro do rosto.
- Corrigi a compra por Pix, que era abortada no SQL Server por uma falha de fora da compra dentro da mesma transação.

### [Bardie](https://migueldecarlo.github.io/projetos/bardie/)

App de jogo social em bares, com check-in por GPS. Node.js, TypeScript, PostgreSQL e React Native. [Abrir o app](https://bardie-mu.vercel.app)

- API em Hono com 22 módulos e mais de 170 rotas, em camadas, com validação em Zod.
- PostGIS para a distância até o bar, regras de acesso por linha (RLS) e tarefas agendadas com pg_cron.

## [Contribuições](https://migueldecarlo.github.io/contribuicoes/)

<a href="https://migueldecarlo.github.io/contribuicoes/"><img src="https://migueldecarlo.github.io/contribuicoes.svg?v=20" width="100%" alt="Calendário de contribuições do último ano, somando estágio e projetos pessoais, atualizado todo dia" /></a>

Estágio e projetos pessoais juntos, atualizado todo dia. [Ver por projeto e por mês](https://migueldecarlo.github.io/contribuicoes/)

## Agora

```json
{
  "trabalhando": "MoveOn, gestão de pessoas do BNE",
  "construindo": "Bardie, app de jogo social em bares",
  "estudando": "ADS na UTP, 3º período",
  "foco": "me consolidar no back-end .NET"
}
```
