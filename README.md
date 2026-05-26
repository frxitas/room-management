# Room Management

Sistema de gerenciamento de salas desenvolvido com Django e Bootstrap 5.3.

## Tecnologias

- Python 3.9+
- Django 4.2 LTS
- Bootstrap 5.3.3
- SQLite (desenvolvimento)

## Requisitos

- Python 3.9 ou superior
- pip

## Instalação

```bash
# Clone o repositório
git clone <url-do-repositorio>
cd room-management

# Crie e ative o ambiente virtual
python3 -m venv venv
source venv/bin/activate

# Instale as dependências
pip install -r requirements.txt

# Execute as migrações
python manage.py migrate

# Inicie o servidor de desenvolvimento
python manage.py runserver
```

Acesse em: http://127.0.0.1:8000/

## Estrutura do Projeto

```
room-management/
├── manage.py
├── requirements.txt
├── room_management/       # Configuração do projeto Django
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── core/                  # App principal
│   ├── views.py
│   └── urls.py
└── templates/
    ├── base.html          # Template base com Bootstrap 5.3
    └── home.html          # Página de boas-vindas
```

## Funcionalidades

- Página de boas-vindas responsiva
- Layout base com navbar e footer reutilizáveis
- Integração com Bootstrap 5.3 via CDN

## Fluxo de Trabalho com Git Worktrees

O projeto utiliza git worktrees para permitir trabalho simultâneo em múltiplas features sem trocar de branch.

### Estrutura

```
~/repos/estudos/
├── room-management/              # worktree principal (main)
└── room-management-wt/           # worktrees de features
    ├── feature-rooms/            # branch feature/rooms
    ├── feature-reservations/     # branch feature/reservations
    └── feature-reports/          # branch feature/reports
```

### Comandos Úteis

```bash
# Listar todas as worktrees
git worktree list

# Criar nova worktree para uma feature
git worktree add -b feature/<nome> ../room-management-wt/feature-<nome>

# Remover uma worktree após merge
git worktree remove ../room-management-wt/feature-<nome>

# Merge de feature na main (a partir da worktree principal)
git merge feature/<nome>

# Deletar branch após merge
git branch -d feature/<nome>
```

### Branches Ativas

| Branch | Worktree | Descrição |
|--------|----------|-----------|
| `main` | `room-management/` | Branch principal estável |
| `feature/rooms` | `room-management-wt/feature-rooms/` | Gestão de salas |
| `feature/reservations` | `room-management-wt/feature-reservations/` | Sistema de reservas |
| `feature/reports` | `room-management-wt/feature-reports/` | Relatórios e métricas |
