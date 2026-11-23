# Explicação técnica: API JSON mobile (`com.splash.web.api`)

Escrito em: 22/11/2026

Documento de apoio para apresentação. Descreve a API REST consumida pelo app Flutter (`app-mobile/`): arquitetura, autenticação, endpoints, contratos, códigos de erro e como cada rota chega ao banco. As queries citadas estão detalhadas em `01-daos.md`. O contrato formal está em `miscelaneous/openapi.yml`.

## 1. Visão geral

- **Servlets puros** (Jakarta Servlet 6 / Tomcat 10.1), sem framework REST. JSON com `org.json` (`JSONObject`, `JSONArray`).
- Base: `/api/v1/*`. Em Tomcat local o context path é `/SplashFast`; no Docker/Render a WAR é `ROOT.war`, então a base fica na raiz.
- **Sessão** (`HttpSession`, cookie `JSESSIONID`) em vez de token: o login cria a sessão; o cliente HTTP do app (`APIClient`) guarda o cookie e o reenvia.
- O **cliente nunca envia o próprio id**. O id vem da sessão, via filtro. Isso impede que um usuário peça dados de outro por manipulação de URL/corpo.

```
App Flutter ──HTTP/JSON──► ApiAuthFilter ──► XxxApiServlet ──► DAOx ──► MySQL
 (cookie JSESSIONID)       (401 sem sessão)   (valida, mapeia   (SQL)
                                               erros → HTTP)
```

Camadas:

| Peça | Papel |
|---|---|
| `ApiAuthFilter` (`@WebFilter("/api/v1/*")`) | Porteiro: exige sessão com `clienteId`. |
| `ApiServlet` (abstract) | Base que habilita `PATCH` (o `HttpServlet` não tem `doPatch`). |
| `Json` | Helper de resposta/leitura de corpo/erro padrão. |
| `v1/*ApiServlet` | Um servlet por recurso: traduz HTTP ⇄ DAO. |
| `api/dto/*` | Records de entrada/saída: `NovoVeiculoRequest`, `AtualizarPerfilRequest`, `ClienteResumo`. |
| `db/DAO*` | SQL e transações. |

## 2. Componentes de infraestrutura

### 2.1 `ApiAuthFilter`

1. Calcula o caminho sem o context path.
2. **Rotas públicas**: `/api/v1/auth/*` (qualquer método) e `GET /api/v1/servicos`. Passam direto.
3. Demais rotas: `request.getSession(false)` (não cria sessão para quem não logou) e lê o atributo `clienteId`. Se não for `Integer` → resposta `401 {"erro":"Faça login para continuar"}` e a cadeia **não continua**.
4. Com sessão válida: `request.setAttribute("idCliente", id)` e segue. Os servlets leem com `ApiAuthFilter.idAutenticado(request)`.

A chave `clienteId` é a **mesma** usada pelo `LoginServlet` do site, então o mesmo cliente tem a mesma noção de "logado" nos dois lados.

### 2.2 `Json`

| Método | Função |
|---|---|
| `Response_ok(resp, corpo)` | `200`, `Content-Type: application/json`, UTF-8. |
| `Response_enviar(resp, status, corpo)` | Igual, com status escolhido (ex.: `201`). |
| `erro(resp, status, msg)` | Corpo padrão `{"erro":"msg"}`. **Todo erro da API tem esse formato**; o app lê o campo `erro` (`ApiException`). |
| `lerCorpo(req)` | Lê o body inteiro e faz `new JSONObject(...)`. Corpo vazio ou inválido → `JSONException` (os servlets respondem 400). |
| `ouNulo(v)` | `null` → `JSONObject.NULL`. Necessário porque `put(chave, null)` **remove** a chave; assim o campo continua no JSON como `null`. |

### 2.3 `ApiServlet`

Sobrescreve `service(...)`: se o método for `PATCH`, chama `doPatch` (padrão: 405); senão delega ao `HttpServlet`. `ClienteApiServlet` e `VeiculoApiServlet` estendem esta classe.

### 2.4 Convenções de contrato

- **Datas**: sempre ISO `yyyy-MM-dd`. **Horas**: `HH:mm`, grade de 06:00 a 17:30 de 30 em 30 minutos (`GradeHorarios`, 24 horários).
- **Dinheiro**: `BigDecimal` serializado como número JSON com ponto decimal (independe de locale).
- Nomes de campos em `snake_case` nas respostas (`id_veiculo`, `status_pagamento`); alguns campos de **entrada** de agendamento mantêm o formato antigo (`idveiculo`, `dataAgendamento`, `horarioAgendamento`, `idservico`).
- **Mapa de erros** (padrão de todos os servlets):

