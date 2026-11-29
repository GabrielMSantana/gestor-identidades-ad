# Gestor de Identidades AD

[![Testes](https://github.com/GabrielMSantana/gestor-identidades-ad/actions/workflows/testes.yml/badge.svg)](https://github.com/GabrielMSantana/gestor-identidades-ad/actions/workflows/testes.yml)
![Python](https://img.shields.io/badge/python-3.11%2B-blue)
[![Ruff](https://img.shields.io/badge/c%C3%B3digo-ruff-261230)](https://docs.astral.sh/ruff/)

Robô em Python que mantém o **Active Directory sincronizado com o RH**: cria a conta de quem foi admitido, renomeia quem mudou de nome, move quem trocou de área e desativa quem saiu. Tudo com **modo de simulação (DRY_RUN)** e localização do usuário **pelo CPF**, para nunca mexer na conta errada.

> **Em produção, este robô cuida do ciclo de vida das contas de cerca de 1.300 colaboradores.**
> Esta é a versão de portfólio de um sistema que desenvolvi e mantenho. Nomes de banco, tabelas, procedures, domínio, OUs, servidores e dados foram trocados por exemplos genéricos. A lógica e a arquitetura são as mesmas.

![Demo: simulação, execução real e segunda execução sem nenhuma escrita no AD](docs/demo.gif)

---

## O problema

Sem automação, a TI depende de chamados do RH para cada admissão, troca de área e desligamento. Na prática isso gera:

- **conta de ex-colaborador ativa** dias depois do desligamento (risco de segurança);
- colaborador novo **sem acesso no primeiro dia**;
- usuário na **OU e no grupo errados** depois de trocar de área (permissões erradas);
- **homônimos**: duas pessoas com o mesmo nome, e a alteração cai na conta errada.

Os requisitos do robô:

- O RH (ERP TOTVS Protheus) é a **fonte da verdade**; o AD tem que refletir o RH todo dia.
- **Nunca agir na pessoa errada**, mesmo com nomes iguais ou contas antigas esquecidas no AD.
- Poder **simular uma execução inteira** com os dados reais do dia antes de liberar.
- Rodar de novo sem efeito colateral (**idempotente**).

## Como funciona

```mermaid
flowchart LR
    RH[(RH / ERP)] -- batimento --> CA[(colaboradores<br/>ativos)]
    CA -- procedures --> T[(tabela de controle<br/>+ filas)]
    T --> C[1. criar]
    T --> R[2. renomear]
    T --> M[3. mover]
    T --> S[4. sincronizar]
    T --> D[5. desativar]
    C & R & M & S & D -- "localiza por CPF<br/>(LDAP)" --> AD[(Active Directory)]
    C & R & M & S & D -- "escreve<br/>(API interna + JWT)" --> AD
    C & R & M & S & D -- "status / DN" --> T
```

O ciclo diário roda nesta ordem:

| # | Fluxo | O que faz |
|---|---|---|
| 0 | **Batimento** | Copia os ativos do RH para a tabela de colaboradores ativos. |
| 1 | **Criação** | A procedure calcula login, OU e grupo dos admitidos; o robô cria a conta com **senha temporária aleatória** e grava o **CPF na `description`**. |
| 2 | **Renomeação** | Quem mudou de nome no RH é renomeado no AD, localizado **obrigatoriamente pelo CPF**. O login não muda. |
| 3 | **Movimentação** | Quem trocou de centro de custo muda de OU e de grupo. Se o AD já estiver certo, só atualiza o banco. |
| 4 | **Sincronização** | Confere todos os ativos e devolve para o lugar certo quem foi movido à mão no AD. |
| 5 | **Desativação** | Quem saiu do RH é desativado, movido para a OU de Desligados e colocado no grupo de desativados, que tira todas as permissões, inclusive o login. |

Fora do ciclo há três [rotinas manuais](rotinas_manuais/README.md) de auditoria e saneamento (CPF na description e desligados).

## Decisões técnicas

| Desafio | Solução |
|---|---|
| Homônimos e contas antigas: alterar a pessoa errada | O CPF fica na `description` da conta. Toda busca começa por ele (`SincronizarUsuarioBuscaDN`); nome e login são só fallback, em ordem de confiança. A renomeação **só** aceita CPF. |
| O mesmo CPF em duas contas do AD | A busca lança `CpfDuplicadoADException` e o fluxo **bloqueia** aquela pessoa (e segue com as outras), registrando para correção humana. |
| Testar com dados reais sem risco | `DRY_RUN` permanente, checado em **duas camadas** (caso de uso e repositório). `DRY_RUN_EXECUTE_PROCS` deixa as procedures montarem as filas reais durante a simulação. Detalhes em [docs/modo_seguro.md](docs/modo_seguro.md). |
| Rodar de novo não pode duplicar nada | Cada fluxo compara o estado do AD com o esperado antes de agir: "já está no destino" vira só update no banco; "já está em Desligados" idem; conta existente na criação conta como sucesso. |
| Ex-colaborador que volta para a empresa | A conta desativada é mantida, como histórico. Na readmissão, a sincronização (que roda **antes** do desligamento, de propósito) reencontra a conta pelo CPF, tira do grupo de desativados e coloca na OU e no grupo do cargo atual. A pessoa volta só com o acesso do cargo novo, nada do anterior. |
| Destino calculado errado (centro de custo sem OU) | A procedure marca `CENTRO_CUSTO INVALIDO`/`NAO POSSUI CAMINHO`; o robô **bloqueia** em vez de mover para um lugar qualquer. |
| Token da API expira no meio da execução | Ao receber 401, o cliente renova o JWT **uma vez** e repete a chamada. Credenciais da API ficam **criptografadas no SQL Server** (chave simétrica + certificado), lidas uma vez por execução. |
| Um registro com erro não pode parar o lote | Cada pessoa roda dentro do próprio `try`; erros e bloqueios vão para um resumo no fim do log, com CPF, login e motivo. |
| Log útil para quem opera | Só ações, bloqueios e falhas geram linha individual; casos OK entram só no total. As auditorias devolvem listas prontas em `IN (...)` para colar no SQL. |
| Injeção em filtro LDAP e SQL | Valores escapados no filtro LDAP (RFC 4515) e queries com parâmetros (`?`). |

## Arquitetura

Camadas no estilo Clean Architecture. Os casos de uso dependem só de **contratos** (`ports.py`), separados por fluxo (Interface Segregation). O mesmo ciclo roda com SQL Server + LDAP + API em produção ou com banco, AD e RH em memória na demo e nos testes.

```
src/
├── domain/
│   ├── dn.py                       # regras de DN e CPF (normalizar, comparar, caminho inválido)
│   ├── excecoes.py                 # CpfDuplicadoADException
│   ├── senha.py                    # senha temporária aleatória
│   └── status.py                   # TP_STATUS: pendente, ativo, desligado
├── application/
│   ├── ports.py                    # contratos: repositórios por fluxo, DiretorioAD, e-mail
│   ├── modo_execucao.py            # DRY_RUN / DRY_RUN_EXECUTE_PROCS
│   └── use_cases/
│       ├── ciclo_diario.py         # orquestra os 5 fluxos
│       ├── criar_usuario/          # service + validator + mapper + interpretador
│       ├── atualizar_usuario/      # renomeação pelo CPF
│       ├── modificar_usuario/      # movimentação de OU/grupo
│       ├── sincronizar_usuarios/   # sincronização + busca segura de DN
│       ├── desativar_usuario/
│       ├── sincronizar_cpf_descricao/   # rotina manual
│       ├── validar_cpf_descricao_ad/    # rotina manual (auditoria)
│       ├── sincronizar_desligados/      # rotina manual
│       └── relatorios/             # CSV + e-mail diário de criação
├── infrastructure/
│   ├── active_directory/
│   │   ├── ad_service.py           # LDAP (ldap3) + API interna
│   │   └── ad_memoria.py           # AD em memória (demo/testes)
│   ├── repositories/
│   │   ├── sqlserver_identidades_repository.py   # todas as queries
│   │   └── memoria_identidades_repository.py     # simula tabelas e procedures
│   ├── external/                   # cliente da API do AD, JWT, credenciais
│   ├── database/                   # conexão SQL Server com reconexão
│   ├── rh/rh_falso.py              # RH falso + organograma de exemplo
│   ├── mail/                       # SMTP
│   └── logger/                     # log com rotação diária
├── config/settings.py              # .env, só quando o recurso é usado
├── bootstrap.py                    # monta produção ou demo
└── demo.py
rotinas_manuais/                    # auditoria e saneamento (fora do ciclo)
sql/                                # tabelas e procedures de exemplo
tests/                              # pytest
```

## Rodando

Requer Python 3.11 ou superior.

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows  (Linux/macOS: source .venv/bin/activate)
pip install -r requirements-dev.txt
```

### Demo (sem AD e sem banco)

```bash
python main.py demo
python main.py demo --qtd 5000 -v     # cenário maior, com o log de cada ação
```

A demo monta um cenário com 1.300 colaboradores e as situações do dia a dia (admissões, desligamentos, troca de área, mudança de nome, usuário movido à mão, homônimos, CPF duplicado, contas antigas sem CPF e centro de custo sem OU). Ela roda o ciclo em **DRY_RUN**, depois **de verdade** e depois **de novo**, para provar a idempotência:

```
Cenario: 1300 colaboradores no RH, 1275 contas no AD

== 1) DRY_RUN (simulacao)
  criacao        simulados=24, criados=0, sem_ou_aguardando=2
  renomeacao     renomeados=0, simulados=8, falhas=0
  movimentacao   movidos=0, simulados=21, bloqueados=1, falhas=0
  sincronizacao  ja_corretos=1267, movidos=0, simulados=6, bloqueados=1, nao_encontrados=0
  desligamento   desativados=0, ja_em_desligados=0, simulados=20, erros=0
  AD intacto apos DRY_RUN: True

== 2) Execucao real
  criacao        simulados=0, criados=24, sem_ou_aguardando=2
  renomeacao     renomeados=8, simulados=0, falhas=0
  movimentacao   movidos=21, simulados=0, bloqueados=1, falhas=0
  sincronizacao  ja_corretos=1291, movidos=6, simulados=0, bloqueados=1, nao_encontrados=0
  desligamento   desativados=20, ja_em_desligados=0, simulados=0, erros=0

== 3) Rodando de novo (idempotencia)
  ...
  Escritas no AD na segunda execucao: 0

== 4) Rotina manual: CPF na description
  sem CPF antes=39, preenchidos=39, sem CPF depois=0, duplicados no AD=1
```

O `bloqueados=1` que sobra é o CPF duplicado no AD: o robô se recusa a mexer até alguém resolver.

### Testes

```bash
pytest
ruff check .      # padrão do código (estilo, imports, erros comuns)
```

A cada push, o GitHub Actions roda o Ruff, os testes e a demo numa máquina limpa.

56 testes cobrem, entre outros:
- busca por CPF com homônimos, CPF duplicado e os fallbacks por nome e login;
- cada fluxo em modo real e em DRY_RUN (o AD e o banco não mudam);
- destino inválido bloqueado, "já está no destino" sem chamada ao AD;
- renomeação que não toca no homônimo;
- regras conservadoras da rotina de CPF (não sobrescrever, nome truncado, correção de login);
- renovação do token com uma única repetição;
- queries parametrizadas e filtro LDAP escapado;
- o ciclo completo da demo.

### Produção

1. Crie as tabelas com `sql/001_criar_tabelas.sql` (as procedures em `sql/002_procedures_exemplo.sql` são simplificadas).
2. Copie `.env.example` para `.env` e preencha. Ele já vem com `DRY_RUN=true`.
3. Rode e leia o log; depois mude para `DRY_RUN=false`:

```bash
python main.py executar
```

Em produção, o robô roda agendado como serviço no Windows, com deploy por GitHub Actions em runner self-hosted.

## Stack

Python · ldap3 · SQL Server (T-SQL, pyodbc) · API REST com JWT · requests · pytest · Ruff · GitHub Actions

---

Feito por **Gabriel Santana**: [LinkedIn](https://www.linkedin.com/in/gabrielcesarsantana)
