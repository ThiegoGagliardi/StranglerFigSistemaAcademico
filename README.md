# Strangler Fig — Migração (etapa intermediária)

Este repositório contém o cenário intermediário da migração do sistema acadêmico monolítico para microsserviços, usando a estratégia Strangler Fig. O objetivo deste estágio é testar e validar o Microserviço de Curso (`SistemaAcademicoCursoMS`) enquanto o restante do sistema segue funcionando (ou como monolito de apoio).

## Visão geral

- Arquitetura: **Gateway (Ocelot)** → **Microserviço Curso** + partes do **Monolito**.
- Tecnologias: .NET 8, Entity Framework Core, Docker, Docker Compose, Ocelot.

## Estrutura importante do repositório

- Gateway/Ocelot: [SistemaAcademicoApiGateway/ocelot.json](SistemaAcademicoApiGateway/ocelot.json)
- API Gateway entrypoint: [SistemaAcademicoApiGateway/Program.cs](SistemaAcademicoApiGateway/Program.cs)
- Microserviço Curso: [SistemaAcademicoCursoMS/Program.cs](SistemaAcademicoCursoMS/Program.cs)
- Projeto monolítico (referência): [SistemaAcademicoMonolitico/Program.cs](SistemaAcademicoMonolitico/Program.cs)
- Docker Compose (raiz): [docker-compose.yml](docker-compose.yml)
- Dockerfiles por projeto: `SistemaAcademicoApiGateway/Dockerfile`, `SistemaAcademicoCursoMS/dockerfile`, `SistemaAcademicoMonolitico/dockerfile`

> Observação: os controladores do Curso estão em [SistemaAcademicoCursoMS/src/Controllers](SistemaAcademicoCursoMS/src/Controllers).

## Pré-requisitos

- .NET 8 SDK
- Docker e Docker Compose
- (Opcional) `dotnet-ef` se você executar migrações localmente: `dotnet tool install --global dotnet-ef`

## Como rodar (modo rápido com Docker Compose)

1. Na raiz do repositório, construa e suba todos os serviços:

```bash
docker-compose up --build
```

2. O API Gateway (Ocelot) expõe as rotas para os microsserviços conforme configurado em `SistemaAcademicoApiGateway/ocelot.json`.

3. Verifique os logs do serviço de curso para confirmar migrações e inicialização:

```bash
docker-compose logs -f SistemaAcademicoCursoMS
```

## Executar local (sem Docker)

1. Abrir um terminal em `SistemaAcademicoCursoMS` e restaurar dependências:

```bash
cd SistemaAcademicoCursoMS
dotnet restore
dotnet build
```

2. Aplicar migrações (se necessário):

```bash
dotnet ef database update
```

3. Rodar a API localmente:

```bash
dotnet run
```

Repita passos semelhantes para `SistemaAcademicoApiGateway` quando quiser testar o roteamento localmente.

## Migrações

- As migrações do Curso estão em `SistemaAcademicoCursoMS/Migrations`.
- Para aplicar migração localmente, entre na pasta do projeto e rode `dotnet ef database update`.
- Se usar Docker, verifique se a imagem ou o entrypoint aplica migrações automaticamente (veja `dockerfile.migrations` em cada serviço quando aplicável).

## Endpoints e testes rápidos

- Para descobrir endpoints, verifique os controladores em [SistemaAcademicoCursoMS/src/Controllers](SistemaAcademicoCursoMS/src/Controllers).
- Exemplos genéricos (ajuste conforme seus controllers):

```bash
# listar cursos (exemplo)
curl http://localhost:5000/api/cursos

# obter curso por id
curl http://localhost:5000/api/cursos/1
```

Se estiver usando o Gateway, troque `localhost:5000` pela porta do gateway configurada no `SistemaAcademicoApiGateway`.

## Arquivos de configuração relevantes

- `SistemaAcademicoApiGateway/ocelot.json` — rotas do gateway.
- `appsettings.json` e `appsettings.Development.json` em cada projeto — configuração de connection strings e ports.

## Boas práticas e próximos passos sugeridos

- Verifique e ajuste connection strings para ambientes locais vs containers.
- Automatize migrações no pipeline ou via entrypoint do container, se desejado.
- Escreva testes de integração que rodem contra o Gateway para validar roteamento entre o monolito e o MS Curso.

## Solução de problemas rápida

- Se o serviço não subir: verifique a connection string do banco e se o banco está acessível (container ou instância local).
- Se rotas não funcionarem: valide `ocelot.json` e reinicie o gateway após alterações.

## Contato

Se quiser, eu posso:
- Rodar os containers localmente (se você permitir) ou gerar exemplos de requests para os endpoints do Curso.
- Criar testes de integração básicos para validar o fluxo pelo Gateway.

---
Arquivo criado: README.md — instruções de execução e referências às partes principais do projeto.
