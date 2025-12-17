# Conexão TI

<div align="center">

![Status](https://img.shields.io/badge/Status-Em%20Produção-success?style=for-the-badge)
![Melhoria](https://img.shields.io/badge/Melhoria-Contínua-blue?style=for-the-badge)
![Versão](https://img.shields.io/badge/Versão-1.0-purple?style=for-the-badge)

**Sistema completo de Help Desk, Gestão de Credenciais e Inventário de TI, centralizando o suporte técnico e o controle de ativos da empresa.**

*Este é um projeto interno e de código-fonte fechado. Este repositório serve como uma vitrine pública ("case study") para demonstrar sua arquitetura, funcionalidades e o impacto de negócio que ele gerou.*

[Funcionalidades](#principais-funcionalidades) •
[Arquitetura](#arquitetura-técnica) •
[Stack](#stack-de-tecnologias) •
[Resultados](#resultados-e-impacto)

</div>

---

## Preview do Sistema

<div align="center">

![Conexão TI - Demo](./assets/Conexao_TI.gif)

</div>

---

## Índice

- [Contexto e Problema](#contexto-e-problema)
- [Solução Proposta](#solução-proposta)
- [Principais Funcionalidades](#principais-funcionalidades)
- [Arquitetura Técnica](#arquitetura-técnica)
- [Stack de Tecnologias](#stack-de-tecnologias)
- [Resultados e Impacto](#resultados-e-impacto)

---

## Contexto e Problema

O setor de TI da empresa enfrentava desafios na gestão de chamados de suporte, controle de credenciais de acesso dos funcionários e inventário de equipamentos. A falta de um sistema centralizado resultava em perda de informações, dificuldade de rastreamento e riscos de segurança.

### Principais Dores Identificadas

| Problema | Impacto |
|----------|---------|
| **Chamados informais** | Solicitações via skype/discord sem rastreamento |
| **Credenciais desorganizadas** | Senhas em planilhas ou anotações inseguras |
| **Inventário desatualizado** | Falta de controle sobre equipamentos e atribuições |
| **Falta de histórico** | Impossível rastrear alterações e responsáveis |
| **Priorização manual** | Dificuldade em definir urgência dos chamados |

---

## Solução Proposta

O **Conexão TI** foi desenvolvido como uma plataforma completa para gestão de TI, unificando Help Desk, Gestão de Credenciais e Inventário em um único sistema seguro e rastreável.

### Diferenciais da Solução

- **Help Desk Completo** - Sistema de tickets com priorização e histórico
- **Credenciais Seguras** - Senhas criptografadas com Fernet
- **Inventário Inteligente** - Controle de ativos com movimentações
- **Solicitações de Compra** - Workflow de aprovação integrado
- **Rastreabilidade Total** - Histórico de todas as alterações
- **Controle de Acesso** - Permissões por função (Admin, TI, Compras, Usuário)

---

## Principais Funcionalidades

### Módulo de Chamados (Help Desk)
Sistema completo de tickets para suporte técnico.

**Recursos:**
- Abertura de chamados por qualquer usuário
- Categorização de chamados (Hardware, Software, Rede, etc.)
- Prioridade sugerida pelo usuário
- Prioridade definida pelo TI
- Atribuição de responsável
- Comentários públicos e internos
- Histórico completo de alterações
- Arquivamento de chamados antigos
- Vinculação com itens do inventário (relato de defeito)

**Status do Chamado:**
```
Aberto → Em Andamento → Aguardando Usuário → Resolvido → Fechado
```

**Prioridades:**
- Baixa
- Média
- Alta
- Urgente

---

### Módulo de Credenciais
Gestão segura de credenciais de acesso dos funcionários.

**Recursos:**
- Cadastro de credenciais por funcionário
- Senhas criptografadas (Fernet/AES)
- Múltiplos sistemas por usuário (Gmail, ERP, CRM, etc.)
- Templates de setor (sistemas padrão por departamento)
- Status de credencial (Ativa, Inativa, Expirada)
- Histórico de alterações
- Visualização segura de senhas (apenas TI/Admin)
- URL de acesso e instruções

**Segurança:**
- Criptografia simétrica com Fernet
- Chave de criptografia em variável de ambiente
- Descriptografia apenas sob demanda
- Auditoria de acessos

---

### Módulo de Inventário
Controle completo de ativos de TI.

**Recursos:**
- Cadastro de categorias (Computadores, Monitores, Periféricos, etc.)
- Cadastro de produtos (modelos/templates)
- Registro de unidades físicas (itens individuais)
- Número de série e localização
- Atribuição a funcionários
- Data de compra e garantia
- Histórico de movimentações

**Status do Item:**
- Disponível
- Em Uso
- Defeito
- Descartado

**Tipos de Movimentação:**
- Entrada no estoque
- Saída para uso
- Devolução ao estoque
- Transferência entre usuários
- Marcação como defeito
- Reparo
- Descarte

---

### Solicitações de Compra
Workflow para requisição de novos equipamentos.

**Recursos:**
- Solicitação por qualquer usuário
- Categorização e quantidade
- Justificativa obrigatória
- Prioridade (Baixa, Média, Alta, Urgente)
- Aprovação por TI/Admin
- Execução por Compras
- Vinculação com item do inventário após compra
- Histórico de status

**Fluxo de Aprovação:**
```
Usuário Solicita → TI Aprova → Compras Executa → Item Cadastrado
```

**Status da Solicitação:**
- Pendente
- Aprovado
- Rejeitado
- Em Compra
- Concluído

---

### Templates de Setor
Configuração de sistemas padrão por departamento.

**Recursos:**
- Criação de setores (Vendas, Financeiro, RH, etc.)
- Sistemas padrão por setor
- URL e instruções de acesso
- Facilita criação de credenciais para novos funcionários

---

### Relatórios
Visão gerencial das operações de TI.

**Recursos:**
- Dashboard com estatísticas
- Chamados por status/prioridade
- Inventário por categoria/status
- Solicitações de compra pendentes
- Exportação de dados

---

### Autenticação e Permissões
Sistema robusto de controle de acesso.

**Cargos Disponíveis:**
| Cargo | Permissões |
|-------|------------|
| `admin` | Acesso total, gerencia usuários e configurações |
| `ti` | Gerencia chamados, credenciais e inventário |
| `compras` | Visualiza e executa solicitações de compra |
| `usuario` | Abre chamados, visualiza seus tickets e itens atribuídos |

---

## Arquitetura Técnica

### Estrutura de Módulos (Blueprints Flask)

```
app/
├── auth/                 # Autenticação e login
├── main/                 # Dashboard e rotas principais
├── tickets/              # Módulo de chamados
│   ├── routes.py
│   └── forms.py
├── credentials/          # Módulo de credenciais
│   ├── routes.py
│   └── forms.py
├── inventory/            # Módulo de inventário
│   ├── routes.py
│   └── forms.py
├── reports/              # Módulo de relatórios
│   └── routes.py
├── models/               # Models organizados por domínio
│   ├── user.py           # Usuários e autenticação
│   ├── ticket.py         # Chamados, comentários, histórico
│   ├── credential.py     # Credenciais, setores, templates
│   ├── inventory.py      # Produtos, itens, movimentações
│   └── sector.py         # Setores da empresa
├── decorators.py         # Decorators de permissão
├── static/               # CSS, JS, imagens
└── templates/            # Templates Jinja2
```

### Modelo de Dados Simplificado

```
┌─────────────────┐
│      User       │
└─────────────────┘
        │
        ├──────────────────┬──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│     Ticket      │ │   Credential    │ │ InventoryItem   │
└─────────────────┘ └─────────────────┘ └─────────────────┘
        │                  │                  │
        ▼                  ▼                  ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│ TicketComment   │ │CredentialHist.  │ │InventoryMovem.  │
└─────────────────┘ └─────────────────┘ └─────────────────┘
        │
        ▼
┌─────────────────┐
│ TicketHistory   │
└─────────────────┘

┌─────────────────┐     ┌─────────────────┐
│ TicketCategory  │     │ SectorTemplate  │
└─────────────────┘     └─────────────────┘
                              │
                              ▼
                        ┌─────────────────┐
                        │ SystemTemplate  │
                        └─────────────────┘

┌─────────────────┐     ┌─────────────────┐
│InventoryCateg.  │────<│InventoryProduct │
└─────────────────┘     └─────────────────┘

┌─────────────────┐
│ PurchaseRequest │
└─────────────────┘
```

---

## Stack de Tecnologias

### Backend
| Tecnologia | Uso |
|------------|-----|
| ![Python](https://img.shields.io/badge/Python_3.11-3776AB?style=for-the-badge&logo=python&logoColor=white) | Linguagem principal |
| ![Flask](https://img.shields.io/badge/Flask_3.0-000000?style=for-the-badge&logo=flask&logoColor=white) | Framework web |
| ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white) | ORM |
| ![Cryptography](https://img.shields.io/badge/Cryptography-3776AB?style=for-the-badge) | Criptografia Fernet |

### Banco de Dados
| Tecnologia | Uso |
|------------|-----|
| ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white) | Banco principal (produção) |
| ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) | Banco de desenvolvimento |

### Frontend
| Tecnologia | Uso |
|------------|-----|
| ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) | Estrutura |
| ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white) | Estilização |
| ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) | Interatividade |
| ![Bootstrap](https://img.shields.io/badge/Bootstrap_5-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white) | Framework CSS |
| ![Font Awesome](https://img.shields.io/badge/Font_Awesome-339AF0?style=for-the-badge&logo=fontawesome&logoColor=white) | Ícones |

### Infraestrutura
| Tecnologia | Uso |
|------------|-----|
| ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) | Containerização |
| ![Gunicorn](https://img.shields.io/badge/Gunicorn-499848?style=for-the-badge&logo=gunicorn&logoColor=white) | WSGI Server |
| ![Linux](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white) | Sistema Operacional |

---

## Segurança

### Medidas Implementadas

- **Senhas de Usuários**: Hash com Werkzeug (bcrypt)
- **Credenciais de Sistemas**: Criptografia Fernet (AES-128)
- **CSRF Protection**: Tokens em todos os formulários
- **Session Cookies**: HttpOnly e SameSite
- **Controle de Acesso**: Decorators de permissão por função
- **Auditoria**: Histórico de todas as alterações

---

## Resultados e Impacto

A implementação do Conexão TI transformou a gestão de suporte e ativos da empresa, trazendo organização, segurança e rastreabilidade para as operações de TI.

### Benefícios Alcançados

- **Organização do Suporte** - Chamados centralizados com histórico completo
- **Segurança de Credenciais** - Senhas criptografadas e auditáveis
- **Controle de Ativos** - Inventário atualizado com movimentações
- **Rastreabilidade** - Histórico de todas as ações e responsáveis
- **Eficiência** - Redução do tempo de resposta a chamados
- **Compliance** - Auditoria de acessos e alterações

---

## Licença

Este projeto é proprietário e de código-fonte fechado. Este repositório serve apenas como demonstração pública das capacidades e arquitetura do sistema.

---

<div align="center">

**Desenvolvido para otimizar operações de Tecnologia da Informação**

</div>
