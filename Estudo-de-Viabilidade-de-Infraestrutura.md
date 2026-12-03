Comparação das opções de nuvem para banco de dados, login, gestão de usuários, armazenamento de arquivos e segurança do Ponto Helô, priorizando **planos gratuitos** e benefícios para escolas. Pesquisa de dezembro de 2026; confira os limites na página oficial antes de decidir.

## O que o app precisa

- **Login e gestão de usuários:** usuárias, empresas parceiras e funcionários, com verificação de e-mail e, no futuro, biometria no aparelho.
- **Banco de dados:** cadastro dos pontos com localização, alertas, desfechos de atendimento e contatos de confiança.
- **Consultas geográficas:** "qual o ponto mais próximo?" e "quais pontos estão a menos de 150 m?".
- **Tempo real e notificações:** alerta chegando ao parceiro e ao contato em segundos.
- **Armazenamento:** fotos de perfil e do selo.
- **Segurança e LGPD:** dados de localização de vítimas são sensíveis; regras de acesso no servidor e dados hospedados no Brasil.

## Comparativo

| | **Supabase** (atual) | **Firebase** (Google) | **Oracle Cloud** (Always Free) |
|---|---|---|---|
| Banco | PostgreSQL (relacional) | Firestore (NoSQL de documentos) | Autonomous Database (Oracle SQL) |
| Plano gratuito do banco | 500 MB por projeto, 2 projetos ([pricing](https://supabase.com/pricing)) | 1 GiB, 50 mil leituras e 20 mil gravações por dia ([pricing](https://firebase.google.com/pricing)) | 2 Autonomous Databases gratuitos para sempre ([docs](https://docs.oracle.com/en-us/iaas/Content/FreeTier/resourceref.htm)) |
| Login | Supabase Auth: e-mail, senha, OTP, OAuth; 50 mil usuários ativos/mês grátis | Firebase Authentication: e-mail, Google, telefone (SMS pago); 50 mil usuários ativos/mês grátis | Não tem login pronto para usuários finais do app; precisa ser construído ou integrado |
| Gestão de usuários | Painel + tabelas próprias | Console do Firebase + Admin SDK | Manual |
| Regras de segurança | Row Level Security (SQL) direto no banco | Security Rules + App Check (bloqueia acesso fora do app oficial) | Permissões do banco + código próprio |
| Consultas por distância | **PostGIS** nativo: busca por raio e mais próximo com índice | Sem geo nativo; exige geohash e filtragem no app | Oracle Spatial incluso |
| Tempo real | Realtime (já usado no app) | Listeners nativos do Firestore, com cache offline | Não tem pronto |
| Push no celular | Precisa de FCM/APNs à parte | **FCM** integrado e gratuito | Precisa de FCM/APNs à parte |
| Armazenamento de arquivos | 1 GB grátis | Cloud Storage exige o plano Blaze (com cartão) para buckets novos; confirmar condição atual | 200 GB de block volume + Object Storage gratuito |
| Funções no servidor | Edge Functions inclusas no grátis | Cloud Functions exigem o plano Blaze | Máquinas virtuais Always Free (Ampere A1 [reduzido em 2026](https://infoq.com/news/2026/07/oracle-cloud-free-tier-limits/) para 2 OCPUs e 12 GB) |
| Região no Brasil (LGPD) | São Paulo | São Paulo (`southamerica-east1`) | São Paulo e Vinhedo |
| Pegadinha do plano grátis | Projeto pausa após 1 semana sem uso | Cotas diárias; passou, para de funcionar até o dia seguinte | Recursos só na região principal da conta; não dá para "promover" para pago sem converter a conta |
| Benefício para escola | — | Créditos de US$ 300 ao ativar o Blaze | [Oracle Academy](https://academy.oracle.com/en/solutions-cloud-program.html): US$ 300 por ano para professores e estudantes |

### Firebase em detalhe

**Vantagens técnicas**
- Pacote completo num só console: Authentication, Firestore, Cloud Messaging (push), Crashlytics, Analytics, Remote Config e App Check.
- SDKs oficiais para React Native/Expo e cache offline no Firestore: o app continua funcionando sem internet e sincroniza depois.
- **App Check** reduz chamadas forjadas ao back-end, uma das falhas apontadas nas issues.
- Login com conta Google em poucos minutos e biometria do aparelho combinável com a sessão.
- Métricas de uso prontas (Analytics), úteis para medir as metas do MVP.

**Limitações para este projeto**
- Firestore não faz consulta por distância nativa; "ponto mais próximo" exige geohash.
- Funções no servidor e armazenamento de arquivos exigem cartão de crédito (Blaze), mesmo com uso baixo.
- Migrar o que já existe em PostgreSQL/Supabase significa reescrever o esquema e as regras de acesso.
- Maior dependência de um único fornecedor (lock-in).

### Oracle Cloud em detalhe

**Vantagens:** recursos gratuitos sem prazo, generosos em armazenamento e máquinas virtuais; Oracle Spatial para geolocalização; regiões no Brasil; Oracle Academy para a escola.

**Limitações:** não tem login de usuários finais, tempo real nem push prontos, então seria preciso escrever e manter um back-end inteiro. Curva de aprendizado alta para estudantes do Ensino Médio. Limites do Always Free foram reduzidos em 2026.

## Outras opções gratuitas

| Serviço | Plano grátis | Uso no projeto |
|---|---|---|
| **Firebase Cloud Messaging** | Gratuito | Push no celular, **qualquer que seja o banco escolhido** |
| **Neon** | PostgreSQL serverless gratuito | Alternativa de Postgres, mas sem login pronto |
| **Azure for Students** | US$ 100 por 12 meses, sem cartão (18+) | Só para orientadores/universitários |
| **AWS Free Tier / Nonprofit Credits** | Créditos para ONGs (até US$ 5 mil/ano) | Exige ONG parceira formal |
| **GitHub Education** | Student Developer Pack (13+) | Copilot, hospedagem e ofertas de parceiros para os estudantes |
| **Expo EAS** | 15 builds Android e 15 iOS por mês, fila de baixa prioridade | Gerar o app Android/iOS ([[Publicação no Android]]) |
| **Google Maps Platform** | Exibição do mapa no Android sem limite; rotas com cota mensal | Mapa do app; exige conta de faturamento |

## Recomendação

**Manter o Supabase como base e somar o Firebase só onde ele é mais forte:**

1. **Supabase** para banco, login e regras de segurança: já está integrado, o PostGIS resolve "ponto mais próximo" e "raio de 150 m", e Edge Functions cobrem o servidor sem cartão.
2. **Firebase Cloud Messaging** (gratuito) para notificações push no app mobile.
3. Opcionalmente, **Firebase Crashlytics/Analytics** para medir o uso nos testes com 100 a 300 usuárias.
4. **Oracle Cloud** como reserva para hospedar serviços pesados (ex.: processamento de dados do mapeamento das estudantes), aproveitando a adesão da escola ao Oracle Academy.

**Quando trocar tudo para Firebase faria sentido:** se a equipe preferir um único console Google, se offline for prioridade máxima e se for possível cadastrar um cartão para o plano Blaze (com alerta de orçamento em R$ 0).

**Cuidados em qualquer opção:** escolher a região de São Paulo, configurar alertas de orçamento, evitar que o projeto gratuito pause na véspera de testes e revisar a LGPD para dados de localização de vítimas.