| Status | Quando |
|---|---|
| 400 | Corpo vazio/JSON inválido, campo ausente/tipo errado, data malformada, id de rota inválido. |
| 401 | Sem sessão (filtro) ou credenciais inválidas no login. |
| 404 | Recurso inexistente **ou de outro cliente** (mesma resposta, não revela existência). |
| 409 | Conflito: placa duplicada (`SQLIntegrityConstraintViolationException`), pagamento já processado. |
| 422 | Regra de negócio violada (`IllegalArgumentException` da DAO/`Validacao`). |
| 500 | `SQLException`: logada com `getServletContext().log(...)`; ao cliente vai mensagem genérica "Houve um erro no acesso ao banco". |

## 3. Endpoints

Resumo:

| Método e rota | Auth | Servlet | DAO |
|---|---|---|---|
| `POST /api/v1/auth/login` | pública | `AuthApiServlet` | `DAOCliente.autenticarPorCpf` |
| `GET /api/v1/servicos` | pública | `ServicoApiServlet` | `DAOServico.listar` |
| `GET /api/v1/usuarios` | sessão | `ClienteApiServlet` | `DAOCliente.getusuario` |
| `PATCH /api/v1/usuarios` | sessão | `ClienteApiServlet` | `DAOCliente.getusuario` + `updateUsuarios` |
| `GET /api/v1/veiculos` | sessão | `VeiculoApiServlet` | `DAOVeiculo.listarPorCliente` |
| `POST /api/v1/veiculos` | sessão | `VeiculoApiServlet` | `DAOVeiculo.inserir` |
| `PATCH /api/v1/veiculos/{id}` | sessão | `VeiculoApiServlet` | `listarPorCliente` + `atualizar` |
| `DELETE /api/v1/veiculos/{id}` | sessão | `VeiculoApiServlet` | `DAOVeiculo.remover` |
| `GET /api/v1/horarios?data=` | sessão | `HorarioApiServlet` | `DAOAgendamento.horariosLivres` |
| `GET /api/v1/agendamentos` | sessão | `AgendamentoApiServlet` | `DAOAgendamento.listarPorCliente` |
| `POST /api/v1/agendamentos` | sessão | `AgendamentoApiServlet` | `DAOAgendamento.criar` |
| `POST /api/v1/agendamentos/{id}/cancelar` | sessão | `AgendamentoApiServlet` | `DAOAgendamento.cancelar` |
| `POST /api/v1/agendamentos/{id}/pagar` | sessão | `AgendamentoApiServlet` | `DAOPagamento.idDoAgendamentoDoCliente` + `atualizar` |

### 3.1 `POST /api/v1/auth/login` (`AuthApiServlet`, mapeado em `/api/v1/auth/*`)

Fluxo:
1. Só `POST` com `getPathInfo() == "/login"`; outra rota → `404`.
2. Lê `{cpf, senha}` (`getString` lança `JSONException` se faltar → 400). `cpf` em branco ou `senha` vazia → 400 "CPF e senha são obrigatórios".
3. `DAOCliente.autenticarPorCpf(cpf, senha)`: `SELECT ... WHERE cpf=? AND ativo=TRUE LIMIT 1` + `BCrypt.checkpw` em Java.
4. `null` → **401** com mensagem única "CPF ou senha inválidos" (não revela se o CPF existe).
5. Sucesso: **invalida a sessão anterior** (evita fixação de sessão), cria nova com `clienteId` e responde `200`. O Tomcat devolve `Set-Cookie: JSESSIONID=...`.

```json
// request
{ "cpf": "123.456.789-09", "senha": "minhasenha" }
// 200
{ "cliente": { "id": 7, "nome": "Maria", "cpf": "12345678909", "telefone": "11999998888", "email": "maria@x.com" } }
// 401
{ "erro": "CPF ou senha inválidos" }
```

Logout e cadastro via API estão **fora de escopo** por decisão do grupo (cadastro só no site, `/cadastro`).

### 3.2 `GET /api/v1/servicos` (`ServicoApiServlet`)

Catálogo para a tela de agendamento. Pública. `DAOServico.listar()` (`WHERE ativo=TRUE`).

