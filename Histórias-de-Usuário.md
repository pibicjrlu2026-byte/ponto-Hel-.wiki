Histórias de usuário de cada etapa do Ponto Helô ([#53](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/53)). Formato: *Como … quero … para …*, seguido dos critérios de aceite. ✅ = já existe no app Android; ⏳ = planejado.

**Personas:** **Usuária** (mulher cis ou trans que busca segurança), **Estabelecimento** (empresa parceira que vira ponto de acolhimento), **Atendente** (funcionária do ponto), **Contato de confiança**, **Admin** (equipe do projeto que aprova pontos).

## 1. Cadastro

**1.1 Usuária cria conta** — Como usuária, quero criar uma conta rápida para poder pedir ajuda aos meus contatos e ao ponto mais próximo.
- ✅ Nome, CPF e senha (mínimo 8 caracteres, letras e números); o CPF não é guardado (só um resumo SHA-256).
- ✅ Aceite do termo de privacidade obrigatório, com versão e data gravadas (LGPD).
- ⏳ E-mail para recuperação e verificação de identidade por biometria facial ([#55](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/55)).

**1.2 Estabelecimento se cadastra** — Como estabelecimento, quero cadastrar minha unidade para aparecer no mapa como ponto de acolhimento.
- ✅ Conta do tipo estabelecimento, CNPJ válido (privado), nome, atividade, endereço, telefone, horário e posição no mapa.
- ✅ O ponto só aparece no mapa depois da aprovação de um admin **e** da formação básica concluída (2.3).

**1.3 Contato de confiança aceita convite** — Como pessoa de confiança, quero aceitar o convite de uma amiga para receber os alertas dela.
- ✅ Código de 8 caracteres válido por 48 horas; só a dona do convite e o contato veem o vínculo; qualquer um dos dois desfaz.

## 2. Autenticação e preparo

**2.1 Entrar uma vez** — Como usuária, quero não precisar digitar a senha toda hora, para agir rápido numa emergência.
- ✅ A sessão fica salva no armazenamento seguro do aparelho; o login só é pedido de novo após sair.
- ⏳ Entrar com biometria ao abrir o app ([#55](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/55)).

**2.2 Usar sem conta** — Como qualquer pessoa, quero ver o ponto mais próximo sem me cadastrar.
- ✅ Mapa, ponto mais próximo, rota a pé e botão 190 funcionam sem login. Só aparecem pontos aprovados e com a formação em dia.

**2.3 Formação básica (estabelecimento)** — Como estabelecimento, quero concluir o protocolo de acolhimento para meu ponto aparecer no mapa e receber bem quem chega.
- ✅ Em "Meu estabelecimento", um aviso mostra que o ponto não aparece no mapa até a formação ser concluída.
- ✅ Cinco módulos curtos com texto e perguntas de múltipla escolha. A nota é calculada no servidor, e o app nunca recebe o gabarito. Aprovação com 80%; é possível tentar de novo.
- ✅ Ao passar, o ponto entra no mapa com o selo **"formação em dia"**, visível para a usuária.
- ✅ Quando a equipe publica uma versão nova do protocolo, o estabelecimento recebe uma notificação e um prazo (30 dias na v1). Até o prazo o ponto continua no mapa com "atualização pendente"; depois sai até refazer a formação.
- ✅ Tudo fica registrado sem poder ser alterado: cadastro, início, módulos, aprovação ou reprovação, nova versão, notificação e vencimento, com data, versão, nota e versão do app (`points/{uid}/trainingEvents` no Firestore e `app.training_events` no PostgreSQL).
- ⏳ Conteúdo da v1 validado pelas especialistas do projeto (hoje marcado como provisório no app).
- Telas: [README › Histórias de usuário em telas](https://github.com/pibicjrlu2026-byte/ponto-Hel-#histórias-de-usuário-em-telas).

## 3. Disfarce

**3.1 Criar o código** — Como usuária, quero que o app pareça uma calculadora para ninguém saber que eu o uso.
- ✅ No primeiro acesso, crio o código na própria calculadora: 4 a 12 teclas, vale número repetido, sequência e conta (ex.: `12+12`).
- ✅ Repito o código para confirmar e vejo como digitá-lo antes de salvar.
- ✅ O código não é guardado em claro (hash com sal no armazenamento seguro) e não existe código mestre.

**3.2 Abrir o app** — Como usuária, quero abrir o app digitando o código e "=".
- ✅ A conta aparece normalmente (12+12 = 24) e o app abre; errar não mostra nada diferente.
- ✅ Depois de 5 erros, espera crescente (30 s, 60 s…).
- ✅ Ao sair do app ou ir para segundo plano, ele volta a ser calculadora.

**3.3 Trocar o código** — Como usuária, quero trocar o código se alguém descobrir.
- ✅ Em Minha conta, digito o código atual e crio um novo.

## 4. Pedido de ajuda e rota

**4.1 Ir até o ponto** — Como usuária, quero ser guiada até o ponto de acolhimento mais próximo.
- ✅ "Me leve até lá" mostra a rota a pé no mapa, a próxima virada, quanto falta e avisa a chegada; recalcula se eu sair do caminho.
- ✅ Sem internet, mostra a direção em linha reta; também abre em outro app de mapas.

**4.2 Avisar quem pode ajudar** — Como usuária com conta, quero avisar o ponto e meus contatos com um toque.
- ✅ Um toque envia o alerta (sem duplicar com toques repetidos) e notifica por push; minha posição é compartilhada por 30 min.
- ✅ 190 a um toque, com confirmação, mesmo sem conta.

## 5. Feedback do atendimento

**5.1 Registrar o desfecho** — Como atendente ou contato, quero registrar o que aconteceu para o projeto medir o acolhimento.
- ✅ Marco "Estou atendendo" e, ao encerrar, escolho o desfecho (acolhida, polícia, saúde, família, sem contato, outro) e posso deixar uma observação.
- ✅ Depois de encerrado, o registro não muda.

**5.2 Avaliar o ponto** — Como usuária, quero dizer como fui recebida para melhorar a rede.
- ✅ Nota de 1 a 5 e comentário; a avaliação não é pública (só eu, o ponto e os admins veem).
- ✅ Mantida: é a única avaliação do app, de ponto de apoio ([#56](https://github.com/pibicjrlu2026-byte/ponto-Hel-/issues/56)).

Ver também: [[Banco de Dados]], [[Especificações Técnicas]].
