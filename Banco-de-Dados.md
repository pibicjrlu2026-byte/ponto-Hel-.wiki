Modelo de dados do app Android: **Cloud Firestore** (projeto `ponto-helo`, região São Paulo). O protótipo web antigo usava Supabase/Postgres (`web/schema.sql`); as tabelas foram trazidas para as coleções abaixo.

**Fontes no código:** [`mobile/firebase/firestore.rules`](https://github.com/pibicjrlu2026-byte/ponto-Hel-/blob/main/mobile/firebase/firestore.rules) (regras), [`mobile/src/domain/models.ts`](https://github.com/pibicjrlu2026-byte/ponto-Hel-/blob/main/mobile/src/domain/models.ts) (tipos), [`backend/src/infra/firebaseAdmin.ts`](https://github.com/pibicjrlu2026-byte/ponto-Hel-/blob/main/backend/src/infra/firebaseAdmin.ts) (o que a API grava). Testes das regras: `mobile/firebase/tests/rules.test.mjs`.

## Visão geral

```
users/{uid}                         perfil (usuária ou estabelecimento)
├── contacts/{contactUid}           contatos de confiança
├── devices/{deviceId}              tokens de push            [só API grava]
└── private/location                última localização       [só API]
invites/{code}                      convites de contato (48 h)
points/{uid}                        ponto de acolhimento (uid = dona)
└── reviews/{authorUid}             avaliações
companies/{uid}                     CNPJ (privado)
admins/{uid}                        quem aprova pontos        [só console]
alerts/{key}_{destinatário}         pedidos de ajuda
└── locations/{id}                  trajeto durante o alerta  [só API grava]
notifications/{id}                  registro de envios push   [só API]
```

Tudo é negado por padrão. "Só API" = gravado pela conta de serviço na Vercel, que ignora as regras; o app não consegue escrever ali.

## Coleções

### `users/{uid}` — perfil
| Campo | Tipo | Regra |
|---|---|---|
| `name` | texto | 1 a 80 caracteres |
| `role` | `user` \| `company` | escolhido no cadastro, nunca muda |
| `consentVersion` | texto | versão do termo aceito (hoje `2026-12`) |
| `consentAt` | data | hora do servidor no aceite |
| `createdAt` | data | hora do servidor |

Leitura e escrita só pela própria pessoa. O login é CPF + senha: o Firebase Auth guarda `<SHA-256 do CPF>@cpf.pontohelo.invalid`; o CPF não fica em lugar nenhum.

### `users/{uid}/contacts/{contactUid}` — contatos de confiança
`contactName`, `inviteCode`, `createdAt`. Criado pelo **contato** ao aceitar um convite válido. Os dois lados podem ver e desfazer.

### `users/{uid}/devices/{deviceId}` — aparelhos (push)
`platform` (`android`/`ios`), `token` (FCM), `updatedAt`. Gravado pela API em `POST /api/devices` a cada abertura do app; apagado no logout ou quando o FCM diz que o token não existe mais. A pessoa só lê os seus.

### `users/{uid}/private/location` — última localização
`lat`, `lng`, `accuracy`, `recordedAt`, `updatedAt`. Usada pela API para recusar saltos impossíveis entre lotes. Ninguém lê pelo app.

### `invites/{code}`
`fromUid`, `fromName`, `createdAt`, `expiresAt` (até 2 dias). Código de 8 caracteres sem letras ambíguas. Só leitura pelo código exato (não dá para listar).

### `points/{uid}` — ponto de acolhimento
| Campo | Tipo | Regra |
|---|---|---|
| `name` | texto | obrigatório, até 80 |
| `activity`, `address`, `phone`, `hours` | texto | opcionais (80, 160, 20, 80) |
| `lat`, `lng` | número | coordenadas válidas |
| `status` | `pending` \| `liberado` \| `bloqueado` | nasce `pending`; só admin muda |
| `createdAt` | data | hora do servidor |

Público quando `liberado`. A dona edita enquanto está pendente.

### `points/{uid}/reviews/{authorUid}` — avaliações
`rating` (inteiro 1 a 5), `comment` (até 500), `createdAt`. Uma por usuária (ID = uid de quem avalia), só de conta `user` e só em ponto aprovado. **Não são públicas:** só quem avaliou, o ponto e admins leem, para ninguém ser exposto por ter procurado um ponto.

### `companies/{uid}`
`cnpj` (14 dígitos). Só a dona e admins.

### `admins/{uid}`
`since`. Criado à mão no console. Dá poder de aprovar ou bloquear pontos.

### `alerts/{id}` — pedidos de ajuda
| Campo | Tipo | Observação |
|---|---|---|
| `fromUid`, `fromName` | | quem pediu |
| `toType` | `company` \| `contact` | |
| `toUid` | | ponto aprovado ou contato que aceitou |
| `lat`, `lng`, `locationAt` | | última posição conhecida |
| `status` | `open` → `acknowledged` → `closed` | |
| `outcomeType` | `acolhida`, `policia`, `saude`, `familia`, `sem_contato`, `outro` | obrigatório ao encerrar |
| `outcome` | texto até 500 | observação de quem atendeu |
| `closedAt` | data | hora do servidor ao encerrar |
| `createdAt` | data | |

O ID é `{chave}_{destinatário}`: repetir o pedido não duplica. Quem recebe só muda `status`, `outcome`, `outcomeType` e `closedAt`; depois de encerrado, nada muda. Ninguém apaga.

### `alerts/{id}/locations/{id}` — trajeto
`lat`, `lng`, `accuracy`, `recordedAt`, `receivedAt`. Gravado pela API (`POST /api/locations`) durante alertas abertos há menos de 2 h. Leem a remetente e quem recebeu.

### `notifications/{id}`
`alertId`, `toUid`, `sent`, `failed`, `invalidated`, `createdAt`. Auditoria dos envios de push. Só o servidor.

## Do Supabase para o Firestore

| Tabela antiga (`web/schema.sql`) | Agora |
|---|---|
| `profiles` | `users/{uid}` |
| `companies` | `points/{uid}` (público) + `companies/{uid}` (CNPJ) |
| `trusted_contacts` | `invites` + `users/{uid}/contacts` |
| `alerts` | `alerts` |
| `attendance_outcomes` | campos `outcomeType`, `outcome`, `closedAt` do alerta |
| `reviews` | `points/{uid}/reviews` |
| consentimento | `consentVersion` e `consentAt` no perfil |
| (novo) | `devices`, `private/location`, `alerts/{id}/locations`, `notifications` |

## Publicar as regras

Console do Firebase → Firestore → Regras → colar o conteúdo de `mobile/firebase/firestore.rules` → Publicar. Ou, com a Firebase CLI: `firebase deploy --only firestore:rules` dentro de `mobile/firebase`.

## Arquitetura alvo em PostgreSQL

Para escala e analytics, a arquitetura completa em PostgreSQL (PostGIS, pgvector, criptografia por envelope, RBAC com auditoria imutável, sessões com hash, "aberto agora" com feriados, particionamento hot/cold, LGPD e ETL/ELT) está em [`docs/arquitetura-dados`](https://github.com/pibicjrlu2026-byte/ponto-Hel-/tree/main/docs/arquitetura-dados): diagrama e decisões no README, DDL em `schema.sql` e consultas de referência em `queries.sql`.

Ver também: [[Chaves e Configuração]], [[Especificações Técnicas]].
