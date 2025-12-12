### Implementação de funcionalidade extra no aplicativo como Avaliação Final.

Desenvolvido por: [Luis Henrique da Silva Monteiro](https://github.com/luislhd22)

### Mapa Interativo de Coleta (Issue #4 — Prioridade P0)

**Funcionalidade selecionada (P0 do backlog):** **Mapa Interativo de Coleta** (**Issue #4**) \
**Objetivo:** Exibir no mapa os pontos de coleta disponíveis, permitir **visualização de detalhes**, **filtragem por tipo de resíduo** e **atualização automática** dos pontos, com base em coletas registradas por produtores e endereços cadastrados pelos usuários.

---

## 1. Visão geral da solução

A funcionalidade “Mapa Interativo de Coleta” conecta **dados do backend** (coletas + endereços + itens) ao **frontend** (mapa interativo), garantindo que:

1. Um **produtor** cadastra um **endereço** (com latitude/longitude).
2. Um **produtor** registra uma **coleta**, vinculando o endereço cadastrado.
3. O sistema disponibiliza os **pontos de coleta** via endpoint específico para o mapa.
4. O **coletor** acessa o mapa e visualiza **pins** gerados dinamicamente.
5. Ao clicar em um pin, o coletor visualiza **detalhes essenciais** do ponto.
6. O coletor pode aplicar **filtros por tipo de resíduo**.
7. O mapa pode ser **atualizado automaticamente**, sem recarregar a página.

---

## 2. Atividades desenvolvidas 

A seguir estão as atividades realizadas para entrega da funcionalidade, cada uma **com a issue correspondente**.

---

## [back] #25 — Configuração da API de Mapas

### Objetivo

Disponibilizar uma rota no backend que retorne os pontos necessários para renderizar os pins no mapa (id, status, latitude, longitude e endereço legível).

Implementação:

* Criado/ajustado endpoint no router de resíduos para servir os dados do mapa.
* Consulta ao banco vinculando:

  * `PickupRequest` → `Address` (para latitude/longitude)
  * montagem do campo textual de endereço para exibição.

### Resultado

O Swagger passou a retornar uma lista de pontos com as coordenadas necessárias para o frontend renderizar corretamente os pins.

---

## [front] #26 — Exibição dos Pontos de Coleta

### Objetivo

Exibir no mapa, com pins, a localização de todos os resíduos disponíveis para coleta.

Implementação:

* Criação da tela do mapa com `flutter_map`.
* Criação de model para representar os pontos (`PickupPoint`).
* Criação de service para consumir endpoint de mapa (ex: `/residue/map_points`).
* Renderização dos pins dinamicamente (sem pin fixo).

### Resultado

* Pins passaram a ser renderizados a partir do retorno real do backend.
* O mapa passou a centralizar no primeiro ponto disponível (quando há pontos retornados).

---

## #27 — Detalhamento dos Pontos de Coleta

### Objetivo

Ao clicar em um pin no mapa, permitir ao coletor ver informações essenciais:

* endereço
* tipo(s) de material
* volume/peso estimado
* horário de disponibilidade (data/hora agendada)

Implementação:

* Adição de interação nos marcadores (ex.: tooltip/dialog/modal).
* Na ação de clique, exibição do resumo do ponto (dados vindos do backend).
* O detalhamento utiliza os dados já retornados (ou complementa via endpoint específico, se adotado no projeto).

### Resultado

O coletor passou a ter visibilidade do que será coletado antes de se deslocar ao ponto.

---

## [front] #28 — Implementação de Filtros

### Objetivo

Permitir filtrar os pontos de coleta por tipo de resíduo (ex.: plástico, vidro, papel).

Implementação:

* Implementação de UI de filtro (dropdown, chips ou menu).
* Ao alterar o filtro:

  * o frontend filtra localmente os pontos já carregados **ou**
  * realiza nova consulta ao backend com query param (dependendo da estratégia aplicada).
* Atualização imediata do conjunto de pins exibidos no mapa.

### Resultado

O coletor consegue organizar rotas e focar em um tipo específico de material.

---

## [front] #29 — Atualização do Mapa em Tempo Real

### Objetivo

Atualizar automaticamente os pontos no mapa quando novas coletas forem adicionadas/confirmadas, sem recarregar a página.

Implementação:

* Implementado mecanismo de atualização periódica (polling) no frontend:

  * a cada X segundos, requisita novamente `/residue/map_points`
  * compara/atualiza lista de pontos e markers
* O comportamento elimina a necessidade do usuário fechar/abrir o mapa para ver novas coletas.

### Resultado

Pins são atualizados dinamicamente durante a sessão do coletor.

---

## [back] #57 — Cadastro de endereço do usuário

### Problema identificado

A coleta exigia `address_id`, porém o usuário final não conhece o ID, e o sistema precisa de latitude/longitude para mapear a coleta.

### Objetivo

Permitir cadastro real de endereço com coordenadas no backend.

Implementação:

* Criada rota de cadastro de endereço (ex.: `/address/register`) no backend.
* Validação e persistência de:

  * rua, número, cidade, estado, CEP
  * latitude e longitude
* Endereço passa a ser vinculado ao usuário logado (producer/coletor).

### Resultado

O backend passou a armazenar endereços corretamente e suportar o fluxo do mapa.

---

## [front] #58 — Tela de cadastro de endereço

### Objetivo

Criar tela para o usuário cadastrar endereço de forma simples, pedindo permissão de localização quando necessário.

Implementação:

* Criada tela `RegisterAddressPage` com formulário:

  * rua, número, cidade, estado, CEP
* Integração com `geolocator` para:

  * pedir permissão
  * obter latitude/longitude automaticamente (modo “usar minha localização”)
* Integração com endpoint `/address/register`.

### Resultado

Usuário consegue cadastrar endereço sem conhecer coordenadas manualmente.

---

## 3. Correções e melhorias realizadas durante a implementação

### 3.1. Ajuste no cadastro de coleta usando endereço válido

* Problema: cadastro de coleta falhava (“Endereço não encontrado”) quando o usuário digitava “Rua X 123” em um campo que esperava `address_id`.
* Solução: padronização do fluxo:

  1. cadastrar endereço e obter `address_id`
  2. registrar coleta referenciando esse `address_id`.

### 3.2. Correção de exibição no “Minhas Coletas”

* Problema: no app, o produtor via `address_id` e `material_id` ao invés de texto legível.
* Solução no backend:

  * criado campo de saída textual (`address_text`) evitando conflito com o relacionamento ORM `address`.
  * itens passaram a incluir label de material (ex.: `material_type`).
* Solução no frontend:

  * página de “Minhas Coletas” ajustada para exibir `address_text` e `material_type`.

---

## 5. Evidências de desenvolvimento 

Funcionalidade P0 (principal):

* **Mapa Interativo de Coleta — [#4](https://github.com/ES2-UFPI/recicla-ai-grupo-7/issues/4)**

Sub-issues implementadas:

* **[back] Configuração da API de Mapas — [#25](https://github.com/ES2-UFPI/recicla-ai-grupo-7/issues/25)**
* **[front] Exibição dos Pontos de Coleta — [#26](https://github.com/ES2-UFPI/recicla-ai-grupo-7/issues/26)**
* **Detalhamento dos Pontos de Coleta — [#27](https://github.com/ES2-UFPI/recicla-ai-grupo-7/issues/27)**
* **[front] Implementação de Filtros — [#28](https://github.com/ES2-UFPI/recicla-ai-grupo-7/issues/28)**
* **[front] Atualização do Mapa em Tempo Real — [#29](https://github.com/ES2-UFPI/recicla-ai-grupo-7/issues/29)**
* **[back] Cadastro de endereço do usuário — [#57](https://github.com/ES2-UFPI/recicla-ai-grupo-7/issues/57)**
* **[front] Criar tela de cadastro de endereço — [#58](https://github.com/ES2-UFPI/recicla-ai-grupo-7/issues/58)**

---

## 6. Vídeo de Apresentação:

✅ **Vídeo apresentando o uso da funcionalidade implementada**
* **Link: https://youtu.be/CkifKjhClAE** 

---

## 7. Conclusão

A funcionalidade **Mapa Interativo de Coleta (#4)** foi implementada de forma completa, cobrindo:

* cadastro de endereço com coordenadas
* criação de coletas vinculadas a endereços
* exibição dos pontos no mapa
* detalhamento por pin
* filtros por tipo de resíduo
* atualização automática sem recarregar
* correções de exibição para melhor experiência do usuário

O conjunto atende ao objetivo da priorização P0, pois entrega o fluxo principal de uso do sistema: **produtor registra coleta e coletor localiza pontos no mapa para executar a coleta**.