```json
[ { "id_servico": 3, "nome": "Lavagem completa", "descricao": "…", "preco": 45.00 } ]
```
`descricao` pode ser `null`. Lista vazia → `[]`.

### 3.3 `GET` e `PATCH /api/v1/usuarios` (`ClienteApiServlet`)

- **GET**: `DAOCliente.getusuario(idDaSessao)` → `{id, nome, cpf, telefone, email}`. Sem cliente → 404.
- **PATCH** `{nome?, telefone?, email?}` (todos opcionais):
  1. `optString(campo, null)`: campo ausente vira `null` ("não altera").
  2. Carrega o cliente atual.
  3. Aplica os **setters do modelo** (`setNome`, `setTelefone`, `setEmail`), que validam e normalizam via `Validacao` e lançam `IllegalArgumentException` → **422**.
  4. `DAOCliente.updateUsuarios(...)` (UPDATE dinâmico) e responde com o perfil atualizado.
  - CPF e senha **não** são alteráveis por esta rota.

### 3.4 Veículos (`VeiculoApiServlet`, mapeado em `/api/v1/veiculos/*`)

- **GET** → `[{id_veiculo, placa, marca, modelo, cor}]` (só ativos do cliente, ordenados por placa). `cor` pode ser `null`.
- **POST** `{placa, marca, modelo, cor?}` → **201** com o veículo criado.
  - Monta `NovoVeiculoRequest(idDaSessao, placa, marca, modelo, cor)` (o campo `id` do record é o **dono**, não do corpo).
  - `DAOVeiculo.inserir` valida a placa e faz `INSERT ... SELECT` condicionado a cliente ativo.
  - 422 placa inválida; **409 "Placa já cadastrada"** (constraint `UNIQUE`); 400 corpo inválido.
- **PATCH `/{id}`** `{placa?, marca?, modelo?, cor?}`:
  1. Extrai o id de `getPathInfo()` (`/3` → `3`); inválido → 400.
  2. Busca o veículo na lista do próprio cliente (`listarPorCliente(...).stream().filter(...)`); ausente → **404** (inclusive se for de outro cliente).
  3. Mescla: campo ausente ou em branco mantém o valor atual; `cor` presente e vazia/`null` **apaga** a cor; a placa passa por `Validacao.placa`.
  4. `DAOVeiculo.atualizar(...)` (UPDATE com filtro de posse). 409 se a nova placa já existe.
- **DELETE `/{id}`** → soft delete (`ativo=FALSE`). 200 `{mensagem}` ou 404.

### 3.5 `GET /api/v1/horarios?data=yyyy-MM-dd` (`HorarioApiServlet`)

`LocalDate.parse` do parâmetro (ausente/ inválido → 400). `DAOAgendamento.horariosLivres(data)` → `["06:00","06:30", ...]`.
- Data passada → `[]`. Hoje → só horários futuros. Ocupado = agendamento não cancelado naquela data/hora, **de qualquer cliente**.
- O app deve consultar este endpoint antes de `POST /agendamentos`; a disponibilidade só é garantida de fato dentro da transação do POST.

### 3.6 Agendamentos (`AgendamentoApiServlet`, mapeado em `/api/v1/agendamentos/*`)

O `doPost` roteia pelo `getPathInfo()`: termina em `/cancelar` → `cancelar`; em `/pagar` → `pagar`; senão → `criar`.

**`GET`** → lista do cliente (`DAOAgendamento.listarPorCliente`), um objeto por agendamento:

```json
{
  "id_agendamento": 12, "id_veiculo": 3,
  "data_agendamento": "2026-11-25", "hora_agendamento": "09:30:00",
  "id_servico": [1, 3],
  "servicos": [ { "id_servico": 1, "nome": "Lavagem simples", "valor": 30.00 } ],
  "total_servico": 75.00,
  "status": "AGENDADO", "status_atendimento": "AGUARDANDO",
  "status_pagamento": "PENDENTE", "forma_pagamento": null
}
```
`valor` em `servicos` é o **valor praticado na época** (não o preço atual do catálogo). Campos de status podem ser `null` quando não há linha de atendimento/pagamento.

