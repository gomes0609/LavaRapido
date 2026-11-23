# Explicação técnica: camada DAO (`com.splash.web.db`)

Escrito em: 22/11/2026

Documento de apoio para apresentação. Descreve como a camada de persistência funciona, DAO por DAO, com as queries reais do código. Complementa `02-api.md` (a API JSON que consome estas DAOs).

## 1. Visão geral

- Persistência com **JDBC puro** (sem ORM, sem pool): cada método abre uma conexão, executa e fecha.
- **Uma DAO por tabela principal**, só SQL + mapeamento de `ResultSet`. Regras de negócio simples (validações, transições de status) ficam na DAO apenas quando precisam rodar **dentro da mesma transação** do SQL.
- Métodos são de instância: `new DAOCliente().getusuario(id)`.
- Listagens devolvem **DTOs** (`model.dto.*View`, imutáveis, com getters JavaBean para o EL dos JSPs). Escritas recebem parâmetros primitivos ou o modelo (`Cliente`), nunca um DTO.
- Todas as queries usam `PreparedStatement` com `?` (sem concatenação de valor do usuário), o que evita SQL injection. A única concatenação é de **nomes de coluna fixos** em `DAOCliente.updateUsuarios` e `DAOColaborador.atualizar` (UPDATE parcial).

```
Servlet / ApiServlet ──► DAOx ──► DatabaseConnection.getConnection() ──► MySQL (lava_rapido)
                           │
                           └─► model.dto.*View / model.Cliente
```

## 2. Conexão: `DatabaseConnection`

| Aspecto | Funcionamento |
|---|---|
| Driver | `Class.forName("com.mysql.cj.jdbc.Driver")` explícito: sob Tomcat o `DriverManager` não enxerga drivers de `WEB-INF/lib` sozinho. Falha vira `SQLException("Driver MySQL não encontrado...")`. |
| Obtenção | `DriverManager.getConnection(url, user, pass)`. Sem pool: uma conexão nova por chamada de DAO. |
| Configuração | `dotenv-java` lê o `.env`; `System.getenv` tem prioridade sobre o arquivo. Pasta do `.env`: `-Ddotenv.dir` → `DOTENV_DIR` → diretório de trabalho da JVM (`./`). |
| Ambiente | `ENV_DEV` = `LOCAL` \| `PROD` (padrão `LOCAL`) escolhe o prefixo. São exigidas `<PREFIXO>_DB_URL`, `<PREFIXO>_USER`, `<PREFIXO>_PASS`; ausente ou vazia → `IllegalStateException` com o caminho onde o `.env` foi procurado. |
| Erros | `SQLException` é **propagada sem embrulhar**, para os servlets distinguirem `SQLIntegrityConstraintViolationException` (CPF/e-mail/placa duplicados → HTTP 409). |

Padrão em toda DAO: `try-with-resources` sobre `Connection`, `PreparedStatement` e `ResultSet`, o que garante o fechamento mesmo com exceção.

### Padrão transacional

Operações que gravam em mais de uma tabela fazem:

```java
connection.setAutoCommit(false);
try {
    ... várias statements ...
    connection.commit();
} catch (SQLException | RuntimeException e) {
    connection.rollback();
    throw e;
} finally {
    connection.setAutoCommit(true);
}
```

Usado em `DAOAgendamento.criar/cancelar/cancelarAdministrativo`, `DAOAtendimento.iniciarAtendimento/atualizar` e `DAOColaborador.remover`. Como a exceção é relançada, o servlet decide o status HTTP.

## 3. Modelo de dados (resumo de `database/schema.sql`)

```
cliente 1──N veiculo 1──N agendamento 1──N agendamento_servico N──1 servico
                              │ 1
                              ├──1 atendimento N──N colaborador   (via colaborador_atendimento)
                              └──1 pagamento
```

