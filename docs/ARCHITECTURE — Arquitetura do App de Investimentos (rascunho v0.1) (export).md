# Arquitetura: App de Acompanhamento de Investimentos

*Rascunho v0.1 · 14/12/2026 · Status: arquitetura aprovada em 14/12/2026 · Baseado nos requisitos, regras, fluxos e testes aprovados*

Este documento descreve como o app será organizado por dentro: quais peças existem, o que cada uma faz e como os dados circulam. Ele traduz os requisitos aprovados em decisões técnicas. Ele ainda não é o plano de implementação: esse plano será proposto pelo Antigravity a partir deste documento e passará pela sua aprovação.

**Legenda.** **\[Decidido\]** vem de uma decisão sua. **\[Proposta\]** é uma sugestão minha que precisa da sua aprovação. **\[Em aberto\]** depende de uma resposta ou de uma verificação que ainda não existe.

## 1. Decisões de arquitetura

- **AD-01 · Serviço pronto de backend. \[Decidido\]** O app usa um serviço pronto para contas, banco de dados, notificações e tarefas agendadas, em vez de um servidor próprio.
- **AD-02 · Fornecedor: Firebase, do Google. \[Decidido\]** Motivos: tem SDK oficial para Android em Java, traz login com e-mail e senha e recuperação de senha prontos, e o envio de notificações (FCM) faz parte do mesmo pacote. As alternativas estão na seção 7.
- **AD-03 · App Android em Java. \[Decidido\]** Mantém a linguagem que você conhece, o que importa porque você revisa o código. O Google hoje recomenda o Kotlin para apps novos, mas o Java continua suportado.
- **AD-04 · Tarefas de servidor em TypeScript. \[Decidido\]** As funções agendadas do Firebase costumam ser escritas em JavaScript ou TypeScript (ou Python), e não em Java. Isso significa duas linguagens no projeto (ver riscos).
- **AD-05 · Preços por uma camada própria. \[Decidido\]** O app e as funções nunca falam direto com uma fonte de preços. Existe uma camada com um adaptador por fonte, o que permite trocar a fonte e simulá-la nos testes.
- **AD-06 · Valores exatos. \[Decidido\]** Valores em reais e quantidades são guardados como números inteiros em unidades mínimas (por exemplo, centavos) ou como texto decimal, e nunca como números de ponto flutuante. Os cálculos usam tipos decimais exatos. Isso é necessário para cumprir a RN-12.
- **AD-07 · Onde ficam as regras de cálculo. \[Decidido\]** As regras completas (RN-01 a RN-12) ficam no app, que as usa para dashboard e relatórios, inclusive sem internet. Um subconjunto (posição e variação do dia, RN-05 e RN-07) também roda no servidor, para montar as notificações. Os dois lados passam pelos mesmos casos de teste (T-01 a T-10).
- **AD-08 · Dois ambientes. \[Decidido\]** Desenvolvimento (com os emuladores do Firebase, que rodam no computador e não tocam em dados reais) e produção (o ambiente real, com os dados de vocês).

## 2. Peças do sistema

- **App Android (Java):** telas e fluxos do documento de fluxos, desbloqueio por biometria (RF-30), cálculos da carteira e dos relatórios, cópia local dos dados para funcionar sem internet (RNF-06).
- **Autenticação (Firebase Authentication):** criar conta, entrar, recuperar senha e excluir conta (RF-01, RF-03, RF-29).
- **Banco de dados (Cloud Firestore):** guarda os dados de cada usuário e os preços. As regras de segurança do banco garantem o isolamento entre usuários (RF-02).
- **Funções de servidor (Cloud Functions, em TypeScript):**
  - atualizar os preços e gravar o histórico diário (RF-10, RF-11);
  - enviar as duas notificações diárias (RF-21 a RF-23);
  - atualizar sob demanda quando o usuário abre o app e os preços estão velhos;
  - apagar os dados de uma conta excluída (RF-03).
- **Notificações (Firebase Cloud Messaging):** entrega as mensagens ao celular.
- **Camada de preços (adaptadores):** um adaptador para ações, FIIs e índices (brapi ou HG Brasil, definido pela prova de conceito), outro para o Tesouro Direto (arquivo CSV oficial do Tesouro Transparente) e outro para criptomoedas (CoinGecko).

## 3. Como os dados circulam

### 3.1 Abrir o app e ver preços atualizados (F-07)

1. O app mostra imediatamente os dados guardados no celular.
2. Se os preços tiverem mais de 30 minutos, o app pede uma atualização a uma função de servidor.
3. A função consulta as fontes só dos ativos pedidos, respeitando uma regra de não repetir a consulta dentro de 30 minutos, e grava os preços novos.
4. O app recebe os preços e recalcula a tela.

### 3.2 Registro diário de preços (RF-11)

1. Uma função agendada roda uma vez por dia, depois do fechamento do mercado.
2. Ela junta a lista de ativos que alguém tem e grava um preço por ativo por dia. O registro é compartilhado por todos os usuários.
3. Quando uma fonte não responde, o dia fica marcado como sem dado, e nunca é preenchido com um número inventado (RN-09).

### 3.3 Notificações (F-09, F-10)

