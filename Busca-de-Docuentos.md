<html><head></head><body><h1>📄 Documents.find() — Documentação Completa</h1>
<p>Método para busca de documentos no Sistema GED (Gerenciamento Eletrônico de Documentos) via Elasticsearch.</p>
<hr>
<h2>Sumário</h2>
<ul>
<li><a href="https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#assinatura">Assinatura</a></li>
<li><a href="https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#par%C3%A2metros-de-configura%C3%A7%C3%A3o-options">Parâmetros de Configuração (options)</a></li>
<li><a href="https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#par%C3%A2metros-de-consulta-query">Parâmetros de Consulta (query)</a>
<ul>
<li><a href="https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#pagina%C3%A7%C3%A3o-e-proje%C3%A7%C3%A3o">Paginação e Projeção</a></li>
<li><a href="https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#filtros-de-%C3%A1rea-tipo-e-box">Filtros de Área, Tipo e Box</a></li>
<li><a href="https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#categorias-e-tags">Categorias e Tags</a></li>
<li><a href="https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#%C3%ADndices-campos-customizados">Índices (Campos Customizados)</a></li>
<li><a href="https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#operadores-por-tipo-de-campo">Operadores por Tipo de Campo</a></li>
<li><a href="https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#status-do-documento">Status do Documento</a></li>
<li><a href="https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#status-de-armazenamento">Status de Armazenamento</a></li>
<li><a href="https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#filtros-de-data">Filtros de Data</a></li>
<li><a href="https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#busca-textual-e-inteligente">Busca Textual e Inteligente</a></li>
<li><a href="https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#ordena%C3%A7%C3%A3o">Ordenação</a></li>
<li><a href="https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#outros-filtros">Outros Filtros</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#exemplos-completos">Exemplos Completos</a></li>
<li><a href="https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#retorno-da-api">Retorno da API</a></li>
</ul>
<hr>
<h2>Assinatura</h2>
<pre><code class="language-javascript">const result = await documents.find(params, session);
</code></pre>
<p><strong>Retorno:</strong> <code>Promise&lt;object&gt;</code> — Objeto contendo os documentos encontrados, total e metadados de paginação.</p>
<hr>
<h2>Parâmetros de Configuração (options)</h2>
<p>Parâmetros de nível superior que controlam o comportamento da busca.</p>

Parâmetro | Tipo | Obrigatório | Default | Descrição
-- | -- | -- | -- | --
orgId | string | ✅ Sim | — | ID da organização. Sempre obrigatório.
user | object | Não | — | Objeto do usuário. Se não fornecido, será buscado via userId. Ambos user e userId são necessários por segurança.
userId | string | Não | — | ID do usuário. Se user não for fornecido, o sistema busca o usuário por este ID.
project | string[] | Não | — | Lista de campos que devem ser obrigatoriamente projetados (retornados) no resultado.
checkPermissions | boolean | Não | true | Se true, aplica filtros de permissão na query.
getCompleteTotal | boolean | Não | false | O Elasticsearch retorna no máximo 10.000 no total count. Se o resultado atingir 10.000 e este parâmetro for true, faz uma busca adicional para obter a contagem real.
permittedDocAreas | string[] | Não | — | Array de docAreaIds com permissão de leitura (READ) para o usuário. Obrigatório se checkPermissions for true.
join | object[] | Não | — | Define joins para enriquecer os dados durante a query (ver abaixo).
noResultPreparation | boolean | Não | false | Se true, retorna o resultado bruto do Elasticsearch sem formatação.
extraFilters | object | Não | — | Condições de filtro adicionais a serem aplicadas na query.
query | object | Não | — | Objeto contendo os parâmetros de consulta (detalhado na seção seguinte).

</body></html># 📄 Documents.find() — Documentação Completa

Método para busca de documentos no Sistema GED (Gerenciamento Eletrônico de Documentos) via Elasticsearch.

---

## Sumário

