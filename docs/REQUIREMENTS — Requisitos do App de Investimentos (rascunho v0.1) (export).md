# Requisitos: App de Acompanhamento de Investimentos

*Rascunho v0.2 · 06/12/2026 · Status: requisitos funcionais e não funcionais aprovados em 06/12/2026; restam pontos em aberto para a fase técnica · Baseado no documento de visão v0.4 (aprovado)*

Este documento transforma o escopo aprovado em requisitos verificáveis, cada um com identificador estável e critérios de aceitação. Os identificadores nunca são reutilizados: se um requisito mudar, o texto é atualizado e a mudança é registrada. Nenhuma tecnologia foi escolhida.

**Legenda.** **\[Decidido\]** vem de uma decisão sua no documento de visão. **\[Proposta\]** é um detalhe que eu acrescentei para o requisito ficar verificável. Em 06/12/2026 você aprovou os detalhes assim marcados nos requisitos funcionais e não funcionais; a marca continua para mostrar a origem. O RN-06 foi aprovado em 10/12/2026. **\[Em aberto\]** depende de uma resposta que ainda não existe.

## 1. Convenções e termos

- **RF** é requisito funcional, **RNF** é requisito não funcional e **RN** é regra de negócio. Todos os requisitos valem para a primeira versão. O que ficou para o futuro está no documento de visão.
- **Investimento:** um ativo cadastrado pelo usuário (uma ação, um FII, um título do Tesouro Direto ou uma criptomoeda). **Operação:** uma compra ou uma venda.
- **Valor pago:** o que o usuário pagou pelo que ainda possui. **Valor atual:** quantidade multiplicada pelo preço atual.
- As regras de negócio citadas abaixo (RN-01 a RN-06) são resumidas aqui e serão detalhadas no documento de regras de negócio:
  - **RN-01:** o preço médio é atualizado a cada compra: (valor pago antes da compra + quantidade comprada × preço + custos) dividido pela nova quantidade total. Vendas não alteram o preço médio.
  - **RN-02:** depois de uma venda, o valor pago do que sobrou é a quantidade restante × preço médio.
  - **RN-03:** a porcentagem é (valor atual − valor pago) ÷ valor pago, em bruto, antes de impostos. Se o valor pago for zero, a porcentagem não é mostrada.
  - **RN-04:** o valor atual é a quantidade × o preço atual. Para o Tesouro Direto, a regra de cálculo ainda é **\[Em aberto\]**.
  - **RN-05:** a variação do valor total no dia considera só a posição que o usuário tinha antes das operações do dia; compras e vendas feitas no dia não contam como alta ou queda. Status: **\[Decidido\]**.
  - **RN-06:** semana é de segunda a domingo e mês é o mês do calendário **\[Decidido\]**.

## 2. Requisitos funcionais

### 2.1 Conta e acesso

- **RF-01 · Criar conta e entrar. \[Decidido: login com e-mail e senha\]** O usuário cria uma conta e entra com login. **O login é feito com e-mail e senha. Se o desbloqueio por biometria entrar na primeira versão, será um requisito à parte**.
  - Sem login, nenhum dado financeiro é exibido.
  - Depois de sair, os dados não ficam visíveis no aparelho.
  - Credenciais incorretas são recusadas com mensagem clara.
- **RF-02 · Dados separados por usuário. \[Decidido\]** Cada pessoa vê apenas os próprios dados. Não há contas nem informações compartilhadas.
  - Um teste com duas contas confirma que uma não enxerga os investimentos da outra.
- **RF-03 · Excluir conta e dados. \[Proposta\]** O usuário pode excluir a conta, e isso remove os dados dele.
  - A exclusão pede confirmação.
  - Depois dela, o login deixa de funcionar e os dados não existem mais.

### 2.2 Investimentos e operações

- **RF-04 · Cadastrar investimento. \[Decidido\]** O usuário cadastra um investimento escolhendo o tipo (ação, FII, Tesouro Direto ou criptomoeda) e informando o código (ticker, símbolo ou nome do título).
  - Só esses quatro tipos estão disponíveis. Imóvel físico não existe como opção.
  - O código é obrigatório.
  - O mesmo investimento não é cadastrado duas vezes na carteira do usuário **\[Proposta\]**.