- `agendamento.status`: `AGENDADO | CANCELADO | CONCLUIDO`.
- `atendimento.status`: `AGUARDANDO → EM_LAVAGEM → FINALIZADO → ENTREGUE` (transições em `StatusAtendimento.podeIrPara`).
- `pagamento.status_pagamento`: `PENDENTE | PAGO | CANCELADO`; `forma_pagamento`: `DINHEIRO | PIX | CREDITO | DEBITO`. A constraint `chk_pagamento_pago` exige `data_pagamento` e `forma_pagamento` quando `PAGO`.
- `atendimento.id_agendamento` e `pagamento.id_agendamento` são `UNIQUE`: relação 1:1 com o agendamento.
- `agendamento_servico.valor_praticado` congela o preço do serviço no momento do agendamento.
- **Exclusão lógica**: `cliente`, `veiculo`, `servico` e `colaborador` têm `ativo` e `excluido_em`. Nenhum `DELETE` físico, exceto `DAOAtendimento.remover`.
- Unicidades: `cliente.cpf`, `cliente.email`, `veiculo.placa`, `colaborador.email`.

## 4. DAOs

### 4.1 `DAOCliente` (tabela `cliente`)

| Método | Query / comportamento |
|---|---|
| `getUsuarios()` | `SELECT id_cliente, nome, cpf, telefone, email FROM cliente` (inclui inativos; usado nas telas de teste). |
| `getusuario(id)` | Mesmo SELECT com `WHERE id_cliente=?`. Sem linha → `IllegalArgumentException("nenhum usuario encontrado com este ID")` (a API traduz em 404). |
| `getUsuariosComVeiculos()` | `cliente c LEFT JOIN veiculo v ON c.id_cliente=v.id_cliente AND v.ativo=TRUE WHERE c.ativo=TRUE ORDER BY c.id_cliente DESC, v.id_veiculo DESC`. O JOIN devolve uma linha por veículo; o código agrupa em um `LinkedHashMap<Integer, Cliente>` (mantém a ordem) e anexa os veículos via `cliente.carregarVeiculo(...)`. É a listagem do painel de clientes. |
| `getUsuariosVeiculo()`, `getUsuarioveiculo(id)` | Variantes antigas com `INNER`/`LEFT JOIN` sem filtro de `ativo` (telas de teste). |
| `autenticar(email, senha)` | `SELECT id_cliente, nome, email, senha_hash FROM cliente WHERE email=? AND ativo=TRUE`. E-mail normalizado (`trim().toLowerCase()`). A senha **não** é comparada no SQL: o hash BCrypt tem salt aleatório, então a conferência é `Passwords.matches(senha, hash)` em Java. Devolve `ClienteView` ou `null`. Login do site. |
| `autenticarPorCpf(cpf, senha)` | Igual, mas `WHERE cpf=? AND ativo=TRUE LIMIT 1`; o CPF é reduzido a dígitos (`replaceAll("\\D","")`). Devolve `Cliente` ou `null`. Login da API mobile. |
| `insertUsuario(Cliente)` | `INSERT INTO cliente (nome, cpf, telefone, email, senha_hash) VALUES (?,?,?,?,?)`. Único INSERT de cliente. A normalização vem dos setters do modelo (`Validacao`); a senha já deve chegar com hash (`Passwords.hash`, BCrypt custo 12). CPF/e-mail duplicado → `SQLIntegrityConstraintViolationException`. |
| `salvar(id, cliente, senhaHash)` | `id == null` → `insertUsuario`. Senão `UPDATE cliente SET nome, cpf, telefone, email [, senha_hash] WHERE id_cliente=?`; a senha só entra se `senhaHash` não for vazio. Zero linhas → `IllegalArgumentException`. Usado pelo painel. |
| `updateUsuarios(id, nome, telefone, email)` | **UPDATE dinâmico**: monta a lista de `coluna=?` só com os parâmetros não nulos/não vazios, `String.join(", ")` e `WHERE id_cliente=?`. Nenhum campo → `IllegalArgumentException`. Usado pelo `PATCH /usuarios`. |
| `remover(id)` | Soft delete: `UPDATE cliente SET ativo=FALSE, excluido_em=CURRENT_TIMESTAMP WHERE id_cliente=? AND ativo=TRUE`. Retorna `true` se 1 linha mudou. `deleteusuario` é alias legado. |

Mapeamento: `mapearCliente(rs)` usa `Cliente.carregar(...)`, que **não revalida** dados já vindos do banco.

### 4.2 `DAOVeiculo` (tabela `veiculo`)

