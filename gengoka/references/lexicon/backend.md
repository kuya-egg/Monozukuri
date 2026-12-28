# Lexicon: backend, APIs, and data

Seed vocabulary.

## Talking between systems

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| other apps ask mine for data | API; REST, GraphQL, or RPC as the style | |
| tell my server when something happens there | webhook | they call you; polling is you asking |
| updates appear by themselves | real-time updates: WebSocket, server-sent events | SSE is one-way, server to client |
| clicking twice must not charge twice | idempotency, idempotency key | |
| give me the list in pages | pagination; cursor or offset | cursor stays stable while data changes |
| limit how often they can call | rate limiting, throttling | |
| change the API without breaking apps | backward compatibility, versioning | |
| agree on the shape of the data | schema, contract | |

## Work in the background

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| do it later, don't make them wait | background job, message queue | |
| one event, many listeners | publish-subscribe (pub/sub) | a queue gives each message to one worker |
| failed jobs go somewhere to check | dead-letter queue | |
| runs every night | scheduled job, cron | |
| too much coming in, slow the sender | backpressure | |
| many steps, undo if one fails | saga, compensating transaction | |
| save and send, never only one | transactional outbox | |

## Data

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| all of it saves or none does | transaction, atomicity | |
| two people edited at once | race condition, optimistic locking | |
| search is slow on a big table | database index | speeds reads, costs writes |
| one query per row, hundreds of queries | N+1 query problem | |
| keep a quick copy | cache | invalidation is the hard part |
| everyone refreshes at once when it expires | cache stampede | |
| saved, but others see it a bit later | eventual consistency | |
| copy of the database for reading | read replica | may lag behind |
| split the data over many databases | sharding | partitioning can stay in one database |
| change the tables safely | schema migration, expand and contract | |
| deleted, but can come back | soft delete | |
| keep every change, not just the latest | audit log, event sourcing | event sourcing makes the events the source of truth |
| each customer sees only their own | multi-tenancy, row-level security | |
| find by meaning, not exact words | semantic search, vector search | full-text search matches words |
| typo still finds it | fuzzy search | |

## Structure and identity

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| one app, tidy inside | modular monolith | usually the right start |
| many small services | microservices | adds network and operating cost |
| who are you, what may you do | authentication, authorization | two different checks |
| log in with Google | OAuth 2.0, OpenID Connect | |
| admins, editors, viewers | role-based access control (RBAC) | |
| can edit it because they own it | attribute- or relationship-based access control | |
| login without passwords | passkeys, magic link | |
