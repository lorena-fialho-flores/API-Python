# Tutorial: Configurando o Ambiente para API com FastAPI + PostgreSQL

---

## Passo 1 — Instalar o VSCode e extensões

1. Baixe e instale o [VSCode](https://code.visualstudio.com)
2. Instale as extensões abaixo (menu **Extensions** ou `Ctrl+Shift+X`):
   - `Python`
   - `Thunder Client`
   - `PowerShell`

---

## Passo 2 — Instalar o Python

> Pule este passo se o Python já estiver instalado. Verifique com `python --version` no terminal.

- Baixe em [python.org](https://www.python.org/downloads/) e siga o instalador.

---

## Passo 3 — Criar e ativar o ambiente virtual

```bash
# Criar o ambiente virtual
python -m venv <nome_do_ambiente>

# Ativar (Windows)
.\<nome_do_ambiente>\Scripts\activate
```

---

## Passo 4 — Instalar as dependências

Com o ambiente virtual ativado, execute:

```bash
pip install psycopg2-binary
pip install sqlalchemy
pip install fastapi
pip install asyncpg
pip install uvicorn
pip install "pydantic<2.0"
```

---

## Passo 5 — Criar o banco de dados na nuvem (Aiven)

1. Acesse [aiven.io](https://aiven.io) e clique em **Get started for free**
2. Crie uma conta
3. Clique em **Create Service**
4. Selecione **PostgreSQL**
5. Escolha o plano **Free**
6. Preencha as informações solicitadas e confirme a criação

> Guarde as credenciais geradas (host, porta, usuário, senha, banco) — serão usadas na conexão.

---

## Passo 6 — Instalar o DBeaver (IDE de banco de dados)

1. Acesse [dbeaver.io/download](https://dbeaver.io/download/)
2. Selecione **DBeaver Community 25.0.5**
3. Escolha **Windows (installer)**
4. Execute o arquivo `.exe` e siga o instalador

---

## Passo 7 — Criar a estrutura do projeto

Escolha um diretório e crie a seguinte estrutura de pastas:

```
Project_API/
├── api/
│   └── v1/
│       └── endpoints/
├── core/
├── models/
└── schemas/
```

**Comandos para criar no terminal:**

```bash
mkdir -p Project_API/api/v1/endpoints
mkdir Project_API/core
mkdir Project_API/models
mkdir Project_API/schemas
```

---

## Passo 8 — Abrir o projeto no VSCode

1. Abra o VSCode
2. Clique em **File** > **Open Folder**
3. Selecione a pasta `Project_API`