1. Uma função agendada roda em intervalos curtos e procura usuários cujo horário de notificação chegou, no fuso de cada um.
2. Para cada um, atualiza os preços dos favoritos, monta a mensagem com os itens ligados e a envia pelo FCM.
3. Sem preços novos, a mensagem sai com o aviso de data e hora (decisão do F-10).

### 3.4 Relatórios (F-11)

1. O app lê as operações do usuário e o histórico de preços do período.
2. Calcula posição, altas e baixas, evolução e movimentações no próprio celular (RN-07 a RN-09).

## 4. Modelo de dados (conceitual)

- **Usuário:** identificador, data de criação (define o primeiro dia de uso, RF-26), fuso horário, configuração das notificações (horários e itens ligados) e a chave do celular para receber notificações.
- **Investimento** (dentro do usuário): tipo, código, nome, favorito e, se houver, o valor manual (RF-10).
- **Operação** (dentro do investimento): compra ou venda, data, quantidade, preço, custos (só compra) e a ordem de registro (RN-10).
- **Preço do dia** (compartilhado): ativo, data, preço, fonte e hora da coleta.
- **Preço mais recente** (compartilhado): ativo, preço, fonte e hora da coleta.
- Para economizar leituras do banco, os preços diários podem ser agrupados por mês. Essa escolha é do plano técnico.

## 5. Segurança e privacidade

- **Isolamento:** as regras do banco permitem que cada usuário leia e escreva só a própria parte. Os preços são dados públicos e ficam somente para leitura de quem está logado. Só as funções de servidor escrevem preços. O teste T-12 verifica isso.
- **Chaves de fontes de preços:** ficam guardadas no próprio serviço, em um cofre de segredos, e nunca no app nem no repositório (RNF-03, T-20).
- **Senhas:** são tratadas pelo serviço de autenticação. O app nunca vê nem guarda a senha.
- **Biometria:** o app só pergunta ao Android se a pessoa é a dona do celular. Nenhum dado biométrico sai do aparelho.
- **Dados pessoais:** guardamos o e-mail e as posições da carteira. A exclusão da conta apaga tudo (RF-03).

## 6. Custos e limites

- **Banco de dados:** a cota gratuita diária é de 20 mil gravações e 50 mil leituras, e o armazenamento de 1 GiB. Com duas pessoas e algumas dezenas de ativos, o uso previsto fica muito abaixo disso.
- **Funções agendadas:** exigem o plano pago por uso (Blaze) e, portanto, uma forma de pagamento cadastrada. A cota gratuita é de 2 milhões de execuções por mês. O custo esperado é zero.
- **Alerta de orçamento:** será configurado no cadastro, para avisar caso algo saia do esperado. Esses alertas, por padrão, avisam e não bloqueiam o gasto.
- **Fontes de preços:** começam gratuitas, com defasagem (decisão já aprovada). O plano pago da brapi custa R$ 119,99 por mês e só entraria se a cota gratuita não bastasse.

## 7. Alternativas consideradas

- **Servidor próprio em Java:** mais controle e uma linguagem só, mas exige hospedagem, login seguro implementado à mão e manutenção. Descartado por você ao escolher o caminho A.
- **Supabase:** oferece banco relacional (Postgres), login e funções, com plano gratuito sem cartão. Segundo comparativos de 2026, o plano gratuito tem 2 projetos ativos, 500 MB de banco e 500 mil execuções de função por mês, mas um projeto gratuito é pausado após 7 dias sem atividade. O cliente oficial para Android costuma ser em Kotlin, e as funções são em TypeScript. Ficou como segunda opção. **\[Em aberto: confirmar nos sites oficiais antes de qualquer migração.\]**

## 8. Riscos

- **Duas linguagens (Java e TypeScript):** mais coisas para você revisar. Mitigação: manter as funções pequenas e com testes.
- **Regras duplicadas** (subconjunto no app e no servidor): risco de divergirem. Mitigação: os mesmos casos de teste nos dois lados (AD-07).
- **Dependência do fornecedor (Firebase):** mudar depois dá trabalho. Mitigação: separar a camada de dados e a de preços da interface.
- **Fontes de preços mudarem regras ou limites:** mitigação com a camada de adaptadores e a prova de conceito.
- **Cobrança inesperada na conta de faturamento:** mitigação com alerta de orçamento e uso baixo.
- **Perda de dados:** não há política de backup definida para a primeira versão. **\[Em aberto\]**

## 9. Pontos em aberto

- Resolvido em 14/12/2026: Firebase e TypeScript aprovados (AD-02 e AD-04).
- Fonte de preços de ações, FIIs e Ibovespa, a ser decidida pela prova de conceito.
- Versão mínima do Android aceita (os testes serão no Android 13 e no 14 ou superior).
- Verificação do e-mail no cadastro.
- Política de backup dos dados.
- Biblioteca de gráficos do app (o plano técnico propõe).

## 10. Próximos passos

1. Você revisa a arquitetura e aprova, muda ou recusa cada **\[Proposta\]**.
2. O Antigravity faz a prova de conceito das fontes de preços com os ativos reais, e o resultado volta para a minha avaliação.
3. Eu preparo o `AGENTS.md` e a estrutura do repositório, e as instruções para o Antigravity e o Copilot.
4. O Antigravity apresenta o plano técnico, e você o aprova antes de qualquer implementação.

**Aprovação do usuário:** aprovada por você em 14/12/2026. Os pontos em aberto restantes vão para o plano técnico.
