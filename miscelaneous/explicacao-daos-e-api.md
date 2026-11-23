# Explicação técnica das DAOs e da API (material de apresentação)

Escrito em: 22/11/2026

## Modificação
Criada a pasta `miscelaneous/explicacao/` com dois documentos, sem alteração de código:
- `explicacao/01-daos.md`: camada `com.splash.web.db` (conexão, padrão transacional, modelo de dados e as 8 DAOs com suas queries, regras e concorrência).
- `explicacao/02-api.md`: API JSON `/api/v1/*` (filtro de sessão, helper `Json`, os 13 endpoints, contratos, mapa de erros e a DAO que cada rota usa).

## Por quê
O grupo precisa explicar o funcionamento interno do back-end (DAOs e API mobile) em apresentação. Os documentos foram escritos a partir da leitura direta do código-fonte e do `database/schema.sql`, e não repetem o que já está nos registros por funcionalidade: reúnem tudo em uma visão única e técnica.

## Ligação com o projeto
Complementa `openapi.yml` (contrato formal), `separacao-daos.md`/`dtos-criadas.md` (histórico da migração) e os registros `api-*`/`mobile-core-api-*`. Cada documento termina com "pontos de atenção" encontrados na leitura (ex.: `DAOServico.buscar` sem filtro `ativo`; `hora_agendamento` em `HH:mm:ss` no GET e `HH:mm` no POST), que são candidatos a ajuste futuro, mas **não** foram alterados.
