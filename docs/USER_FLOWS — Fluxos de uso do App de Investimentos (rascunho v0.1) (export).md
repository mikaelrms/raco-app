# Fluxos de uso: App de Acompanhamento de Investimentos

*Rascunho v0.1 · 14/12/2026 · Status: fluxos aprovados em 14/12/2026 · Baseado nos requisitos v0.2 e nas regras de negócio v0.1 (aprovadas)*

Este documento descreve o que o usuário faz em cada tela e como o app responde. Ele não define o visual: cores, ícones, nome e layout detalhado ficam para a fase de design, usando o HUB3 apenas como referência de organização, sem copiar.

**Legenda.** **\[Proposta\]** é uma sugestão minha de como organizar o que já foi decidido; os passos seguem os requisitos aprovados (citados entre parênteses). **\[Em aberto\]** depende de uma resposta que ainda não existe.

## 1. Estrutura de navegação **\[Decidido\]**

- Barra inferior com quatro abas: **Início**, **Carteira**, **Mercado** e **Relatórios**.
- No canto superior, um ícone de perfil leva às **Configurações** (notificações, biometria, conta).
- O botão de adicionar uma compra ou venda fica dentro da Carteira e do detalhe de cada investimento.

## 2. O que cada tela mostra **\[Decidido\]**

- **Início:** quanto o usuário tem investido hoje e o valor pago total (RF-12), o gráfico de divisão por tipo (RF-14) e a lista de favoritos com preço e variação do dia (RF-16). Com a carteira vazia, mostra uma orientação para cadastrar o primeiro investimento (RF-17).
- **Carteira:** os quatro tipos (ações, FIIs, Tesouro Direto e cripto). Cada tipo tem um gráfico e uma tabela com quantidade, valor pago, valor atual e porcentagem (RF-15). Tocar em um investimento abre o detalhe.
- **Detalhe do investimento:** quantidade, preço médio, valor pago, valor atual e porcentagem (RF-13), botão de favoritar (RF-16), histórico de compras e vendas (RF-08) e botões para registrar compra e venda (RF-05 e RF-06).
- **Mercado (versão leve):** principais índices, desempenho dos favoritos e o aviso de que as informações não são recomendação (RF-18 a RF-20).
- **Relatórios:** escolha entre semana e mês, lista de períodos e o relatório do período escolhido (RF-25 a RF-28).
- **Configurações:** horários e conteúdo das duas notificações (RF-21 a RF-23), biometria (RF-30), excluir conta (RF-03) e sair.

## 3. Fluxos principais

### F-01 · Primeiro acesso **\[Decidido\]** (RF-01, RF-17, RF-24, RF-30)

1. O usuário abre o app e escolhe criar conta.
2. Informa e-mail e senha. As regras mínimas da senha estão em aberto (seção 5).
3. O app abre o Início vazio, orientando a cadastrar o primeiro investimento.
4. O app explica para que servem as notificações e pede a permissão do Android. O usuário pode negar e ligar depois.
5. Se o celular tem biometria cadastrada, o app oferece ativar o desbloqueio. O usuário pode pular.

Situações alternativas:

- E-mail já cadastrado: o app avisa e oferece entrar ou recuperar a senha.
- Senha que não cumpre as regras: o app explica o que falta.
- Sem internet: o app avisa que precisa de conexão para criar a conta.

### F-02 · Entrar e desbloquear o app **\[Decidido\]** (RF-01, RF-30)

1. Com a biometria ativada, ao abrir o app o usuário confirma com digital ou rosto e vê o Início.
2. Se a biometria falhar ou estiver indisponível, o app pede o e-mail e a senha.
3. Sem a biometria ativada, o app pede e-mail e senha quando a sessão não estiver ativa.
4. Credenciais incorretas são recusadas com mensagem clara.

### F-03 · Recuperar a senha **\[Decidido\]** (RF-29)

1. Na tela de login, o usuário escolhe que esqueceu a senha e informa o e-mail.
2. O app responde com a mesma mensagem exista ou não uma conta com aquele e-mail.
3. Se a conta existe, chega um link ou código por e-mail, com validade limitada.
4. O usuário cria a nova senha, e a antiga deixa de valer.

### F-04 · Cadastrar um investimento e a primeira compra **\[Decidido\]** (RF-04, RF-05, RF-10)

1. Na Carteira, o usuário escolhe adicionar e seleciona o tipo (ação, FII, Tesouro Direto ou cripto).
2. Informa o código (ticker, símbolo ou nome do título).
3. O app busca o preço atual e mostra o nome do ativo para o usuário conferir.
4. O usuário informa data, quantidade, preço unitário e, se quiser, custos.
5. Ao salvar, o investimento aparece na Carteira, com valor pago, valor atual e porcentagem.

Situações alternativas:

- Código não encontrado ou sem preço automático: o app permite informar o valor atual manualmente.
- Investimento já cadastrado: o app leva ao investimento existente para registrar uma nova compra.
- Dados inválidos (quantidade ou preço zero, data futura): o app explica o problema e não salva.
- Investimento antigo, como os do pai: o usuário registra uma única compra, com data passada, a quantidade total e o preço médio da corretora.

### F-05 · Registrar uma compra ou uma venda **\[Decidido\]** (RF-05, RF-06)