- **RF-05 · Registrar compra. \[Decidido\]** O usuário informa data, quantidade e preço unitário, e opcionalmente custos (taxas pagas, padrão zero).
  - Quantidade e preço devem ser maiores que zero, e custos não podem ser negativos.
  - A data não pode ser futura **\[Proposta\]**.
  - Depois de salva, a compra aparece no histórico e atualiza quantidade, preço médio e valor pago. Para investimentos antigos, o usuário pode cadastrar uma única compra com data passada, a quantidade total e o preço médio informado pela corretora.
- **RF-06 · Registrar venda. \[Decidido\]** O usuário informa data, quantidade e preço unitário. Não há campo de custos na venda na primeira versão.
  - Não é permitido vender mais do que a quantidade possuída na data da venda **\[Proposta\]**.
  - Depois da venda, a quantidade diminui, o preço médio continua o mesmo e o valor pago do restante segue a RN-02.
- **RF-07 · Editar e excluir operação. \[Proposta\]** O usuário corrige ou apaga uma compra ou venda registrada por engano.
  - Toda alteração recalcula quantidade, preço médio, valor pago e porcentagem.
  - A exclusão pede confirmação.
  - Uma edição que deixaria a quantidade negativa em qualquer data é recusada.
  - **RF-08 · Histórico de operações. \[Proposta\]** Cada investimento mostra a lista cronológica das suas compras e vendas.
- **RF-09 · Cálculo automático de preço médio e total pago. \[Decidido\]** O app calcula esses valores com base nas operações (RN-01 e RN-02). Exemplos de teste:
  - Compras de 10 unidades a R$ 10,00 e de 5 unidades a R$ 16,00 resultam em preço médio R$ 12,00 e valor pago R$ 180,00.
  - Se depois disso houver uma venda de 6 unidades, ficam 9 unidades, preço médio R$ 12,00 e valor pago R$ 108,00.
  - Uma compra de 10 unidades a R$ 10,00 com custos de R$ 2,00 resulta em valor pago R$ 102,00 e preço médio R$ 10,20.

### 2.3 Preços e valor atual

- **RF-10 · Obter o valor atual. \[Decidido\]** O valor atual de cada investimento vem de entrada manual ou de um serviço externo, a partir do código do ativo. A fonte do serviço é **\[Em aberto\]**.
  - Para investimentos com preço automático, o app mostra o preço mais recente e a data e hora da atualização. Os preços são atualizados quando o app é aberto, quando o usuário puxa a tela para atualizar e antes de cada uma das duas notificações diárias, sem atualização contínua em segundo plano.
  - Se a fonte falhar, o app mostra o último preço conhecido com um aviso de que está desatualizado, sem apagar nenhum dado **\[Proposta\]**.
  - Quando não houver preço automático, o usuário pode informar o valor manualmente **\[Proposta\]**.
- **RF-11 · Guardar o histórico de preços. \[Decidido\]** O app guarda os preços dia a dia a partir do primeiro dia de uso, como base dos relatórios.
  - Para cada dia de uso existe um preço registrado por investimento, ou a marcação de que não houve dado.
  - Nenhum relatório inventa preços para datas sem dado.

### 2.4 Dashboard

- **RF-12 · Resumo da carteira. \[Decidido\]** O dashboard mostra quanto o usuário tem investido hoje (valor atual total) e o valor pago total.
  - O valor atual total é a soma do valor atual de todos os investimentos, e o valor pago total é a soma dos valores pagos.
  - Os dois números se atualizam depois de qualquer operação.
- **RF-13 · Visão por investimento. \[Decidido\]** Para cada investimento, o app mostra o valor pago, o valor atual e uma porcentagem de rendimento ou perda, de forma visual.
  - A porcentagem segue a RN-03.
  - Alta e queda se distinguem por cor e também por um símbolo (seta), para não depender só da cor **\[Proposta\]**.
  - O ganho ou a perda em reais não é exibido.
- **RF-14 · Divisão por tipo. \[Decidido\]** Um gráfico mostra a participação de cada tipo no valor atual total.
  - As porcentagens somam 100%.
  - Tipos sem nenhum investimento não aparecem **\[Proposta\]**.
