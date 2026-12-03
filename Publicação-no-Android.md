O que é preciso para o Ponto Helô chegar à Google Play. Trabalho acompanhado nas issues [#79](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/79) (build e publicação, **prioridade alta**) e [#80](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/80) (mapa).

**Atualizado em:** 03/12/2026. Preços e cotas mudam; confira os links oficiais antes de decidir.

## Decisões

| Tema | Escolha |
|---|---|
| Framework | React Native + Expo, TypeScript strict |
| Navegação | Expo Router |
| Visual | NativeWind |
| Mapa | `react-native-maps` com **Google Maps** |
| Rota até o ponto | Abrir a navegação do app Google Maps (sem custo) |
| Ponto mais próximo | Cálculo no Supabase com PostGIS |
| Localização | `expo-location` + `expo-task-manager` |
| Login e dados | Supabase (Auth, Postgres, Edge Functions) |
| Notificações | `expo-notifications` + Firebase Cloud Messaging |
| Biometria | `expo-local-authentication` |
| Segredos no aparelho | `expo-secure-store` |
| Cache e offline | TanStack Query com persistência |
| Erros em produção | Sentry |
| Build e publicação | EAS Build, EAS Submit, EAS Update |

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
- Chave restrita ao pacote do app e às SHA-1 de assinatura, guardada nos segredos do EAS.

## Google Play

1. Conta de desenvolvedor: taxa única de US$ 25. Conta de organização (em nome da instituição) dispensa o teste fechado, mas exige D-U-N-S.
2. Conta pessoal criada após 13/11/2023: teste fechado com **12 ou mais testadoras por 14 dias seguidos** antes da produção.
3. Política de privacidade publicada, Segurança dos Dados e classificação indicativa.
4. Localização em segundo plano exige declaração e vídeo.
5. SMS sai do servidor, nunca do celular (a permissão de SMS é restrita).
6. Modo disfarce explicado nas notas para o revisor; a página da loja descreve a função real.
7. Testar num Android de entrada (8 ou 9).

## Custo mínimo

US$ 25 da conta Google Play. Expo, Supabase, Firebase Cloud Messaging, Sentry e a exibição do Google Maps cabem nos planos gratuitos.

## Fontes

- [Preços da Expo](https://expo.dev/pricing)
- [Preços do Google Maps Platform](https://mapsplatform.google.com/pricing)
- [Requisitos de teste para contas pessoais novas (Play Console)](https://support.google.com/googleplay/android-developer/answer/14151465?hl=pt-BR)

Visão técnica geral: [[Especificações Técnicas]]. Provedores: [[Estudo de Viabilidade de Infraestrutura]].
