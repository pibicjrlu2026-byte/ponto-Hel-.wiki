> ⚠️ **Dados fictícios, publicados a pedido da equipe.** Os CPFs foram gerados aleatoriamente (só os dígitos verificadores são válidos) e as contas existem apenas no Firebase de **teste**. Antes do lançamento: apagar estas contas e o ponto de demonstração.

## Contas para entrar no app

| Perfil | Escolha no tour do 1º acesso | CPF | Senha | UID (Firebase) |
|---|---|---|---|---|
| Usuária (mulher) | "Eu, para minha segurança" | `741.244.522-76` | `CPYM9ROtsVv57a` | `gjX3lSckI0SNm0gw8eDAC9B4C7A2` |
| Estabelecimento (ponto de apoio) | "Meu estabelecimento" | `048.533.447-05` | `FxsgflbAYJJy7a` | `dz0MvZn1PKcnX971zYedK8OvM5g1` |

- **Usuária:** no primeiro uso o app pede para criar o código do disfarce (calculadora). Escolha qualquer código; ele fica só no aparelho.
- **Estabelecimento:** entra direto, sem disfarce nem código. A conta já é dona do ponto abaixo, com alertas, equipe, código de segurança e formação.
- Entrar com a conta de usuária num aparelho em modo estabelecimento troca o modo e liga o disfarce na hora.
- Para refazer o tour: menu da conta → **Refazer o tour** (só no modo estabelecimento) ou limpar os dados do app.

## Ponto de apoio de teste

| Nome | Dono | Local | Situação |
|---|---|---|---|
| Ponto de demonstração (teste) | Estabelecimento de teste | -9.5560, -35.7760 (Maceió) | Aprovado, aparece no mapa do app e no [mapa web](https://ponto-helo-api.vercel.app/) |

Documento: `points/dz0MvZn1PKcnX971zYedK8OvM5g1`. O protótipo antigo em `web/` não tinha pontos de teste cadastrados; este é o único ponto de teste.

## Administração

Ainda não há conta de admin. Para aprovar pontos, criar no console do Firestore o documento `admins/{uid}` com o campo `since` (data) para a conta que vai administrar.

## Onde mais estes dados aparecem

- *Secrets* do GitHub usados na gravação dos vídeos: `DEMO_CPF` / `DEMO_PASSWORD` (usuária) e `DEMO_PARTNER_CPF` / `DEMO_PARTNER_PASSWORD` (estabelecimento).
- [[Chaves e Configuração]]: chaves do projeto e como gerar o que falta. A chave da conta de serviço **não** é publicada.