- [[Assinatura](https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#assinatura)](#assinatura)
- [[Parâmetros de Configuração (options)](https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#par%C3%A2metros-de-configura%C3%A7%C3%A3o-options)](#parâmetros-de-configuração-options)
- [[Parâmetros de Consulta (query)](https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#par%C3%A2metros-de-consulta-query)](#parâmetros-de-consulta-query)
  - [[Paginação e Projeção](https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#pagina%C3%A7%C3%A3o-e-proje%C3%A7%C3%A3o)](#paginação-e-projeção)
  - [[Filtros de Área, Tipo e Box](https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#filtros-de-%C3%A1rea-tipo-e-box)](#filtros-de-área-tipo-e-box)
  - [[Categorias e Tags](https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#categorias-e-tags)](#categorias-e-tags)
  - [[Índices (Campos Customizados)](https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#%C3%ADndices-campos-customizados)](#índices-campos-customizados)
  - [[Operadores por Tipo de Campo](https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#operadores-por-tipo-de-campo)](#operadores-por-tipo-de-campo)
  - [[Status do Documento](https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#status-do-documento)](#status-do-documento)
  - [[Status de Armazenamento](https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#status-de-armazenamento)](#status-de-armazenamento)
  - [[Filtros de Data](https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#filtros-de-data)](#filtros-de-data)
  - [[Busca Textual e Inteligente](https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#busca-textual-e-inteligente)](#busca-textual-e-inteligente)
  - [[Ordenação](https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#ordena%C3%A7%C3%A3o)](#ordenação)
  - [[Outros Filtros](https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#outros-filtros)](#outros-filtros)
- [[Exemplos Completos](https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#exemplos-completos)](#exemplos-completos)
- [[Retorno da API](https://claude.ai/chat/42349e5c-602c-4050-b352-5e9ff78b11dc#retorno-da-api)](#retorno-da-api)

---

## Assinatura

```javascript
const result = await documents.find(params, session);
```

**Retorno:** `Promise<object>` — Objeto contendo os documentos encontrados, total e metadados de paginação.

---

## Parâmetros de Configuração (options)

Parâmetros de nível superior que controlam o comportamento da busca.

| Parâmetro | Tipo | Obrigatório | Default | Descrição |
|---|---|---|---|---|
| `orgId` | `string` | ✅ Sim | — | ID da organização. **Sempre obrigatório.** |
| `user` | `object` | Não | — | Objeto do usuário. Se não fornecido, será buscado via `userId`. Ambos `user` e `userId` são necessários por segurança. |
| `userId` | `string` | Não | — | ID do usuário. Se `user` não for fornecido, o sistema busca o usuário por este ID. |
| `project` | `string[]` | Não | — | Lista de campos que devem ser obrigatoriamente projetados (retornados) no resultado. |
| `checkPermissions` | `boolean` | Não | `true` | Se `true`, aplica filtros de permissão na query. |
| `getCompleteTotal` | `boolean` | Não | `false` | O Elasticsearch retorna no máximo 10.000 no total count. Se o resultado atingir 10.000 e este parâmetro for `true`, faz uma busca adicional para obter a contagem real. |
| `permittedDocAreas` | `string[]` | Não | — | Array de `docAreaIds` com permissão de leitura (READ) para o usuário. **Obrigatório se `checkPermissions` for `true`.** |
| `join` | `object[]` | Não | — | Define joins para enriquecer os dados durante a query (ver abaixo). |
| `noResultPreparation` | `boolean` | Não | `false` | Se `true`, retorna o resultado bruto do Elasticsearch sem formatação. |
| `extraFilters` | `object` | Não | — | Condições de filtro adicionais a serem aplicadas na query. |
| `query` | `object` | Não | — | Objeto contendo os parâmetros de consulta (detalhado na seção seguinte). |

### Join — Enriquecimento de Dados

O parâmetro `join` permite buscar dados relacionados durante a consulta. Cada item do array é um objeto com a seguinte estrutura:

| Propriedade | Tipo | Descrição |
|---|---|---|
| `field` | `string` | Nome do campo no documento que contém o ID de referência. |
| `domain` | `string` | Nome do domínio/coleção onde buscar os dados. |
| `getFunc` | `string` | Função de busca a ser usada. Se omitido, usa `findById`. |
| `attributeName` | `string` | Nome do atributo no resultado onde os dados do join serão adicionados. |
| `fields` | `string[]` | Campos a serem retornados do domínio relacionado. |

**Exemplo de Join:**

```javascript
const params = {
  orgId: '5df2b09b18be0a4b3c1ea325',
  join: [
    {
      field: 'orgId',
      domain: 'organizations',
      getFunc: 'getModelData',
      attributeName: 'organization',
      fields: ['_id', 'name', 'avatar']
    }
  ],
  query: { /* ... */ }
};
```

---

## Parâmetros de Consulta (query)

Todos os parâmetros de consulta ficam dentro do objeto `query`. Cada parâmetro possui um **alias curto** (usado internamente) e um **nome descritivo**.

### Paginação e Projeção

| Alias | Nome | Tipo | Default | Descrição |
|---|---|---|---|---|
| `p` | perPage | `number` | `10` | Quantidade de resultados por página. Se não especificado, o ES retorna 10. |
| `i` | page | `number` | `0` | Número da página (base zero: `0` = primeira página). |
| `pj` | project | `string[]` | — | Array de campos a serem projetados (retornados). Para campos de índices, use o caminho completo: `docTypeFieldsData.<fieldName>`. |
| `np` | noPagination | `number` | — | Se `1`, desabilita paginação e retorna os itens diretamente (sem metadados de paginação). |

**Exemplo — Paginação:**

```javascript
const params = {
  orgId: '5df2b09b18be0a4b3c1ea325',
  query: {
    p: 25,       // 25 resultados por página
    i: 0,        // Primeira página
    pj: ['name', 'docTypeFieldsData.cpf', 'docTypeFieldsData.valor']
  }
};
```

---

### Filtros de Área, Tipo e Box

| Alias | Nome | Tipo | Descrição |
|---|---|---|---|
| `ai` | docAreaId | `string` | ID da Área Documental (`_id`). |
| `ain` | docAreaName | `string` | Nome da Área Documental. Busca a primeira área com o nome correspondente. |
| `di` | docTypeId | `string` | ID do Tipo Documental (`_id`). |
| `din` | docTypeName | `string` | Nome do Tipo Documental. Busca o primeiro tipo com o nome correspondente. |
| `bx` | boxId | `string` | ID da Caixa (box) no `orgboxes`. |

**Exemplo — Filtrar por Área e Tipo:**

```javascript
// Por ID
const params = {
  orgId: '5df2b09b18be0a4b3c1ea325',
  query: {
    ai: '60a1b2c3d4e5f6a7b8c9d0e1',   // docArea ID
    di: '60a1b2c3d4e5f6a7b8c9d0e2'    // docType ID
  }
};

// Por Nome
const params = {
  orgId: '5df2b09b18be0a4b3c1ea325',
  query: {
    ain: 'Recursos Humanos',
    din: 'Contrato de Trabalho'
  }
};
```

---

### Categorias e Tags

| Alias | Nome | Tipo | Descrição |
|---|---|---|---|
| `ct` | categories | `string` | Lista de categorias separadas por vírgula. **Não adicionar espaços entre as vírgulas.** |
| `tg` | tags | `string` | Lista de tags separadas por vírgula. **Não adicionar espaços entre as vírgulas.** |

**Exemplo — Categorias e Tags:**

```javascript
const params = {
  orgId: '5df2b09b18be0a4b3c1ea325',
  query: {
    ct: 'financeiro,contratos,2024',     // ✅ Correto: sem espaço
    tg: 'urgente,revisão'                // ✅ Correto: sem espaço
  }
};

// ❌ ERRADO — espaços entre vírgulas!
// ct: 'financeiro, contratos, 2024'
```

---

### Índices (Campos Customizados)

O parâmetro `ix` permite buscar por campos de índice (campos customizados do tipo documental).

| Alias | Nome | Tipo | Descrição |
|---|---|---|---|
| `ix` | indexes | `array[]` | Array de arrays no formato: `['fieldName', 'value', 'operator', 'fieldType']` |

**Formato de cada índice:**

```
['nomeDocampo', 'valor', 'operador', 'tipoDoCampo']
```

| Posição | Descrição | Exemplos |
|---|---|---|
| 0 — `fieldName` | Nome do campo de índice | `'cpf'`, `'valor_total'`, `'data_emissao'` |
| 1 — `value` | Valor a ser buscado | `'123.456.789-00'`, `'1500.50'`, `'15/03/2024'` |
| 2 — `operator` | Operador da busca | `'='`, `'*'`, `'>='`, `'...'` |
| 3 — `fieldType` | Tipo do campo | `'text'`, `'number'`, `'date'`, `'currency'` |

**Formatos de valor aceitos:**

| Tipo | Formato | Exemplo |
|---|---|---|
| `string` / `text` | Texto livre | `'João Silva'` |
| `number` | Inteiro ou decimal | `'1500'`, `'1500.50'` |
| `currency` | Formato brasileiro | `'1.500,00'` |
| `date` | DD/MM/YYYY | `'15/03/2024'` |

---

### Operadores por Tipo de Campo

#### Campos de Texto (`text`, `string`)

| Operador | Nome | Descrição | Exemplo de Busca | Resultado |
|---|---|---|---|---|
| `=` | Igual | Correspondência exata (sensível a maiúsculas e acentos). | `'Analista de Sistemas'` | Apenas `Analista de Sistemas` |
| `*` | Wildcard | Adiciona `*` ao redor das palavras. Ignora acentos e maiúsculas. | `'analista'` → `*analista*` | `Analista de Sistemas`, `Operação Analista` |
| `*=` | Começa com (Prefix) | Adiciona `*` depois das palavras. Ignora acentos e maiúsculas. | `'analis'` → `analis*` | `Analista`, `Análise` |
| `*?` | Wildcard Manual | O usuário define onde colocar `*` (múltiplos chars) e `?` (1 char). | `'mont?'` | `monta`, `monte` |
| `v` | Vazio | Campo está vazio. | — | Documentos sem valor neste campo |
| `!v` | Não vazio | Campo não está vazio. | — | Documentos com valor neste campo |
| `~` | Fuzzy | Busca aproximada/tolerante a erros de digitação. | `'pofessor de musica'` | `Professor de Música`, `Professor`, etc. |

#### Campos Numéricos (`number`, `currency`)

| Operador | Nome | Descrição |
|---|---|---|
| `=` | Igual | Valor exato |
| `>` | Maior que | Valores maiores |
| `>=` | Maior ou igual | Valores maiores ou iguais |
| `<` | Menor que | Valores menores |
| `<=` | Menor ou igual | Valores menores ou iguais |
| `v` | Vazio | Campo sem valor |
| `!v` | Não vazio | Campo com valor |

#### Campos de Data (`date`, `createddate`)

| Operador | Nome | Descrição |
|---|---|---|
| `=` | Igual | Data exata |
| `>` | Maior que | Após a data |
| `>=` | Maior ou igual | A partir da data (inclusive) |
| `<` | Menor que | Antes da data |
| `<=` | Menor ou igual | Até a data (inclusive) |
| `...` | Intervalo (Range) | Entre duas datas (inclusive). O valor deve conter duas datas separadas por `...` |
| `v` | Vazio | Campo sem valor |
| `!v` | Não vazio | Campo com valor |

#### Campos de Identificação (`idcard`, `orgidcard`)

| Operador | Nome | Descrição |
|---|---|---|
| `=` | Igual | Correspondência exata |
| `*` | Wildcard | Busca com wildcard |
| `v` | Vazio | Campo sem valor |
| `!v` | Não vazio | Campo com valor |

#### Campo Box (`boxId`)

| Operador | Nome | Descrição |
|---|---|---|
| `=` | Igual | Box exato |
| `*` | Wildcard | Busca com wildcard |
| `^=` | Começa com | Box que começa com o valor |
| `v` | Vazio | Campo sem valor |
| `!v` | Não vazio | Campo com valor |

**Exemplos de Índices:**

```javascript
const params = {
  orgId: '5df2b09b18be0a4b3c1ea325',
  query: {
    ai: '60a1b2c3d4e5f6a7b8c9d0e1',
    di: '60a1b2c3d4e5f6a7b8c9d0e2',
    ix: [
      // Busca exata por CPF
      ['cpf', '123.456.789-00', '=', 'idcard'],

      // Busca por nome com wildcard
      ['nome_funcionario', 'silva', '*', 'text'],

      // Valor >= 1000
      ['valor_total', '1000', '>=', 'currency'],

      // Data de emissão entre duas datas
      ['data_emissao', '01/01/2024...31/12/2024', '...', 'date'],

      // Campo não vazio
      ['assinatura', '', '!v', 'text'],

      // Busca fuzzy (tolerante a erros)
      ['cargo', 'pofessor de musica', '~', 'text'],

      // Começa com "analis"
      ['cargo', 'analis', '*=', 'text']
    ]
  }
};
```

---

### Status do Documento

| Alias | Nome | Tipo | Descrição |
|---|---|---|---|
| `st` | status | `number` | Status atual do documento. |

**Valores possíveis:**

| Valor | Constante | Descrição |
|---|---|---|
| `1` | `CREATED` | Criado |
| `2` | `IN_REVIEW` | Aguardando aprovação |
| `3` | `APPROVED` | Aprovado |
| `4` | `REJECTED` | Rejeitado |
| `5` | `BLOCKED` | Bloqueado |
| `6` | `UNPUBLISHED` | Check-out (despublicado) |
| `7` | `CLOSED` | Fechado |

**Exemplo:**

```javascript
const params = {
  orgId: '5df2b09b18be0a4b3c1ea325',
  query: {
    st: 3   // Apenas documentos aprovados
  }
};
```

---

### Status de Armazenamento

| Alias | Nome | Tipo | Descrição |
|---|---|---|---|
| `ss` | storageStatus | `string` | Status de armazenamento físico do documento. |

**Valores possíveis:**

| Valor | Descrição |
|---|---|
| `'Criado'` | Documento criado |
| `'Em Trâmite'` | Documento em trâmite |
| `'Em Guarda'` | Documento em guarda/armazenado |
| `'No Cliente'` | Documento está com o cliente |
| `'No Cliente - Solicitado'` | Documento com o cliente, solicitação em andamento |

**Exemplo:**

```javascript
const params = {
  orgId: '5df2b09b18be0a4b3c1ea325',
  query: {
    ss: 'Em Guarda'
  }
};
```

---

### Filtros de Data

| Alias | Nome | Tipo | Formato | Descrição |
|---|---|---|---|---|
| `dt` | createdDate | `string` ou `object` | `DD/MM/YYYY` ou objeto range | Data de criação do documento. |
| `dd` | documentDate | `string` | `DD/MM/YYYY` | Data do documento. |

**Formato simples (string):**

```javascript
query: {
  dt: '15/03/2024',   // Data de criação exata
  dd: '01/01/2024'    // Data do documento exata
}
```

**Formato avançado (objeto range para `dt`):**

```javascript
query: {
  dt: {
    from: 'gte',                          // Operador início: gt, gte, lt, lte
    valueFrom: '2024-01-01T00:00:00Z',   // Data início em ISO format
    to: 'lte',                            // Operador fim: gt, gte, lt, lte
    valueTo: '2024-12-31T23:59:59Z'       // Data fim em ISO format
  }
}
```

---

### Busca Textual e Inteligente

| Alias | Nome | Tipo | Descrição |
|---|---|---|---|
| `t` | fullText | `string` | Busca texto no nome e conteúdo do documento (full-text search). |
| `is` | intelligentSearch | `object` | Lista de itens de busca para o índice NLU (busca inteligente). |

**Exemplo — Full-text search:**

```javascript
const params = {
  orgId: '5df2b09b18be0a4b3c1ea325',
  query: {
    t: 'relatório financeiro trimestral'
  }
};
```

---

### Ordenação

| Alias | Nome | Tipo | Descrição |
|---|---|---|---|
| `s` | sort | `string` | Critério de ordenação dos resultados. |

**Valores possíveis:**

| Valor | Comportamento | Descrição |
|---|---|---|
| `'RECENTS'` | `{ created: 'desc' }` | Mais recentes primeiro |
| `'OLD'` | `{ created: 'asc' }` | Mais antigos primeiro |
| `'DOCUMENT_ASC'` | `{ name: 'asc' }` | Nome do documento A → Z |
| `'DOCUMENT_DESC'` | `{ name: 'desc' }` | Nome do documento Z → A |
| `'DOCAREA'` | `{ areaId: 'asc' }` | Ordenado por Área Documental |
| `'BOX'` | `{ boxId: 'asc' }` | Ordenado por Caixa (box) |
| `'RELEVANCE'` | `'_score'` | Por relevância (score do ES) |
| `'NONE'` | `'none'` | Sem ordenação |

**Exemplo:**

```javascript
const params = {
  orgId: '5df2b09b18be0a4b3c1ea325',
  query: {
    s: 'RECENTS'   // Mais recentes primeiro
  }
};
```

---

### Outros Filtros

| Alias | Nome | Tipo | Descrição |
|---|---|---|---|
| `hi` | searchWithDocument | `string` | `'1'` = com documento digital; `'0'` = sem documento digital. |
| `ui` | userId | `string` | Filtrar documentos de um usuário específico. |
| `as` | documentSigned | `string` | Filtrar por status de assinatura digital. |

**Exemplo:**

```javascript
const params = {
  orgId: '5df2b09b18be0a4b3c1ea325',
  query: {
    hi: '1',    // Apenas documentos com arquivo digital
    ui: '5df2b09b18be0a4b3c1ea999'  // De um usuário específico
  }
};
```

---

## Exemplos Completos

### 1. Busca simples — Todos os documentos de uma área

```javascript
const result = await documents.find({
  orgId: '5df2b09b18be0a4b3c1ea325',
  query: {
    ai: '60a1b2c3d4e5f6a7b8c9d0e1',
    p: 20,
    i: 0,
    s: 'RECENTS'
  }
}, session);
```

### 2. Busca por índices — CPF e período

```javascript
const result = await documents.find({
  orgId: '5df2b09b18be0a4b3c1ea325',
  query: {
    ai: '60a1b2c3d4e5f6a7b8c9d0e1',
    di: '60a1b2c3d4e5f6a7b8c9d0e2',
    ix: [
      ['cpf', '123.456.789-00', '=', 'idcard'],
      ['data_admissao', '01/01/2023...31/12/2023', '...', 'date']
    ],
    p: 10,
    i: 0,
    s: 'RECENTS'
  }
}, session);
```

### 3. Busca por nome do tipo documental com categorias e tags

```javascript
const result = await documents.find({
  orgId: '5df2b09b18be0a4b3c1ea325',
  query: {
    ain: 'Financeiro',
    din: 'Nota Fiscal',
    ct: 'compras,2024',
    tg: 'urgente',
    st: 3,                    // Aprovados
    hi: '1',                  // Com documento digital
    p: 50,
    i: 0,
    s: 'RECENTS'
  }
}, session);
```

### 4. Busca full-text com projeção de campos

```javascript
const result = await documents.find({
  orgId: '5df2b09b18be0a4b3c1ea325',
  query: {
    t: 'contrato prestação serviços',
    pj: [
      'name',
      'created',
      'docTypeFieldsData.fornecedor',
      'docTypeFieldsData.valor_contrato',
      'docTypeFieldsData.vigencia'
    ],
    s: 'RELEVANCE',
    p: 15,
    i: 0
  }
}, session);
```

### 5. Busca avançada com join, data range e status

```javascript
const result = await documents.find({
  orgId: '5df2b09b18be0a4b3c1ea325',
  join: [
    {
      field: 'orgId',
      domain: 'organizations',
      getFunc: 'getModelData',
      attributeName: 'organization',
      fields: ['_id', 'name', 'avatar']
    }
  ],
  query: {
    ai: '60a1b2c3d4e5f6a7b8c9d0e1',
    dt: {
      from: 'gte',
      valueFrom: '2024-01-01T00:00:00Z',
      to: 'lte',
      valueTo: '2024-06-30T23:59:59Z'
    },
    st: 3,
    ss: 'Em Guarda',
    ix: [
      ['valor_total', '5000', '>=', 'currency'],
      ['departamento', 'TI', '=', 'text']
    ],
    p: 100,
    i: 0,
    s: 'RECENTS'
  }
}, session);
```

### 6. Busca fuzzy (tolerante a erros de digitação)

```javascript
const result = await documents.find({
  orgId: '5df2b09b18be0a4b3c1ea325',
  query: {
    ai: '60a1b2c3d4e5f6a7b8c9d0e1',
    ix: [
      ['cargo', 'pofessor de musica', '~', 'text']
    ],
    s: 'RELEVANCE',
    p: 10,
    i: 0
  }
}, session);
// Retorna: Professor de Música (score: 9.89), Professor (score: 2.94), etc.
```

### 7. Busca sem paginação (resultado direto)

```javascript
const result = await documents.find({
  orgId: '5df2b09b18be0a4b3c1ea325',
  query: {
    ai: '60a1b2c3d4e5f6a7b8c9d0e1',
    di: '60a1b2c3d4e5f6a7b8c9d0e2',
    np: 1,       // Sem paginação — retorna itens diretamente
    s: 'DOCUMENT_ASC'
  }
}, session);
```

### 8. Busca com contagem total completa

```javascript
const result = await documents.find({
  orgId: '5df2b09b18be0a4b3c1ea325',
  getCompleteTotal: true,   // Busca o total real (acima de 10.000)
  query: {
    ai: '60a1b2c3d4e5f6a7b8c9d0e1',
    p: 25,
    i: 0,
    s: 'RECENTS'
  }
}, session);
```

### 9. Busca com resultado bruto do Elasticsearch

```javascript
const result = await documents.find({
  orgId: '5df2b09b18be0a4b3c1ea325',
  noResultPreparation: true,   // Retorna resultado bruto do ES
  query: {
    t: 'relatório anual',
    p: 5,
    i: 0
  }
}, session);
```

### 10. Busca combinando múltiplos índices com wildcard

```javascript
const result = await documents.find({
  orgId: '5df2b09b18be0a4b3c1ea325',
  query: {
    ain: 'Recursos Humanos',
    din: 'Ficha Cadastral',
    ix: [
      ['nome', 'silva', '*', 'text'],              // Nome contém "silva"
      ['cargo', 'analis', '*=', 'text'],            // Cargo começa com "analis"
      ['salario', '3000', '>=', 'currency'],         // Salário >= 3000
      ['salario', '10000', '<=', 'currency'],        // Salário <= 10000
      ['data_admissao', '', '!v', 'date'],           // Data de admissão preenchida
      ['setor', 'tecnolog?a', '*?', 'text']          // Wildcard manual
    ],
    st: 3,
    p: 50,
    i: 0,
    s: 'DOCUMENT_ASC'
  }
}, session);
```

---

## Retorno da API

### Com paginação (padrão)

```json
{
  "total": 150,
  "perPage": 25,
  "page": 0,
  "data": [
    {
      "_id": "60a1b2c3d4e5f6a7b8c9d0e3",
      "name": "Contrato_001.pdf",
      "created": "2024-03-15T10:30:00Z",
      "status": 3,
      "areaId": "60a1b2c3d4e5f6a7b8c9d0e1",
      "docTypeId": "60a1b2c3d4e5f6a7b8c9d0e2",
      "docTypeFieldsData": {
        "cpf": "123.456.789-00",
        "nome_funcionario": "João da Silva",
        "valor_total": 1500.00
      }
    }
  ]
}
```

### Sem paginação (`np: 1`)

```json
[
  {
    "_id": "60a1b2c3d4e5f6a7b8c9d0e3",
    "name": "Contrato_001.pdf",
    "docTypeFieldsData": { ... }
  },
  {
    "_id": "60a1b2c3d4e5f6a7b8c9d0e4",
    "name": "Contrato_002.pdf",
    "docTypeFieldsData": { ... }
  }
]
```

---

## Referência Rápida de Aliases

| Alias | Nome Completo | Tipo |
|---|---|---|
| `p` | perPage | `number` |
| `i` | page | `number` |
| `pj` | project | `string[]` |
| `ai` | docAreaId | `string` |
| `ain` | docAreaName | `string` |
| `di` | docTypeId | `string` |
| `din` | docTypeName | `string` |
| `bx` | boxId | `string` |
| `ct` | categories | `string` |
| `tg` | tags | `string` |
| `ix` | indexes | `array[]` |
| `st` | status | `number` |
| `ss` | storageStatus | `string` |
| `hi` | searchWithDocument | `string` |
| `ui` | userId | `string` |
| `dt` | createdDate | `string\|object` |
| `dd` | documentDate | `string` |
| `as` | documentSigned | `string` |
| `t` | fullText | `string` |
| `is` | intelligentSearch | `object` |
| `s` | sort | `string` |
| `np` | noPagination | `number` |

---

## Referência Rápida de Operadores

| Operador | Nome | Tipos Suportados |
|---|---|---|
| `=` | Igual / Exato | Todos |
| `*` | Wildcard | `text`, `string`, `idcard`, `orgidcard`, `boxId` |
| `*=` | Começa com (Prefix) | `text`, `string` |
| `*?` | Wildcard Manual | `text`, `string` |
| `~` | Fuzzy | `text`, `string` |
| `>` | Maior que | `number`, `currency`, `date`, `createddate` |
| `>=` | Maior ou igual | `number`, `currency`, `date`, `createddate` |
| `<` | Menor que | `number`, `currency`, `date`, `createddate` |
| `<=` | Menor ou igual | `number`, `currency`, `date`, `createddate` |
| `...` | Intervalo (Range) | `date`, `createddate` |
| `^=` | Começa com | `boxId` |
| `v` | Vazio | Todos |
| `!v` | Não vazio | Todos |