| Método | Query / comportamento |
|---|---|
| `listarPorCliente(idCliente)` | `SELECT id_veiculo, placa, marca, modelo, cor FROM veiculo WHERE id_cliente=? AND ativo=TRUE ORDER BY placa` → `List<VeiculoView>`. |
| `inserir(idCliente, placa, marca, modelo, cor)` | Valida/normaliza a placa **antes** de abrir conexão (`Validacao.placa`: maiúsculas, sem hífen, formato antigo ou Mercosul). Usa `INSERT ... SELECT`: `INSERT INTO veiculo (id_cliente, placa, marca, modelo, cor) SELECT id_cliente, ?, ?, ?, ? FROM cliente WHERE id_cliente=? AND ativo=TRUE`. Se o cliente não existe/está inativo, o SELECT não devolve linhas e `executeUpdate() != 1` → `IllegalArgumentException`. Devolve o id via `RETURN_GENERATED_KEYS`. Placa repetida → `SQLIntegrityConstraintViolationException`. |
| `atualizar(idCliente, idVeiculo, placa, marca, modelo, cor)` | `UPDATE veiculo v JOIN cliente c ON c.id_cliente=v.id_cliente SET ... WHERE v.id_veiculo=? AND v.id_cliente=? AND v.ativo=TRUE AND c.ativo=TRUE`. O `id_cliente` no WHERE garante **posse**: um cliente não altera veículo alheio. Retorna `boolean`. A DAO **não** valida a placa aqui (o servlet chama `Validacao.placa` antes). |
| `remover(idCliente, idVeiculo)` | Soft delete com o mesmo filtro de posse. Ids `<= 0` → `IllegalArgumentException`. |

### 4.3 `DAOServico` (tabela `servico`)

| Método | Query / comportamento |
|---|---|
| `listar()` | `SELECT id_servico, nome, descricao, preco FROM servico WHERE ativo=TRUE ORDER BY id_servico DESC` → `List<ServicoView>`. |
| `buscar(id)` | `SELECT ... WHERE id_servico=?` (**não filtra `ativo`**). Sem linha → `IllegalArgumentException`. |
| `salvar(id, nome, descricao, preco)` | `id == null` → `INSERT INTO servico (nome, descricao, preco)`; senão `UPDATE servico SET nome, descricao, preco WHERE id_servico=?`. Descrição em branco vira `NULL`. `preco` é `BigDecimal` (nunca `double`); a tabela tem `CHECK (preco >= 0)`. |
| `remover(id)` | Soft delete (`ativo=FALSE`, `excluido_em`). Mantém o histórico: `agendamento_servico` referencia o serviço com `ON DELETE RESTRICT`. |

### 4.4 `DAOAgendamento` (tabela `agendamento`; a mais complexa)

**Listagens**

- `listarTodos()` (painel): `agendamento a JOIN veiculo v JOIN cliente c LEFT JOIN (subquery ags) LEFT JOIN pagamento p ORDER BY a.id_agendamento DESC`. A subquery agrega por agendamento `SUM(valor_praticado) AS total` e `GROUP_CONCAT(s.nome ORDER BY s.nome SEPARATOR ', ') AS servicos`. Agregar **antes** do JOIN evita multiplicar linhas. Devolve `List<Map<String,Object>>` (chaves `id, cliente, placa, veiculo, data, horario, status, total, servicos, statusPagamento`).
- `listarAgendamentosHoje()` (painel de atendimento): filtra `a.data = ? AND a.status = 'AGENDADO'` (parâmetro = `LocalDate.now()`), junta `atendimento`, `pagamento`, `agendamento_servico` e `servico`, agrupa com `GROUP BY` em todas as colunas não agregadas e ordena por `horario, id_agendamento`.
- `listarPorCliente(idCliente)` (API): um `SELECT` com `GROUP BY a.id_agendamento` que traz, por agendamento:
  - `GROUP_CONCAT(DISTINCT s.id_servico)` → ids `"1,3,5"`, quebrados em `List<Integer>`;
  - `GROUP_CONCAT(DISTINCT CONCAT(id, ':', valor_praticado, ':', nome) SEPARATOR '\n')` → detalhe, quebrado em `split("\n")` e `split(":", 3)` (limite 3 porque o nome pode conter `:`);
  - `COALESCE(SUM(valor_praticado),0)` como total, `MAX(p.status_pagamento)`, `MAX(p.forma_pagamento)`, `MAX(at.status)`.
  - `WHERE v.id_cliente = ?` garante que só vêm agendamentos do cliente logado. Ordena por `data DESC, horario DESC`.
  - Retorna `List<AgendamentoView>`.
