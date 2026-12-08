Requisitos técnicos que o Ponto Helô deve cumprir antes do uso real. Cada item aponta a issue onde o trabalho é acompanhado.

**Atualizado em:** 07/12/2026

**Legenda:** `[atual]` já existe no código; `[alvo]` ainda precisa ser feito.

## 1. Regras de produto que valem para todo o sistema

- **Consulta pública sem fricção** `[alvo]`: o mapa e a lista dos pontos credenciados abrem sem login, sem instalar o app e sem cadastro, só com dados públicos do estabelecimento ([#70](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/70)).
- **Uma ação, um registro** `[alvo]`: toques repetidos não geram alertas, cadastros ou desfechos duplicados ([#64](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/64)).
- **Permissão pedida uma vez** `[alvo]`: a localização é solicitada só quando necessária e conforme o estado real da permissão ([#71](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/71)).
- **Nada sensível sobra no aparelho** `[alvo]`: logout e modo disfarce apagam alertas, localização recente e contatos do cache ([#69](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/69)).
- **Texto de botão nunca cortado** `[alvo]`, com teste automatizado ([#72](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/72)).

## 2. Arquitetura

| | Hoje `[atual]` | Próximo passo `[alvo]` |
|---|---|---|
| Cliente | App Android em React Native + Expo, TypeScript strict ([#52](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/52)). O protótipo web antigo está em `web/` | iOS |
| Servidor | API em Vercel Functions ([`backend/`](https://github.com/pibicjrlu2026-byte/ponto-Hel-/tree/main/backend)), ID token do Firebase | Fila para reenvio de push |
| Banco | Cloud Firestore em São Paulo, regras testadas no emulador ([[Banco de Dados]]) | Backup diário |
| Notificações | Firebase Cloud Messaging, enviado pela API em segundo plano | APNs (iPhone) |
| Mapa | Google Maps com chave; OpenStreetMap (MapLibre) sem chave ([#80](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/80)) | — |
| Build e publicação | GitHub Actions gera o APK e publica nas [Releases](https://github.com/pibicjrlu2026-byte/ponto-Hel-/releases) ([#79](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/79)), detalhes em [[Publicação no Android]] | Google Play |

Chaves e onde configurar: [[Chaves e Configuração]].

A comparação de provedores está em [[Estudo de Viabilidade de Infraestrutura]].

### Contrato das rotas ([#68](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/68))

- `401` sem sessão, `403` sem permissão, `422` quando o cliente envia papel ou status, `503` com `{ "configured": false }` quando o serviço não está configurado.
- Corpo validado por esquema, lista fechada de campos e limite de 64 KB.
- A conta é sempre derivada da sessão. IDs em UUID v4. Erros em `application/problem+json` (RFC 9457).
- Alertas levam chave de idempotência, com restrição única no banco.

## 3. Segurança

- **Autenticação** ([#69](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/69)): só Supabase Auth, PKCE no app, sessão no `expo-secure-store`, biometria ou senha ao abrir, papéis vindos apenas do servidor, sem contas de demonstração.
- **Cabeçalhos HTTP** ([#67](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/67)): CSP sem `unsafe-inline` e sem `eval`, HSTS de 1 ano com `includeSubDomains`, `Permissions-Policy` liberando só geolocalização, `nosniff`, `Referrer-Policy` e `Cross-Origin-Opener-Policy`. A documentação e a configuração precisam dizer a mesma coisa.
- **Imagens** ([#74](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/74)): remoção de EXIF e GPS, validação pelo conteúdo real e armazenamento no Storage com política de acesso.
- **Varredura automática** ([#65](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/65)): OWASP ZAP Baseline no CI, reprovando alertas altos; exceções justificadas em `.zap/rules.tsv`.

Problemas de segurança já encontrados no código estão nas issues marcadas com `[Segurança]`.

## 4. Interface e acessibilidade

- WCAG 2.1 AA verificada com axe-core nos temas claro e escuro ([#73](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/73)).
- Contraste de pelo menos 4,5:1, `lang="pt-BR"`, foco visível, `Esc` fecha modais, `alt` em todas as imagens.
- Áreas de toque de 44 px ou mais, botões com altura mínima de 52 px, campos com fonte de 16 px ou mais ([#72](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/72)).
- No máximo duas escolhas por tela no primeiro acesso.
- Animações só em resposta a interação e desligadas com `prefers-reduced-motion`.

## 5. Desempenho e modo offline

- LCP abaixo de 2,5 s e CLS abaixo de 0,1 no celular, sem fontes externas, medido com Lighthouse CI ([#76](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/76)).
- Mapa e pontos funcionam sem internet depois do primeiro acesso; alertas offline entram numa fila e são reenviados quando a rede volta ([#75](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/75)).

## 6. CI e governança

- **Pipeline atual** `[atual]`: tipos, testes do app e da API, testes das regras do Firestore e **cobertura de testes** no resumo de cada execução e nos selos do README.
- **Pipeline completo** ([#66](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/66)): `tsc` em modo strict, build, testes, `npm audit`, varredura de segredos, ZAP e axe-core a cada PR; Dependabot semanal; `main` protegida.
- **Repositório** ([#78](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/78)): `SECURITY.md` com canal privado, `CODEOWNERS`, template de PR, licença, backup diário do banco, monitoramento de erros e 2FA para quem administra.
- **LGPD** ([#77](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/77)): dados em São Paulo (`sa-east-1`), exclusão de conta pela própria usuária, anonimização após 12 meses, registro da versão do consentimento e plano de resposta a incidentes conforme o art. 48.

Marco legal considerado: LGPD (Lei 13.709/2018), Marco Civil da Internet (Lei 12.965/2014) e LBI (Lei 13.146/2015). Este documento não substitui parecer jurídico.