- **RF-15 · Gráficos e tabelas por tipo. \[Decidido\]** Para cada tipo (ações, FIIs, Tesouro Direto e cripto) existe uma tela com gráfico e tabela dos investimentos daquele tipo.
  - A tabela mostra quantidade, valor pago, valor atual e porcentagem de cada investimento.
  - A ordem padrão é pelo valor atual, do maior para o menor **\[Proposta\]**.
- **RF-16 · Favoritar. \[Decidido\]** O usuário marca e desmarca investimentos como favoritos.
  - Os favoritos são facilmente identificáveis e podem ser vistos em uma lista própria **\[Proposta\]**.
  - Ao desmarcar, o investimento deixa de aparecer nas notificações.
- **RF-17 · Carteira vazia. \[Proposta\]** Quando não há nenhum investimento, a tela inicial orienta o usuário a cadastrar o primeiro.

### 2.5 Mercado (versão leve)

- **RF-18 · Principais índices. \[Decidido, condicionado à fonte de preços\]** A tela de Mercado mostra os principais índices (como o Ibovespa) com valor e variação.
  - Se a fonte de preços não oferecer índices, este requisito é adiado para o futuro.
- **RF-19 · Favoritos no Mercado. \[Decidido\]** A tela de Mercado mostra o preço atual e a variação do dia dos investimentos favoritos.
- **RF-20 · Aviso informativo. \[Proposta\]** A tela informa que os dados são apenas informativos.
  - O aviso fica visível, e nenhum texto do app sugere comprar ou vender.

### 2.6 Notificações

- **RF-21 · Duas notificações por dia. \[Decidido\]** O app envia exatamente duas notificações por dia.
  - Os horários padrão são 09:00 e 18:30, no horário de Brasília **\[Proposta\]**.
  - Nenhuma terceira notificação é enviada.
- **RF-22 · Horários editáveis. \[Decidido\]** O usuário pode mudar os dois horários.
  - A mudança vale a partir da próxima notificação.
- **RF-23 · Conteúdo configurável. \[Decidido\]** O usuário liga ou desliga itens de uma lista fixa, separadamente para cada notificação: preço e variação dos favoritos, e variação do valor total da carteira no dia. Ele pode mudar isso quando quiser.
  - Itens desligados não aparecem.
  - Se todos os itens de uma notificação estiverem desligados, ela não é enviada **\[Proposta\]**.
- **RF-24 · Permissão de notificações. \[Proposta\]** O app pede a permissão de notificações do Android e explica o que acontece se for negada.

### 2.7 Relatórios

- **RF-25 · Gerar relatório sob demanda. \[Decidido\]** O relatório só é gerado quando o usuário pede. Ele escolhe semana ou mês e depois o período.
  - Nenhum relatório é gerado sem pedido.
- **RF-26 · Períodos disponíveis. \[Decidido\]** A lista mostra apenas períodos com dados: as semanas das últimas 12 semanas e os meses dos últimos 24 meses. A semana atual e o mês atual também podem ser escolhidos, até hoje.
  - Períodos anteriores ao primeiro dia de uso não aparecem.
- **RF-27 · Conteúdo do relatório. \[Decidido\]** O relatório traz posição atual, divisão por tipo, maiores altas e baixas de preço no período e evolução do valor total, sempre com valor pago, valor atual e porcentagem.
  - As maiores altas e baixas usam a variação do preço do ativo entre o início e o fim do período, sem depender do que o usuário pagou.
  - A evolução do valor total é mostrada em um gráfico de linha **\[Proposta\]**.
  - Um período sem dados suficientes mostra um aviso, e não números inventados.
- **RF-28 · Movimentações do período. \[Decidido\]** O relatório lista as compras e vendas feitas no período.

### 2.8 Acesso: recuperação de senha e biometria

- **RF-29 · Recuperar senha. \[Proposta\]** O usuário que esqueceu a senha pode criar uma nova por e-mail.
  - O app envia um link ou código de redefinição para o e-mail da conta.
  - O link ou código expira depois de um tempo (a validade está nos pontos em aberto da seção 4).
  - A resposta do app é a mesma exista ou não uma conta com aquele e-mail, para não revelar quem tem conta.
  - Depois da redefinição, a nova senha passa a valer e a antiga deixa de valer.
