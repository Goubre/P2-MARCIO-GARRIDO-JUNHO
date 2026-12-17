# HelpPet

API para cadastrar animais perdidos, listar os registros e marcar quando o animal é encontrado. Projeto de avaliação da faculdade (Engenharia de Software, Universidade de Vassouras).

**Python · FastAPI · Docker · Pytest · Behave**

## O que tem aqui

- **Dois microsserviços:** `animal-service` (cadastro e consulta) e `notification-service` (avisos), cada um com o seu Dockerfile e um `docker-compose.yml` que sobe os dois.
- **Arquitetura em camadas:** domínio, aplicação, infraestrutura e apresentação separados.
- **Padrões de projeto:** Repository, Factory, DTO e Strategy (a forma de notificar pode ser trocada sem mexer no resto).
- **Testes:** unitários com Pytest e cenários de comportamento (BDD) com Behave.
- **Front-end simples** em HTML, CSS e JavaScript servido pela própria API.

## Como rodar

```bash
cd "P2 MARCIO GARRIDO GABRIEL/helppet"
docker compose up --build
```

API em `http://localhost:8000/docs` e serviço de notificações em `http://localhost:8001`.

Testes, dentro de `animal-service`:

```bash
python -m pytest
behave
```

Detalhes da arquitetura no [README do projeto](P2%20MARCIO%20GARRIDO%20GABRIEL/helppet/README.md).
