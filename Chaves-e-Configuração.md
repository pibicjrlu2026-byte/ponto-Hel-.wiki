> ⚠️ **Página com dados de teste em aberto, a pedido da equipe.** Tudo aqui é do ambiente de **teste**. Antes do lançamento: trocar as senhas, apagar as contas e o ponto de demonstração, restringir a chave web e criar chaves novas onde indicado.
>
> A **chave privada da conta de serviço** do Firebase **não** está nesta página de propósito: com ela, qualquer pessoa leria e apagaria todos os dados (inclusive alertas e localização de vítimas), sem passar pelas regras. Abaixo está como gerar e onde cadastrar.

**Atualizado em:** 07/12/2026.

## Onde cada chave é usada

| Chave | Valor / onde obter | Onde cadastrar | Quem usa |
|---|---|---|---|
| `EXPO_PUBLIC_FIREBASE_API_KEY` | `AIzaSyDACrIsBTSsGaHp6eW1FtsBEVENZ3V8Esw` | GitHub secret · `mobile/.env.local` | app (vai dentro do APK) |
| `EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN` | `ponto-helo.firebaseapp.com` | GitHub secret · `.env.local` | app |
| `EXPO_PUBLIC_FIREBASE_PROJECT_ID` | `ponto-helo` | GitHub secret · `.env.local` | app |
| `EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET` | `ponto-helo.firebasestorage.app` | GitHub secret · `.env.local` | app |
| `EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID` | `478408137164` | GitHub secret · `.env.local` | app |
| `EXPO_PUBLIC_FIREBASE_APP_ID` | `1:478408137164:web:afe9ca9b90df36d8666569` | GitHub secret · `.env.local` | app |
| `EXPO_PUBLIC_API_URL` | `https://ponto-helo-api.vercel.app` | fixo no workflow · `.env.local` | app |
| `GOOGLE_SERVICES_JSON` | `google-services.json` em **base64** (ver abaixo) | GitHub secret | build do APK (push) |
| `GOOGLE_MAPS_ANDROID_KEY` | chave do Google Cloud (ver abaixo) | GitHub secret · `.env.local` | build do APK (mapa Google) |
| `FIREBASE_PROJECT_ID` | `ponto-helo` | Vercel (✅ cadastrada) | API |
| `FIREBASE_API_KEY` | a mesma chave web acima | Vercel (✅ cadastrada) | API (pontos públicos) |
| `FIREBASE_SERVICE_ACCOUNT` | JSON da conta de serviço em **base64** (ver abaixo) | Vercel (**falta**) | API (alertas, push, aparelhos, trajeto) |

Os seis valores `EXPO_PUBLIC_FIREBASE_*` identificam o projeto e não são senha: qualquer APK os contém. A proteção vem das regras do Firestore ([[Banco de Dados]]).

## Projeto Firebase

| Item | Valor |
|---|---|
| Console | https://console.firebase.google.com/project/ponto-helo |
| ID / número | `ponto-helo` / `478408137164` |
| Plano | Spark (gratuito, sem cartão) |
| Firestore | `(default)`, região `southamerica-east1` (São Paulo) |
| Authentication | E-mail/senha (o app usa CPF; ver [[Banco de Dados]]) |
| App web | `ponto-helo-mobile` (SDK JavaScript usado pelo Expo) |
| App Android | `io.github.pibicjrlu2026byte.pontohelo` (apelido `ponto-helo-android`) |
| Conta de serviço | `firebase-adminsdk-fbsvc@ponto-helo.iam.gserviceaccount.com` |

## Contas de teste

Lista completa e como usar: [[Usuários de Teste]].

CPFs gerados aleatoriamente, só com dígitos verificadores válidos.

| Conta | CPF | Senha | UID |
|---|---|---|---|
| Usuária de teste | `741.244.522-76` | `CPYM9ROtsVv57a` | `gjX3lSckI0SNm0gw8eDAC9B4C7A2` |
| Estabelecimento de teste | `048.533.447-05` | `FxsgflbAYJJy7a` | `dz0MvZn1PKcnX971zYedK8OvM5g1` |

- Ponto aprovado: `points/dz0MvZn1PKcnX971zYedK8OvM5g1`, "Ponto de demonstração (teste)", em -9.5560, -35.7760 (Maceió). **Aparece no mapa público: apagar antes do lançamento.**
- Senha esquecida: console → Authentication → Usuários → redefinir.
- Admin (aprova pontos): criar à mão o documento `admins/{uid}` com o campo `since` (data).