- `horariosOcupados(data)`: `SELECT horario FROM agendamento WHERE data=? AND status <> 'CANCELADO'`.
- `horariosLivres(data)`: `GradeHorarios.todos()` (06:00–17:30, passo de 30 min, 24 slots) menos os ocupados. Data passada → lista vazia; hoje → remove horários que já passaram.

**`criar(...)`: transação em 8 passos**

Assinatura completa: `criar(idCliente, idVeiculo, data, horario, idsServicos, criadoPorTipo, idColaboradorCriador)`. A versão de 5 parâmetros delega com `null, null` (origem não registrada).

Validações antes de abrir conexão (lançam `IllegalArgumentException`):
1. Origem coerente: `CLIENTE` não pode ter colaborador; `ATENDENTE`/`ADMINISTRADOR` exigem `idColaboradorCriador > 0`; `null` exige colaborador `null`.
2. `GradeHorarios.interpretar(horario)`: formato `HH:mm` e dentro da grade.
3. Data/hora não passada (`data < hoje` ou hoje com horário `<= agora`).
4. Serviços: lista não vazia e **sem repetição** (`LinkedHashSet`).

Dentro da transação (`autoCommit=false`):
1. **Posse do veículo**: `SELECT 1 FROM veiculo v JOIN cliente c ... WHERE v.id_veiculo=? AND v.id_cliente=? AND v.ativo=TRUE AND c.ativo=TRUE`.
2. **Trava do horário**: `SELECT 1 FROM agendamento WHERE data=? AND horario=? AND status <> 'CANCELADO' FOR UPDATE`. Se houver linha → "Horário indisponível". O `FOR UPDATE` bloqueia o intervalo, serializando duas reservas simultâneas do mesmo horário.
3. **Preço de cada serviço**: `SELECT preco FROM servico WHERE id_servico=? AND ativo=TRUE`; soma o total em `BigDecimal`.
4. `INSERT INTO agendamento (id_veiculo, data, horario, criado_por_tipo, id_colaborador_criador)`, recuperando o id com `RETURN_GENERATED_KEYS`.
5. `INSERT INTO agendamento_servico (id_agendamento, id_servico, valor_praticado)` em **batch** (`addBatch/executeBatch`), gravando o preço vigente.
6. `INSERT INTO atendimento (id_agendamento)` (status padrão `AGUARDANDO`).
7. `INSERT INTO pagamento (id_agendamento, valor)` com o total (status padrão `PENDENTE`).
8. `commit()`. Qualquer falha → `rollback()`.

Ou seja, um agendamento nasce sempre com atendimento `AGUARDANDO` e pagamento `PENDENTE`, atomicamente.

**Cancelamentos**

- `cancelar(idCliente, idAgendamento)` (cliente): `UPDATE agendamento a JOIN veiculo v ON v.id_veiculo=a.id_veiculo SET a.status='CANCELADO' WHERE a.id_agendamento=? AND v.id_cliente=? AND a.status='AGENDADO'`. Se 1 linha mudou, na mesma transação: `UPDATE pagamento SET status_pagamento='CANCELADO' WHERE id_agendamento=? AND status_pagamento='PENDENTE'`. Retorna `boolean`. Pagamento já `PAGO` **não** é estornado (fora de escopo).
- `cancelarAdministrativo(idAgendamento)` (painel): mesma ideia, mas o UPDATE exige `EXISTS` atendimento `AGUARDANDO` **e** `NOT EXISTS` pagamento `PAGO`. Não cancela o que já está em lavagem ou pago.

### 4.5 `DAOAtendimento` (tabela `atendimento`)

