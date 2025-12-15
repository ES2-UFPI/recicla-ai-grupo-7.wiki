# Histórico de Coletas para Produtores (Issue #10 — Prioridade P0)

**Funcionalidade selecionada (P0 do backlog):** **Histórico do Usuário** (**Issue #10**) \
**Objetivo:** Exibir ao produtor um histórico completo de todas as coletas registradas, com suporte a **paginação**, **filtros por status e data**, e **visualização detalhada** de cada coleta realizada.

---

## 1. Visão geral da solução

A funcionalidade "Histórico de Coletas para Produtores" conecta **dados do backend** (coletas registradas) ao **frontend** (tela de histórico), garantindo que:

1. Um **produtor** registra uma **coleta** (endereço, horário, materiais).
2. O **produtor** acessa a tela de histórico para visualizar todas suas coletas.
3. O sistema retorna as coletas com **paginação** (página, limite de itens).
4. O **produtor** pode filtrar por **status da coleta** (pendente, concluída, cancelada, etc).
5. O **produtor** pode filtrar por **intervalo de datas** (data inicial e final).
6. A tela exibe **detalhes de cada coleta**: endereço, materiais coletados, quantidade, peso, horário agendado e status.
7. O **coletor** não tem acesso ao histórico (autorização por role).

---

## 2. Atividades desenvolvidas

A seguir estão as atividades realizadas para entrega da funcionalidade.

---

## [back] — Testes Unitários do Histórico

### Objetivo

Garantir funcionamento correto do endpoint com cobertura de casos de sucesso, erro e edge cases.

Desenvolvido primeiro, seguindo Test Driven Development.

Implementação:

* Criado arquivo `test_producer_history.py` com 15 testes cobrindo:
  * **Autorização**: usuário não autenticado retorna 401
  * **Restrição de role**: coletor tenta acessar e recebe 403
  * **Paginação**: validar offset/limit funcionam corretamente
  * **Filtros por status**: apenas coletas com status solicitado são retornadas
  * **Filtros por data**: coletas fora do intervalo são excluídas
  * **Dados vazios**: quando não há coletas, retorna lista vazia
  * **Formato de resposta**: estrutura JSON válida
  * **Parâmetros inválidos**: página 0, limit negativo, datas mal formatadas
* Fixtures:
  * `test_client`: cliente HTTP com banco em memória
  * `mock_logged_in_produtor`: usuário PRODUTOR mockado
  * `mock_logged_in_coletor`: usuário COLETOR mockado
  * `mock_repo_defaults`: mocks de métodos do repositório
* Mocking via `app.dependency_overrides` (não usa `patch`)

### Resultado

15 testes passando, validando segurança, funcionalidade e robustez do endpoint.

---
## [back] — Endpoint de Histórico de Coletas

### Objetivo

Disponibilizar rota no backend que retorne o histórico de coletas do produtor logado com suporte a paginação e filtros.

Implementação:

* Criado endpoint `GET /residue/history` no router de resíduos.
* Query parameters:
  * `page` - número da página (padrão: 1)
  * `limit` - quantidade de itens por página (padrão: 20)
  * `status` - filtro opcional por status da coleta (ex: PENDENTE, CONCLUÍDA)
  * `start_date` - data inicial (formato ISO8601 ou YYYY-MM-DD)
  * `end_date` - data final (formato ISO8601 ou YYYY-MM-DD)
* Validação de autorização: apenas produtores (PRODUTOR) podem acessar.
* Resposta estruturada com dados da coleta, endereço e itens.

### Resultado

O Swagger passou a retornar uma lista paginada de coletas do produtor autenticado com filtros funcionais.

---

## [back] — Método de Repositório para Histórico

### Objetivo

Implementar lógica de consulta ao banco de dados para recuperar histórico com filtros.

Implementação:

* Criado método `get_producer_collection_history()` em `ResidueRepo`.
* Consulta ao banco vinculando:
  * `PickupRequest` → produtor logado
  * `PickupRequest` → `Address` (endereço legível)
  * `PickupRequestItem` → `RecyclableMaterial` (nome dos materiais)
* Suporte a filtros:
  * filtro por `status`
  * filtro por intervalo de datas (criação da coleta)
* Ordenação por data de criação (mais recentes primeiro).
* Paginação com offset/limit.

### Resultado

Dados recuperados eficientemente do banco com filtros aplicados na query SQL.

---

## [front] — Tela de Histórico de Coletas

### Objetivo

Criar interface visual que exibe o histórico de coletas do produtor logado.

Implementação:

* Criada página `HistoryPage` com:
  * **Estado de carregamento**: spinner enquanto busca dados
  * **Estado vazio**: mensagem quando não há coletas
  * **Estado de erro**: exibição de mensagens de erro
  * **Lista de coletas**: cards com informações essenciais
* Cada card exibe:
  * ID da coleta (identificador único)
  * Status (chip colorido: pendente=amarelo, concluída=verde, etc)
  * Data/hora agendada
  * Endereço da coleta
  * Materiais e quantidades
* Pull-to-refresh: atualizar lista puxando para baixo.

### Resultado

Produtor consegue visualizar todas suas coletas em interface intuitiva e responsiva.

---

## [front] — Integração com API de Histórico

### Objetivo

Conectar a tela de histórico ao endpoint do backend.

Implementação:

* Criado método `getHistory()` em `ApiService` que:
  * constrói query parameters (page, limit, status, startDate, endDate)
  * realiza requisição GET com token Bearer
  * retorna resposta JSON
* Integração na `HistoryPage`:
  * chamada ao método no `initState()`
  * parsing da resposta (lista de coletas)
  * tratamento de erro (exibe mensagem ao usuário)

### Resultado

Dados fluem do backend para a tela sem erros de comunicação.

---


## [back] — Seed de Dados de Teste

### Objetivo

Popular banco de dados com dados fictícios para facilitar testes e demonstração.

Implementação:

* Criado arquivo `seed.py` com função `seed_test_data()` que:
  * verifica se dados já existem (idempotente)
  * cria 3 usuários de teste (produtor, coletor, admin) com email e senha conhecidos
  * cria 1 endereço vinculado ao produtor
  * cria 6 materiais recicláveis (plástico, vidro, papel, metal, eletrônico, orgânico)
* Integração em `connection.py`:
  * chamada automática em `create_database()` após criar tabelas
  * log de informações quando seed é executado (ex: IDs gerados)
* Credenciais de teste:
  * Email: `produtor@test.com` | Senha: `Senha@123`
  * Email: `coletor@test.com` | Senha: `Senha@123`
  * Email: `admin@test.com` | Senha: `Senha@123`

### Resultado

Novo desenvolvedores podem iniciar o backend e imediatamente ter dados para testar a funcionalidade.

---

## 3. Correções e melhorias realizadas durante a implementação

### 3.1. Correção de autorização no endpoint

* **Problema**: endpoint aceitava coletores, violando regra de negócio (apenas produtores).
* **Solução**: adição de validação explícita de role:
  * if user.role != "PRODUTOR": raise HTTPException(403)

### 3.2. Parsing de datas em múltiplos formatos

* **Problema**: frontend pode enviar ISO8601 ou YYYY-MM-DD, causando erro de parsing.
* **Solução**: função `parse_date()` no repositório tenta ambos formatos:
  ```python
  def parse_date(d):
      if not d: return None
      try:
          return datetime.fromisoformat(d)  # ISO8601
      except:
          return datetime.strptime(d, "%Y-%m-%d")  # YYYY-MM-DD
  ```

### 3.3. Conversão de fixture em helper reutilizável

* **Problema**: testes repetiam `with patch(...)` em cada caso.
* **Solução**: criação de `set_current_user()` e `clear_current_user_override()`:
  * centraliza lógica de mock de autenticação
  * reduz verbosidade
  * padroniza abordagem via `app.dependency_overrides`

---

## 4. Arquitetura e Fluxo de Dados

```
┌─────────────────────────────────────────────────────────────────┐
│ Frontend (Flutter)                                              │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ HistoryPage                                                 │ │
│ │ - initState(): chama ApiService.getHistory()                │ │
│ │ - setState(items): renderiza cards com coletas              │ │
│ │ - Pull-to-refresh: recarrega lista                          │ │
│ └─────────────────────────────────────────────────────────────┘ │
└──────────────────────────────┬──────────────────────────────────┘
                               │ HTTP GET /residue/history
                               │ + Bearer token + query params
                               ↓
┌─────────────────────────────────────────────────────────────────┐
│ Backend (FastAPI)                                               │
│ ┌──────────────────────────────────────────────────────────────┐│
│ │ residue_router.py                                            ││
│ │ GET /history: valida token, extrai user_id, chama repo       ││
│ └──────────────────────────────────────────────────────────────┘│
│ ┌──────────────────────────────────────────────────────────────┐│
│ │ ResidueRepo.get_producer_collection_history()                ││
│ │ - query PickupRequest.producer_id == user_id                 ││
│ │ - join com Address (latitude/longitude)                      ││
│ │ - join com PickupRequestItem → RecyclableMaterial            ││
│ │ - aplicar filtros (status, data)                             ││
│ │ - paginação (offset, limit)                                  ││
│ │ - retorna lista ordenada por created_at DESC                 ││
│ └──────────────────────────────────────────────────────────────┘│
│ ┌──────────────────────────────────────────────────────────────┐│
│ │ Database (SQLite/PostgreSQL)                                 ││
│ │ - pickup_requests (id, producer_id, address_id, status)      ││
│ │ - addresses (id, user_id, street, city, latitude)            ││
│ │ - pickup_request_items (request_id, material_id, qty)        ││
│ │ - recyclable_materials (id, type, description)               ││
│ └──────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
```

---

## 5. Arquivos Criados/Modificados

### Backend

| Arquivo | Mudança | Descrição |
|---------|---------|-----------|
| `src/routes/residue_router.py` | Adicionado | Endpoint `GET /residue/history` |
| `src/database/repository/residue_repo.py` | Adicionado | Método `get_producer_collection_history()` |
| `src/database/seed.py` | Criado | Função `seed_test_data()` com 3 usuários + 1 endereço + 6 materiais |
| `src/database/connection.py` | Modificado | Chamada automática de `seed_test_data()` em `create_database()` |
| `tests/test_producer_history.py` | Criado | 15 testes unitários |
| `requirements.txt` | Modificado | Adicionado `pytest` |

### Frontend

| Arquivo | Mudança | Descrição |
|---------|---------|-----------|
| `lib/pages/history_page.dart` | Criado | Tela de histórico com loading/error/empty/list states |
| `lib/services/api_service.dart` | Adicionado | Método `getHistory()` |

---

## 6. Evidências de Desenvolvimento

Funcionalidade P0 (Primária):

* **Histórico de Coletas para Produtores — [#10](https://github.com/orgs/ES2-UFPI/projects/84?pane=issue&itemId=127092202&issue=ES2-UFPI%7Crecicla-ai-grupo-7%7C10)**

Sub-tasks implementadas:

* **[back] [Testes Unitários do Histórico](https://github.com/ES2-UFPI/recicla-ai-grupo-7/commit/e96020cfe893b41eea3721973f02c9ac6c09e3da)**
* **[back] [Endpoint de Histórico de Coletas](https://github.com/ES2-UFPI/recicla-ai-grupo-7/commit/29154e95289a188428edd4065c7c9150c2b4bbf4)**
* **[back] [Método de Repositório para Histórico](https://github.com/ES2-UFPI/recicla-ai-grupo-7/commit/29154e95289a188428edd4065c7c9150c2b4bbf4)**
* **[front] [Tela de Histórico de Coletas](https://github.com/ES2-UFPI/recicla-ai-grupo-7/commit/d580baf4e4c60301e9c44ba834b0a6667630e387)**
* **[front] [Integração com API de Histórico](https://github.com/ES2-UFPI/recicla-ai-grupo-7/commit/d580baf4e4c60301e9c44ba834b0a6667630e387)**
* **[back] [Seed de Dados de Teste](https://github.com/ES2-UFPI/recicla-ai-grupo-7/commit/adf01db1fa57992c991c27ce2294f6a255a77d76)**

* [Vídeo demonstrando](https://youtu.be/hIezVTxaDJ0)

---

## 7. Conclusão

A funcionalidade **Histórico de Coletas para Produtores** foi implementada de forma completa, cobrindo:

*  Cobertura de testes unitários (15 testes) -> Desenvolvida primeiro, seguindo TDD
*  Endpoint REST com paginação e filtros avançados
*  Tela intuitiva com estados de carregamento, erro e vazio
*  Validação de autorização (apenas produtores)
*  Dados de teste para facilitar validação
*  Correções de segurança (hash de senha)
*  Suporte a múltiplos formatos de data

O conjunto atende ao objetivo da priorização P0, pois entrega **visibilidade completa** do histórico de coletas do produtor, permitindo acompanhamento e análise de operações realizadas.

---