## Como gerar o que falta

### `FIREBASE_SERVICE_ACCOUNT` (Vercel)
1. Console do Firebase → ⚙️ Configurações do projeto → **Contas de serviço** → **Gerar nova chave privada**. Baixa um `.json`.
2. Converter para base64 numa linha: `base64 -i chave.json | tr -d '\n'` (macOS) ou `base64 -w0 chave.json` (Linux).
3. Vercel → projeto `ponto-helo-api` → Settings → Environment Variables → `FIREBASE_SERVICE_ACCOUNT` = o texto em base64, ambiente **Production**. Ou: `cd backend && npx vercel env add FIREBASE_SERVICE_ACCOUNT production`.
4. Publicar de novo: `npx vercel deploy --prod`. Conferir em https://ponto-helo-api.vercel.app/api/health: `serverFeatures` deve ser `true`.
5. Nunca versionar o `.json`. Se vazar: Google Cloud → IAM → Contas de serviço → apagar a chave e gerar outra.

### `GOOGLE_SERVICES_JSON` (GitHub, push no APK)
1. Console do Firebase → Configurações do projeto → Seus apps → app Android `io.github.pibicjrlu2026byte.pontohelo` → baixar `google-services.json`.
2. `base64 -i google-services.json | tr -d '\n'`.
3. GitHub → Settings → Secrets and variables → Actions → **New repository secret** → `GOOGLE_SERVICES_JSON`. Ou: `gh secret set GOOGLE_SERVICES_JSON < arquivo-base64.txt`.
4. Para rodar local: copiar o arquivo para `mobile/google-services.json` (já está no `.gitignore`).

### `GOOGLE_MAPS_ANDROID_KEY` (opcional, mapa Google)
Sem esta chave o app usa OpenStreetMap, que funciona igual.
1. https://console.cloud.google.com → selecionar o projeto **ponto-helo** (é o mesmo do Firebase).
2. Faturamento: o Google pede um **cartão** mesmo no uso gratuito (exibir mapa no Android não é cobrado). Criar um alerta de orçamento de US$ 1.
3. APIs e serviços → Biblioteca → ativar **Maps SDK for Android**.
4. Credenciais → Criar credenciais → Chave de API → Restringir:
   - Aplicativos Android: pacote `io.github.pibicjrlu2026byte.pontohelo` + SHA-1 do certificado.
   - SHA-1 do APK de teste (chave de debug padrão do React Native): `5E:8F:16:06:2E:A3:CD:2C:4A:0D:54:78:76:BA:A6:F3:8C:AB:F6:25`. Confirmar com `keytool -list -v -keystore mobile/android/app/debug.keystore -storepass android` depois de `npx expo prebuild`.
   - Restrição de API: só **Maps SDK for Android**.
5. Cadastrar como secret `GOOGLE_MAPS_ANDROID_KEY` no GitHub. O próximo APK já sai com o Google Maps.
6. Na Play Store a assinatura muda: acrescentar o SHA-1 da chave de upload / app signing à mesma chave.

### Restringir a chave web (pendente)
Google Cloud → Credenciais → "Browser key (auto created by Firebase)" → Restrição de API: Identity Toolkit API, Token Service API e Cloud Firestore API.

## Serviços e links

| Serviço | Link |
|---|---|
| Repositório | https://github.com/pibicjrlu2026-byte/ponto-Hel- |
| APK mais recente | https://github.com/pibicjrlu2026-byte/ponto-Hel-/releases/download/apk-latest/ponto-helo.apk |
| Releases | https://github.com/pibicjrlu2026-byte/ponto-Hel-/releases |
| Workflow (CI e APK) | https://github.com/pibicjrlu2026-byte/ponto-Hel-/actions/workflows/ci.yml |
| API | https://ponto-helo-api.vercel.app/api/health |
| Vercel | projeto `ponto-helo-api` (time `eneasdavids-projects`) |
| Firebase | https://console.firebase.google.com/project/ponto-helo |
| Google Cloud | https://console.cloud.google.com/apis/credentials?project=ponto-helo |
| Mapa sem chave | OpenFreeMap (`liberty` e `dark`), https://openfreemap.org |

Ver também: [[Banco de Dados]], [[Publicação no Android]].
