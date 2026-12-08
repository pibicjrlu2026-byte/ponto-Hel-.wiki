O que é preciso para o Ponto Helô chegar à Google Play. Trabalho acompanhado nas issues [#79](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/79) (build e publicação, **prioridade alta**) e [#80](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/80) (mapa).

**Atualizado em:** 07/12/2026. Preços e cotas mudam; confira os links oficiais antes de decidir.

**APK de teste:** https://github.com/pibicjrlu2026-byte/ponto-Hel-/releases/download/apk-latest/ponto-helo.apk (gerado pelo [workflow](https://github.com/pibicjrlu2026-byte/ponto-Hel-/actions/workflows/ci.yml) a cada push na `main`; uma tag `v*` gera uma versão numerada). Chaves: [[Chaves e Configuração]].

## Decisões

| Tema | Escolha (em uso) |
|---|---|
| Framework | React Native + Expo (SDK 58), TypeScript strict |
| Navegação | Expo Router |
| Mapa | Google Maps (`react-native-maps`) quando o build tem `GOOGLE_MAPS_ANDROID_KEY`; senão MapLibre + OpenStreetMap |
| Rota até o ponto | Linha no mapa + abrir a navegação do app de mapas (sem custo) |
| Ponto mais próximo | Calculado na API (`GET /api/points?lat=&lng=`) e no app como reserva |
| Localização | `expo-location`, em lotes a cada 25 m durante o alerta |
| Login e dados | Firebase Auth (CPF + senha) e Cloud Firestore ([[Banco de Dados]]) |
| Servidor | Vercel Functions ([`backend/`](https://github.com/pibicjrlu2026-byte/ponto-Hel-/tree/main/backend)) |
| Notificações | `expo-notifications` + Firebase Cloud Messaging, enviadas pela API |
| Segredos no aparelho | `expo-secure-store` |
| Build e publicação | GitHub Actions (`expo prebuild` + Gradle), APK nas Releases. EAS fica para a loja |

## EAS Build no plano gratuito

| Item | Plano Free |
|---|---|
| Builds Android | 15 por mês, mais 15 de iOS à parte |
| Cota esgotada | Volta no dia 1º do mês seguinte, sem cobrança extra |
| Fila | Baixa prioridade; pode passar de 1 hora no pico |
| Tempo máximo | 45 minutos por build |

**Regras para não estourar a cota:**
1. Um development build no início; no dia a dia, `npx expo start` mostra as mudanças sem novo build.
2. Build novo só quando muda algo nativo: biblioteca nativa, permissão, ícone, chave, versão do Expo.
3. Correções de JavaScript por EAS Update.
4. Sem cota: `eas build --local` ou Android Studio, de graça, no computador da equipe.
5. Uma pessoa responsável pelos builds de produção.

Perfis: `development` (apk para a equipe), `preview` (apk para testes sem loja) e `production` (aab para a loja). Detalhes e `eas.json` na [#79](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/79).

## Google Maps

- Exibir o mapa no Android (Maps SDK for Android) é gratuito, sem limite de carregamentos.
- Rotas desenhadas dentro do app (Routes API) têm cota gratuita mensal; acima dela há cobrança. Por isso a rota abre no app Google Maps.
- O Google Cloud pede conta de faturamento com cartão mesmo no uso gratuito. Configurar alerta de orçamento e limite diário de cota.
- Chave restrita ao pacote do app e às SHA-1 de assinatura, guardada no secret `GOOGLE_MAPS_ANDROID_KEY` do GitHub. Passo a passo em [[Chaves e Configuração]].
- Sem a chave, o APK sai com OpenStreetMap e funciona igual.

## Google Play

1. Conta de desenvolvedor: taxa única de US$ 25. Conta de organização (em nome da instituição) dispensa o teste fechado, mas exige D-U-N-S.
2. Conta pessoal criada após 13/11/2023: teste fechado com **12 ou mais testadoras por 14 dias seguidos** antes da produção.
3. Política de privacidade publicada, Segurança dos Dados e classificação indicativa.
4. Localização em segundo plano exige declaração e vídeo.
5. SMS sai do servidor, nunca do celular (a permissão de SMS é restrita).
6. Modo disfarce explicado nas notas para o revisor; a página da loja descreve a função real.
7. Testar num Android de entrada (8 ou 9).

## Combos para lançar o app

Valores em dólar, levantados em 03/12/2026. Preços e cotas mudam: confira as páginas oficiais antes de pagar qualquer coisa.

### Quanto custa e quanto dura cada peça

| Peça | Grátis | Quanto dura o grátis | Pago (quando precisar) |
|---|---|---|---|
| **Google Play** | Não existe | — | US$ 25, **uma vez só, vale para sempre** |
| **Samsung Galaxy Store** | Sem taxa de cadastro nem anual | Para sempre | — |
| **APK direto** (GitHub Releases ou site) | Grátis | Para sempre | — |
| **Apple App Store** (iPhone) | Isenção para instituição de ensino credenciada, ONG ou governo | Enquanto o app for gratuito e sem compras internas | US$ 99 **por ano** |
| **Expo EAS Build** | 15 builds Android + 15 iOS por mês | Sem prazo; a cota **renova todo dia 1º** | Starter US$ 19/mês |
| **Expo EAS Update** | 1.000 usuárias ativas por mês | Sem prazo; renova todo mês | Incluído no Starter (3.000) |
| **Supabase** (login + banco) | 500 MB de banco, 50 mil usuárias ativas/mês, 1 GB de arquivos, 2 projetos | Sem prazo, mas **pausa após 7 dias sem uso** (os dados ficam; é preciso reativar) | Pro US$ 25/mês, sem pausa |
| **Firebase Cloud Messaging** (notificações) | Ilimitado | Para sempre | — |
| **Google Maps** (exibir o mapa no Android) | Sem limite de carregamentos | Para sempre; exige cartão cadastrado no Google Cloud | — |
| **Google Routes API** (rota desenhada no app) | Cerca de 10 mil chamadas/mês | Renova todo mês | ~US$ 5 a cada mil chamadas extras |
| **Sentry** (erros) | 5 mil erros/mês, 1 pessoa, 30 dias de histórico | Sem prazo; renova todo mês | Team US$ 26/mês (anual) |
| **GitHub Pages** (política de privacidade) | Grátis | Para sempre | — |

### Combo 0: 100% gratuito (US$ 0)

| Peça | Escolha |
|---|---|
| Distribuição | Samsung Galaxy Store + APK direto pelo GitHub Releases |
| Build | EAS Free (15 builds/mês) + build local quando a cota acabar |
| Atualizações | EAS Update Free (até 1.000 usuárias/mês) |
| Banco e login | Supabase Free |
| Notificações | Firebase Cloud Messaging |
| Mapa | Google Maps, com a rota aberta no app Google Maps (sem Routes API) |
| Erros | Sentry Developer |
| Política de privacidade | GitHub Pages |

**Limites deste combo:**
- **Sem Google Play.** A Galaxy Store só existe em celulares Samsung, e o APK direto obriga a usuária a liberar "instalar apps desconhecidos", o que assusta e é menos seguro.
- **O Supabase pausa após 7 dias sem acesso.** Durante o teste, alguém precisa usar o app pelo menos uma vez por semana, ou um agendamento automático gratuito (GitHub Actions) faz uma consulta periódica.
- O Google Maps é grátis, mas pede um **cartão** no cadastro do Google Cloud. Para não cadastrar cartão nenhum, a troca seria MapLibre + OpenStreetMap.
- Serve bem para o **piloto com a comunidade** (até algumas centenas de usuárias, dentro da meta de 100 a 300).

### Combo 1: lançamento mínimo na Play Store (US$ 25 uma vez) — recomendado

Igual ao Combo 0, mais a conta Google Play.
- **Custo:** US$ 25 no cadastro e **US$ 0 por mês** depois.
- **Dura:** a conta vale para sempre; o resto continua no plano grátis enquanto couber nos limites.
- Conta pessoal exige teste fechado com 12 testadoras por 14 dias. Conta da instituição dispensa o teste, mas pede D-U-N-S.

### Combo 2: Android + iPhone (US$ 25 uma vez + US$ 0 ou 99 por ano)

Combo 1 mais a Apple Developer Program.
- **Com a isenção da Apple** (pedido feito pela escola ou instituição, app gratuito): US$ 25 no total.
- **Sem a isenção:** US$ 25 uma vez + US$ 99 por ano. Se a anuidade não for paga, o app sai da App Store.
- Os 15 builds iOS por mês do EAS Free já cobrem o iPhone.

### Combo 3: crescimento (cerca de US$ 70 por mês + US$ 25 uma vez)

Para quando a rede passar dos limites gratuitos.

| Peça | Custo mensal | Quando contratar |
|---|---|---|
| Supabase Pro | US$ 25 | Banco passar de 500 MB, ou o app não puder mais pausar (uso real) |
| Expo Starter | US$ 19 | Mais de 15 builds por mês ou mais de 1.000 usuárias recebendo atualizações |
| Sentry Team | US$ 26 | Mais de 5 mil erros por mês ou mais de uma pessoa acompanhando |

**Atenção:** antes de colocar o app em situações reais, o Supabase Pro é o primeiro a contratar. Um app de emergência não pode ficar pausado porque ninguém o abriu numa semana.

### Custos que não entram nos combos

- **SMS e WhatsApp Business** para alertas: pagos por mensagem enviada, conforme o provedor. Ficam para depois do piloto; no início, as notificações push (grátis) cobrem os alertas.
- **Domínio próprio** (por exemplo `.org.br`): opcional, cobrado por ano.

## Fontes

- [Expo – preços](https://expo.dev/pricing)
- [Supabase – preços](https://supabase.com/pricing)
- [Sentry – preços](https://sentry.io/pricing)
- [Google Maps Platform – preços](https://mapsplatform.google.com/pricing)
- [Play Console – requisitos de teste](https://support.google.com/googleplay/android-developer/answer/14151465?hl=pt-BR)
- [Samsung Seller Portal](https://developer.samsung.com/galaxy-store/learn-about-seller-portal.html)
- [Apple – isenção da anuidade](https://developer.apple.com/br/support/fee-waiver/)

Visão técnica geral: [[Especificações Técnicas]]. Provedores: [[Estudo de Viabilidade de Infraestrutura]].