- **RF-30 · Desbloqueio com biometria. \[Decidido: entra na primeira versão\]** Depois do primeiro login com e-mail e senha, o usuário pode ativar o desbloqueio do app com a biometria do celular (digital ou rosto), em vez de digitar a senha toda vez que abrir o app.
  - A opção só aparece se o celular tem biometria cadastrada.
  - É opcional e vem desligada por padrão.
  - Se a biometria falhar ou não estiver disponível, o login com e-mail e senha continua funcionando.
  - O app não recebe nem guarda dados biométricos: o aparelho apenas confirma se a pessoa é a dona do celular.

## 3. Requisitos não funcionais

- **RNF-01 · Plataforma. \[Decidido\]** Aplicativo para celular Android. A tecnologia será decidida na fase técnica.
- **RNF-02 · Moeda. \[Decidido\]** Todos os valores são em reais.
- **RNF-03 · Segurança e privacidade. \[Proposta\]** Os dados financeiros ficam protegidos: as senhas nunca são guardadas em texto aberto, a comunicação com serviços externos é protegida, e credenciais e chaves nunca vão para o repositório.
- **RNF-04 · Legibilidade em tela pequena. \[Decidido\]** Gráficos, tabelas e relatórios são legíveis em celular, sem depender de rolagem lateral para as informações essenciais **\[Proposta\]**.
- **RNF-05 · Precisão numérica. \[Proposta\]** Valores em reais são calculados sem erros de arredondamento e exibidos com duas casas decimais. Os exemplos do RF-09 devem dar exatamente os resultados indicados.
- **RNF-06 · Resiliência. \[Proposta\]** A falta de internet ou a falha da fonte de preços não impede abrir o app e ver os dados já cadastrados.
- **RNF-07 · Fuso horário. \[Proposta\]** Os horários das notificações e os limites dos períodos dos relatórios seguem o fuso do usuário. Os horários do mercado seguem o horário de Brasília.
- **RNF-08 · Natureza informativa. \[Proposta\]** O app informa que os valores podem divergir dos extratos das corretoras, que a porcentagem é bruta (antes de impostos) e que o app não executa compras nem vendas.
- **RNF-09 · Desempenho. \[Proposta, aceita com estes números\]** O dashboard abre em até 3 segundos com até 50 investimentos cadastrados, em um celular intermediário, usando dados já guardados.
- **RNF-10 · Testabilidade. \[Proposta\]** Os cálculos das regras RN-01 a RN-04 têm testes automatizados que cobrem os exemplos deste documento.

## 4. Pontos em aberto e resolvidos que afetam os requisitos

- Detalhes técnicos da biometria (bloqueio simples do app ou biometria ligada ao login seguro): decidir na fase técnica (RF-30).
- Fonte de preços, incluindo os índices e o valor atual do Tesouro Direto (RF-10, RF-18 e RN-04).
- Resolvido em 10/12/2026: a variação do dia considera só a posição de antes das operações do dia (RN-05).
- Resolvido em 10/12/2026: a semana vai de segunda a domingo (RN-06).
- Resolvido em 10/12/2026: carteira existente do seu pai com cadastro manual, uma compra por investimento com o preço médio da corretora; a importação de extrato fica para o futuro (RF-05).
- Regras mínimas da senha (tamanho e complexidade) e validade do link de redefinição de senha (RF-01 e RF-29).
- Nome do aplicativo.

* Resolvido em 10/12/2026: os preços atualizam ao abrir o app, ao puxar a tela e antes de cada notificação (RF-10).

## 5. Próximos passos

1. Você **aprovou as propostas dos requisitos funcionais e não funcionais; falta resolver os pontos em aberto da seção 4**.
2. Eu detalho as regras de negócio (RN), os fluxos principais e a estratégia de testes.
3. Só depois entram a arquitetura, o plano técnico, o `AGENTS.md` e as instruções para o Antigravity e o Copilot.
4. Nenhuma implementação começa antes da sua aprovação dos requisitos.

**Aprovação do usuário:** requisitos funcionais e não funcionais aprovados em 06/12/2026; a aprovação final vem depois dos pontos em aberto.