- `listar()`: `atendimento at JOIN agendamento a JOIN veiculo v JOIN cliente c LEFT JOIN pagamento p LEFT JOIN colaborador_atendimento ca LEFT JOIN colaborador col WHERE at.status IN ('AGUARDANDO','EM_LAVAGEM','FINALIZADO') AND a.status <> 'CANCELADO' GROUP BY at.id_atendimento ORDER BY at.id_atendimento DESC`. `GROUP_CONCAT` junta nomes e ids dos lavadores; `COALESCE(MAX(p.status_pagamento),'PENDENTE')`. `ENTREGUE` fica fora da lista.
- `iniciarAtendimento(idAtendimento, idsColaboradores, idResponsavel)`: transação.
  1. Valida ids (positivos, lista não vazia e sem repetição).
  2. `UPDATE atendimento at JOIN agendamento a SET at.status='EM_LAVAGEM', at.data_inicio=CURRENT_TIMESTAMP, at.id_colaborador_responsavel=? WHERE at.id_atendimento=? AND at.status='AGUARDANDO' AND a.status='AGENDADO' AND a.data=CURRENT_DATE() AND EXISTS (pagamento PAGO)`. Só inicia **no dia** e **com pagamento confirmado**; se nenhuma linha muda, faz `rollback` e retorna `false`.
  3. Para cada lavador: valida `colaborador` ativo com `nivel_acesso='OPERACIONAL'` e vincula com `INSERT ... SELECT ? , ? WHERE NOT EXISTS (...)` (idempotente, respeita a PK composta).
- `atualizar(idAtendimento, status, idsColaboradores, idResponsavel)`: transação.
  1. `SELECT at.status, a.status, COALESCE(p.status_pagamento,'PENDENTE') ... WHERE at.id_atendimento=? FOR UPDATE` (trava a linha).
  2. Regras em Java: agendamento cancelado ou transição inválida (`StatusAtendimento.podeIrPara`) → exceção. Manter o mesmo status é permitido (serve para trocar só os lavadores). `AGUARDANDO → EM_LAVAGEM` exige pagamento `PAGO`.
  3. `UPDATE atendimento SET status=?, data_inicio=CASE ..., data_fim=CASE ..., id_colaborador_responsavel=CASE ... WHERE id_atendimento=?`. Os `CASE` preenchem `data_inicio` ao entrar em `EM_LAVAGEM`, `data_fim` ao `FINALIZADO/ENTREGUE` e o responsável só se ainda estiver nulo.
  4. Se `FINALIZADO`/`ENTREGUE`: `UPDATE agendamento SET status='CONCLUIDO'` (subquery pelo atendimento).
  5. Vincula lavadores `OPERACIONAL` ativos ainda não vinculados.
- `remover(id)`: único `DELETE` físico (`DELETE FROM atendimento WHERE id_atendimento=?`; o vínculo cai por `ON DELETE CASCADE`).

### 4.6 `DAOPagamento` (tabela `pagamento`)

- `listar()`: `pagamento p JOIN agendamento a JOIN veiculo v JOIN cliente c ORDER BY p.id_pagamento DESC` → `List<PagamentoView>`.
- `idDoAgendamentoDoCliente(idCliente, idAgendamento)`: `SELECT p.id_pagamento FROM pagamento p JOIN agendamento a JOIN veiculo v WHERE a.id_agendamento=? AND v.id_cliente=?`. Devolve `Integer` ou `null`. Existe para a API **conferir o dono** antes de chamar `atualizar`, que só conhece o id do pagamento.
- `atualizar(idPagamento, status, forma)`:
  - Aceita só `PAGO` ou `CANCELADO`; para `PAGO` exige forma em `PIX|DINHEIRO|CREDITO|DEBITO`.
  - `UPDATE pagamento p JOIN agendamento a SET p.status_pagamento=?, p.forma_pagamento=CASE WHEN ?='PAGO' THEN ? ELSE NULL END, p.data_pagamento=CASE WHEN ?='PAGO' THEN CURRENT_TIMESTAMP ELSE NULL END WHERE p.id_pagamento=? AND p.status_pagamento='PENDENTE' AND a.status <> 'CANCELADO'`.
  - O `WHERE ... = 'PENDENTE'` é a regra central: um pagamento processado **não muda mais**. Por isso, se o atendente (site) e o cliente (app) pagarem ao mesmo tempo, o segundo recebe `IllegalArgumentException` (a API devolve 409), e a regra "lavagem só com pagamento confirmado" continua consistente.

### 4.7 `DAOColaborador` (tabela `colaborador`)

