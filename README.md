# PulseAgenda

Sistema de gerenciamento de consultas desenvolvido para clínicas, consultórios e centros de saúde, com foco na organização da agenda, visualização rápida dos atendimentos do dia e acompanhamento do fluxo de pacientes.

---

## Tecnologias Utilizadas

### Backend

* Java
* Spring Boot
* Maven

### Frontend

* React
* npm

### Banco de Dados

* PostgreSQL

### DevOps e Infraestrutura

* Git e GitHub
* GitHub Actions (CI/CD)
* Docker
* AWS

---

## Visão Geral

O **PulseAgenda** é uma solução alternativa para gestão de consultas médicas, oferecendo uma interface intuitiva para acompanhamento da rotina de atendimento, controle de agendamentos e melhor organização das atividades clínicas.

---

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

---

## Executando o Projeto

### Inicialização

Na raiz do projeto, execute:

```bash
docker-compose up -d --build
```

O Docker irá construir as imagens necessárias e iniciar todos os serviços em segundo plano.

---

## Acesso à Aplicação

Após a inicialização, a aplicação estará disponível em:

```text
http://localhost:3000
```

---

## Encerrando os Serviços

Para interromper e remover os containers em execução:

```bash
docker-compose down
```