1. No detalhe do investimento, o usuário escolhe compra ou venda.
2. Informa data, quantidade e preço unitário (e custos, só na compra).
3. Ao salvar, o app atualiza quantidade, preço médio, valor pago e porcentagem.

Situações alternativas:

- Venda maior que a quantidade que o usuário tinha na data: o app recusa e mostra quanto ele possuía.
- Venda que zera a posição: o investimento fica com quantidade zero, e o app pergunta se o usuário quer mantê-lo ou removê-lo da lista **\[Decidido\]**.

### F-06 · Corrigir ou apagar uma operação **\[Decidido\]** (RF-07, RF-08)

1. No histórico do investimento, o usuário toca em uma operação.
2. Edita os dados ou escolhe excluir (a exclusão pede confirmação).
3. O app recalcula tudo.
4. Se a mudança deixaria a quantidade negativa em alguma data, o app recusa e explica.

### F-07 · Abrir o app e ver como está a carteira **\[Decidido\]** (RF-10, RF-12 a RF-14)

1. O usuário abre o app (e confirma a biometria, se ativada).
2. O app mostra os dados guardados e atualiza os preços em seguida.
3. O Início mostra o valor atual total, o valor pago total, a divisão por tipo e os favoritos.
4. O usuário pode puxar a tela para atualizar os preços de novo.

Situações alternativas:

- Sem internet ou fonte fora do ar: o app mostra os últimos preços conhecidos, com aviso de data e hora (RNF-06).

### F-08 · Favoritar um investimento **\[Decidido\]** (RF-16)

1. No detalhe do investimento (ou na lista), o usuário toca na estrela.
2. O investimento aparece nos favoritos do Início e do Mercado e passa a entrar nas notificações.
3. Tocar de novo desmarca.

### F-09 · Configurar as notificações **\[Decidido\]** (RF-21 a RF-24)

1. Em Configurações, o usuário abre as notificações.
2. Para cada uma das duas, escolhe o horário (padrão 09:00 e 18:30) e liga ou desliga os itens: preço e variação dos favoritos, e variação do valor total no dia.
3. Se todos os itens de uma notificação estiverem desligados, o app avisa que ela não será enviada.
4. Se a permissão do Android estiver negada, o app orienta o usuário a ativá-la.

### F-10 · Receber uma notificação **\[Decidido\]** (RF-21, RF-23, RN-05)

1. No horário escolhido, o app atualiza os preços e monta a notificação com os itens ligados.
2. A variação do dia é mostrada em porcentagem.
3. Ao tocar na notificação, o usuário abre o Início.

Situação alternativa:

- Sem preços novos no horário: **\[Decidido\]** a notificação é enviada com os últimos preços conhecidos e com o aviso de data e hora da atualização, para o usuário saber que os dados estão desatualizados.

### F-11 · Gerar um relatório **\[Decidido\]** (RF-25 a RF-28, RN-06 a RN-09)

1. Na aba Relatórios, o usuário escolhe semana ou mês.
2. O app lista só os períodos com dados (12 semanas e 24 meses, mais o período atual).
3. O usuário escolhe um período e o app gera o relatório: posição atual, divisão por tipo, maiores altas e baixas, evolução do valor total e movimentações do período.
4. Nenhum relatório é gerado sem o usuário pedir.

Situação alternativa:

- Período sem dados suficientes: o app mostra um aviso, e não números inventados.

### F-12 · Ver o Mercado **\[Decidido\]** (RF-18 a RF-20)

1. O usuário abre a aba Mercado.
2. Vê os principais índices e o desempenho dos favoritos, com o aviso de que são informações, não recomendações.
3. Se a fonte de preços não oferecer índices, a tela mostra só os favoritos até a decisão técnica sobre a fonte.

### F-13 · Excluir a conta **\[Decidido\]** (RF-03)

1. Em Configurações, o usuário escolhe excluir a conta.
2. O app explica que os dados serão apagados e pede confirmação (e a senha ou a biometria).
3. Depois da exclusão, o login deixa de funcionar e o app volta à tela inicial.

## 4. Estados que precisam de mensagem clara **\[Decidido\]**

- Carteira vazia (RF-17).
- Preço desatualizado, com data e hora da última atualização (RF-10).
- Sem internet (RNF-06).
- Período de relatório sem dados (RF-27).
- Permissão de notificações negada (RF-24).
- Biometria indisponível no celular (RF-30).

## 5. Pontos em aberto

- Regras mínimas da senha e validade do link de redefinição (F-01 e F-03).
- Resolvido em 14/12/2026: a notificação é enviada com aviso de desatualizado quando não há preços novos (F-10).
- Visual do app (nome, cores, ícones e layout detalhado): fase de design, com o HUB3 como referência de organização.

## 6. Próximos passos

1. Você revisa os fluxos e aprova, muda ou recusa cada **\[Proposta\]**.
2. Eu escrevo a estratégia de testes, com os cenários críticos e os critérios de qualidade.
3. Com tudo aprovado, começa a fase técnica: fonte de preços, arquitetura e plano de implementação.
4. Nenhuma implementação começa antes da sua aprovação.

**Aprovação do usuário:** aprovado por você em 14/12/2026. O visual do app e as regras da senha ficam para as próximas fases.