**`POST /agendamentos`** `{idveiculo, dataAgendamento, horarioAgendamento, idservico[]}`:
- Chama `DAOAgendamento.criar(idCliente, idVeiculo, data, horario, ids, "CLIENTE", null)`: origem registrada como CLIENTE, sem colaborador.
- **201** `{"mensagem":"Agendamento criado com sucesso"}`.
- 400: JSON inválido ou data fora do formato ISO. **422**: horário fora da grade, passado, **indisponível**, veículo inativo/de outro cliente, serviço inexistente ou repetido (todos `IllegalArgumentException` da DAO).
- Atomicidade e anti-corrida: ver `01-daos.md` §4.4 (`FOR UPDATE` + transação de 8 passos). A mesma chamada cria `agendamento`, `agendamento_servico`, `atendimento` (AGUARDANDO) e `pagamento` (PENDENTE).

**`POST /agendamentos/{id}/cancelar`** (sem corpo):
- Valida o path (`split("/")` deve ter 3 partes) → 400 se não.
- `DAOAgendamento.cancelar(idCliente, id)`: `true` → 200 `{mensagem}`; `false` → **404** "não encontrado ou não pode ser cancelado" (id inexistente, de outro cliente, ou fora de `AGENDADO`; resposta idêntica de propósito).
- Pagamento `PENDENTE` vira `CANCELADO` na mesma transação. Não há estorno de pagamento `PAGO`.

**`POST /agendamentos/{id}/pagar`** `{forma: "PIX"|"CREDITO"|"DEBITO"}`:
1. Valida path (400) e corpo (400).
2. `forma` fora de `{PIX, CREDITO, DEBITO}` → 422 (`DINHEIRO` é exclusivo do atendente no site).
3. `DAOPagamento.idDoAgendamentoDoCliente(idCliente, id)` confere o **dono**; `null` → 404.
4. `DAOPagamento.atualizar(idPagamento, "PAGO", forma)`. O `UPDATE ... WHERE status_pagamento='PENDENTE' AND a.status<>'CANCELADO'` faz o papel de controle de concorrência: se o atendente já registrou no site, a DAO lança `IllegalArgumentException` e a API responde **409**.
5. 200 `{mensagem, status_pagamento:"PAGO", forma_pagamento}`.

O pagamento é uma **simulação** (nenhum gateway real): marcar `PAGO` é o que libera o início da lavagem (`DAOAtendimento` exige pagamento `PAGO`).

## 4. Sequência típica do app

```
1. POST /auth/login            → cookie JSESSIONID
2. GET  /servicos              (catálogo)
3. GET  /veiculos              (escolher ou POST /veiculos)
4. GET  /horarios?data=...     (slots livres)
5. POST /agendamentos          → 201
6. POST /agendamentos/{id}/pagar → 200 (PAGO)
7. GET  /agendamentos          → acompanha status_atendimento (AGUARDANDO → EM_LAVAGEM → FINALIZADO)
```
O painel web (atendente/operacional) altera `atendimento.status`; o app só enxerga o resultado pelo `GET /agendamentos` (o app tem atualização manual e pull-to-refresh, sem push).

## 5. Segurança e decisões

- **Autorização por sessão e por SQL**: o filtro garante "quem é"; cada query de recurso do cliente inclui o `id_cliente` (direto ou via `veiculo`), logo não existe forma de ler/alterar dados alheios mesmo adivinhando ids.
- **404 uniforme** para "não existe" e "não é seu": não vaza a existência de ids.
- **Mensagem única no login** e invalidação da sessão anterior.
- **Erros de banco** nunca chegam ao app com detalhe (só no log do servidor).
- **Sem CORS, sem logout, sem cadastro, sem notificações, sem estorno**: decisões registradas de escopo.
- **Testes**: servlets testados com `MockedConstruction` das DAOs (`src/test/.../api/v1/`, base `ApiTestSupport`); `FluxoApiIntegracaoTest` usa MySQL real.

## 6. Pontos de atenção (observados na leitura do código)

- `GET /agendamentos` devolve `hora_agendamento` como o `getString("horario")` do MySQL (`HH:mm:ss`), enquanto `GET /horarios` e a entrada do POST usam `HH:mm`. O cliente precisa tratar os dois formatos.
- `ApiServlet` documenta que só `ClienteApiServlet` o estende, mas `VeiculoApiServlet` também (o comentário está desatualizado).
- `PATCH /veiculos/{id}` lê a lista de veículos e depois faz o UPDATE em duas conexões separadas; o filtro de posse do UPDATE cobre a janela entre elas.
- A sessão é a única credencial: sem HTTPS, o cookie `JSESSIONID` trafega em claro (HTTPS está listado como pendência do app).
- Não há paginação em `GET /agendamentos` nem em `GET /veiculos`.