- `listar()`: `WHERE ativo=TRUE ORDER BY id_colaborador DESC` → `List<ColaboradorView>`.
- `autenticar(email, senha)`: igual ao cliente (e-mail normalizado, `ativo=TRUE`, `Passwords.matches`). O `nivel_acesso` retornado alimenta a hierarquia `ADMINISTRADOR > ATENDENTE > OPERACIONAL` em `WebSupport`.
- `inserir(...)`: `INSERT INTO colaborador (nome, cargo, nivel_acesso, email, senha_hash)`; a senha é hasheada dentro da DAO (`Passwords.hash`).
- `criarAdministradorInicial(...)`: usado por `SetupAdminServlet`. Usa um **lock nomeado do MySQL** para impedir dois "primeiros admins" simultâneos: `SELECT GET_LOCK('lava_rapido_initial_admin', 5)` → checa `existeAdministrador` na **mesma conexão** → `INSERT` com nível `ADMINISTRADOR` → `SELECT RELEASE_LOCK(...)` no `finally`. Se já existe admin → `IllegalStateException`.
- `atualizar(...)`: UPDATE dinâmico (só campos preenchidos). Valida `nivelAcesso` contra o conjunto permitido e senha com mínimo de 8 caracteres (hash antes de gravar).
- `remover(id)`: transação. `SELECT ... FOR UPDATE` sobre todos os administradores ativos (conta quantos) e sobre o colaborador-alvo; se for `ADMINISTRADOR` e o total for `<= 1` → bloqueia ("não é possível remover o último administrador ativo"). Depois soft delete.

### 4.8 `DAOHistorico` (somente leitura, consolida várias tabelas)

- `pesquisarClientes(termo)`: busca por id (se o termo for numérico) **ou** nome (`LIKE '%termo%'`, `COLLATE utf8mb4_unicode_ci`, ignora acento e caixa), `LIMIT 50`. Traz contagem de veículos e de agendamentos por subqueries correlacionadas. Termo vazio → lista vazia sem consultar o banco.
- `listarHistoricoCliente(idCliente)`: query única com `agendamento` + `veiculo` + `cliente` + `colaborador` (criador) + duas subqueries agregadas (serviços/total e nomes dos lavadores) + `atendimento` + `colaborador` (responsável) + `pagamento`, `WHERE v.id_cliente = ? ORDER BY a.id_agendamento DESC`. Em Java, monta o texto de autoria ("Cliente — Fulano", "Atendente — ...", "Não registrado") a partir de `criado_por_tipo`. Inclui clientes e veículos inativos (é auditoria).

## 5. Convenções e decisões de projeto

- **Booleano de retorno vs exceção**: `remover/cancelar/atualizar` de posse (veículo, cliente) retornam `boolean` (o servlet responde 404); violações de regra lançam `IllegalArgumentException` (servlet responde 422/409 conforme o caso); falha de infraestrutura é `SQLException` (500).
- **Posse sempre no SQL**: queries do cliente carregam `id_cliente` no `WHERE` (via JOIN com `veiculo`), de modo que id de outro cliente simplesmente "não existe".
- **Sem `DELETE` em dados de negócio**: soft delete preserva histórico e chaves estrangeiras.
- **Dinheiro**: `BigDecimal` / `DECIMAL(10,2)`, e `valor_praticado` congela o preço.
- **Concorrência**: `FOR UPDATE` (horário, atendimento, administradores), `GET_LOCK` (admin inicial) e `WHERE status='PENDENTE'` (pagamento) tornam as operações seguras sem controle de concorrência na aplicação.
- **Senhas**: BCrypt (`jbcrypt`, custo 12). Hashes `$2y$`/`$2b$` são aceitos por normalização de prefixo; hash inválido no banco resulta em "senha não confere", não em erro 500.

## 6. Pontos de atenção (observados na leitura do código)

- `DAOServico.buscar` não filtra `ativo`: devolve serviço desativado.
- `DAOVeiculo.atualizar` confia que o chamador validou a placa (a API faz; um novo chamador precisa fazer).
- `DAOCliente.getUsuarios`, `getUsuariosVeiculo` e `getUsuarioveiculo` não filtram `ativo` (são das telas de teste, sem autenticação).
- `DAOAgendamento.cancelar` não trava a linha com `FOR UPDATE`; a proteção contra corrida é o `AND status='AGENDADO'` no próprio UPDATE.
- A unicidade de horário (um agendamento por horário para **todos**) é garantida só pelo `SELECT ... FOR UPDATE`. A constraint do banco é `UNIQUE (id_veiculo, data, horario)`, que não impede dois veículos no mesmo horário.
- Não há pool de conexões: cada chamada abre uma conexão nova (aceitável para o escopo acadêmico; seria o primeiro ponto a mudar sob carga).
