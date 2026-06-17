# PulseAgenda

## Tecnologias

**Backend:** Java + Spring Boot 
**Frontend:** React
**Banco de Dados:** PostgreSQL
**Build Backend:** Maven 
**Build Frontend:** npm
**Versionamento:** Git + GitHub 
**CI/CD:** GitHub Actions 
**Containers:** Docker
**Produção:** AWS 

## Sobre o projeto

O PulseAgenda é uma versão alternativa de gestão de consultas, focada em organização, visualização rápida do dia e acompanhamento do fluxo de atendimento para clínicas, consultórios e centros de saúde.

## Estrutura do Projeto

```text
pulse-agenda/
├── backend/
│   ├── pom.xml
│   ├── Dockerfile
│   └── src/
├── frontend/
│   ├── package.json
│   ├── Dockerfile
│   └── src/
├── docker-compose.yml
├── docs/
└── apresentacao_completa.html
```

### Iniciar

```bash
cd pulse-agenda
docker-compose up -d --build
```

### Acessando

**[http://localhost:3000](http://localhost:3000)**

### Desligar

```bash
docker-compose down
```
