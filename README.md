# Help Desk - Estudo de Backend e Consumo de API

Projeto didatico em Python para estudar fundamentos de:

- logica de backend;
- modelagem simples de dados;
- persistencia em arquivo JSON;
- criacao e consumo de API REST com Flask.

O projeto possui duas formas de uso:

- aplicacao de terminal (`helpdesk.py`);
- API HTTP (`api.py`) para consumo por outros clientes (frontend, app mobile, Postman, etc.).

## Objetivo do projeto

Este projeto foi criado para estudo aprofundado. Ele permite praticar:

- CRUD basico (criar, listar e atualizar chamados);
- validacao de dados;
- codigos de status HTTP (`200`, `201`, `400`, `404`);
- separacao entre regra de negocio e interface de entrada (CLI e API).

## Estrutura do projeto

```text
.
├── api.py           # Backend Flask com endpoints REST
├── helpdesk.py      # Sistema interativo via terminal
├── chamado.py       # Classe Chamado (modelo de dados)
└── chamados.json    # Banco de dados simples em arquivo
```

## Requisitos

- Python 3.10+ (recomendado)
- pip
- Flask

## Instalacao

1. Criar e ativar ambiente virtual:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

2. Instalar dependencias:

```bash
pip install flask
```

## Como executar

### 1) Modo terminal (CLI)

```bash
python helpdesk.py
```

Menu disponivel:

- abrir chamado;
- listar chamados;
- atualizar status;
- fechar chamado;
- relatorio.

### 2) Modo API (Flask)

```bash
python api.py
```

API sobe em:

- `http://127.0.0.1:5000`

## Endpoints da API

### `GET /chamados`

Lista todos os chamados.

Exemplo:

```bash
curl -X GET http://127.0.0.1:5000/chamados
```

### `POST /chamados`

Cria um novo chamado.

Body JSON obrigatorio:

```json
{
  "nome": "Maria",
  "setor": "Financeiro",
  "descricao": "Nao consigo acessar o sistema"
}
```

Exemplo:

```bash
curl -X POST http://127.0.0.1:5000/chamados \
  -H "Content-Type: application/json" \
  -d '{"nome":"Maria","setor":"Financeiro","descricao":"Nao consigo acessar o sistema"}'
```

Retorno esperado:

- `201 Created` com o chamado criado;
- `400 Bad Request` se faltar campo obrigatorio.

### `PUT /chamados/<id>`

Atualiza o status de um chamado existente.

Status aceitos:

- `Aberto`
- `Em andamento`
- `Fechado`

Body JSON:

```json
{
  "status": "Em andamento"
}
```

Exemplo:

```bash
curl -X PUT http://127.0.0.1:5000/chamados/1 \
  -H "Content-Type: application/json" \
  -d '{"status":"Fechado"}'
```

Retorno esperado:

- `200 OK` quando atualiza;
- `400 Bad Request` para status invalido;
- `404 Not Found` se o chamado nao existir.

## Fluxo de dados

1. A aplicacao recebe dados (CLI ou API).
2. Os dados sao validados.
3. O chamado e salvo em `chamados.json`.
4. Leituras e atualizacoes sempre consultam o JSON atual.

## Conceitos importantes para estudo

### Backend

- rotas HTTP com Flask;
- metodos `GET`, `POST`, `PUT`;
- serializacao JSON (`jsonify`, `json.load`, `json.dump`).

### Consumo de API

- envio de requisicoes com `curl`/Postman;
- envio de body JSON;
- leitura de respostas JSON e codigos HTTP.

### Modelagem

- estrutura de chamado: `id`, `nome`, `setor`, `descricao`, `status`;
- classe `Chamado` em `chamado.py` como base para evoluir orientacao a objetos.

## Melhorias sugeridas (proximos estudos)

1. Criar endpoint `DELETE /chamados/<id>`.
2. Separar a logica em camadas (`routes`, `services`, `repository`).
3. Adicionar testes automatizados com `pytest`.
4. Adicionar autenticacao simples (token).
5. Migrar de JSON para banco real (SQLite/PostgreSQL).
6. Criar frontend consumindo essa API (React, Vue ou HTML + JS puro).

## Observacoes

- O arquivo `chamados.json` funciona como banco local para aprendizado.
- Em ambiente real, prefira banco relacional e validacoes mais robustas.
- O modo `debug=True` em `api.py` e adequado para desenvolvimento, nao para producao.
