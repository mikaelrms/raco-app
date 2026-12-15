# Visão do Projeto: App de Acompanhamento de Investimentos

*Versão 0.4 · 06/12/2026 · Status: escopo aprovado em 06/12/2026 · Nome do app: a definir*

**Como ler este documento.** Cada item vem marcado: **\[Decidido\]** foi definido por você na conversa; **\[Proposta\]** é uma sugestão minha que ainda precisa da sua aprovação; **\[Em aberto\]** ainda não tem resposta. Nenhuma tecnologia ou arquitetura foi discutida até aqui, então nada neste documento é decisão técnica.

## 1. Contexto e problema

- Você quer começar a investir em bolsa de valores, Tesouro Direto, criptomoedas e imóveis, e ainda tem pouca experiência no assunto.
- Seu pai já tem uma carteira com alguns investimentos e também usaria o app. Você e ele têm o Tesouro Direto entre os principais investimentos.
- O problema: os investimentos ficam espalhados e é difícil enxergar, num só lugar, o que se tem, quanto vale hoje e como está dividido.

## 2. Objetivo do produto

**\[Decidido\]** Um aplicativo de celular para reunir, acompanhar e visualizar os investimentos de cada pessoa em um só lugar, com dashboard, notificações e relatórios.

## 3. Usuários

- **\[Decidido\]** Você, que começaria com o app vazio.
- **\[Decidido\]** Seu pai, que já tem investimentos e cadastraria a carteira existente.
- **\[Decidido\]** Cada pessoa tem a sua própria conta, com login. Não há contas nem informações compartilhadas entre usuários.

## 4. Escopo da primeira versão

### 4.1 Tipos de investimento

- **\[Decidido\]** Entram: ações, FIIs (fundos imobiliários), Tesouro Direto e criptomoedas.
- **\[Decidido\]** Fica de fora: imóvel físico. *Confirmado por você na revisão de 06/12/2026.*

### 4.2 Registro de compras e vendas

- **\[Decidido\]** Para cada investimento, o usuário registra cada compra e cada venda (data, quantidade e preço). O app calcula o preço médio e o total pago. Na compra há um campo opcional de custos (taxas pagas), somado ao total pago; na venda não há esse campo na primeira versão.
- **\[Decidido\]** O valor atual de cada investimento vem de entrada manual ou de um serviço externo, a partir do código do ativo (ticker, símbolo ou nome do título). Por enquanto, todos os valores são em reais.
- **\[Em aberto\]** Qual serviço fornecerá os preços (ver seção 8).

### 4.3 Dashboard

- **\[Decidido\]** Para cada investimento: valor pago, valor atual e uma porcentagem de rendimento ou perda, de forma bem visual. Não mostra o ganho ou a perda em reais, só a porcentagem. A porcentagem é bruta, antes de impostos; o app não calcula impostos na primeira versão.
- **\[Decidido\]** Quanto o usuário tem investido hoje (valor atual) e como o dinheiro está dividido entre os tipos.
- **\[Decidido\]** Gráficos e tabelas por tipo de investimento (ações, FIIs, Tesouro, cripto).
- **\[Decidido\]** O usuário pode favoritar investimentos.

### 4.4 Notificações

- **\[Decidido\]** Duas notificações por dia, sobre os investimentos favoritos. O usuário escolhe o que aparece nelas e pode mudar essa escolha quando quiser.
- **\[Decidido\]** O usuário liga ou desliga itens de uma lista fixa: preço e variação dos favoritos; variação do valor total da carteira no dia. Cada notificação pode ter um conteúdo diferente da outra.
- **\[Decidido\]** Horários iniciais 09:00 e 18:30 (horário de Brasília), editáveis pelo usuário. Não é possível criar mais de duas notificações.
- **\[Decidido\]** O aviso de oscilação grande fica fora da primeira versão, porque exige vigiar os preços o dia todo.

### 4.5 Relatórios

- **\[Decidido\]** Gerados somente quando o usuário pedir. Ele escolhe entre semana ou mês e depois qual período.
- **\[Decidido\]** Conteúdo: posição atual, divisão por tipo, maiores altas e baixas de preço no período, evolução do valor total; sempre com valor pago, valor atual e porcentagem.
- **\[Decidido\]** Relatórios de períodos passados existem apenas a partir do primeiro dia de uso do app (o app guarda os preços dia a dia desde o início).
- **\[Decidido\]** Listar só períodos que têm dados: semanas das últimas 12 semanas e meses dos últimos 24 meses.
- **\[Decidido\]** Permitir também a semana atual e o mês atual, até hoje.
- **\[Decidido\]** Incluir no relatório as compras e vendas feitas no período.

### 4.6 Mercado (versão leve)

- **\[Decidido\]** Uma tela de Mercado simples, com os principais índices (como o Ibovespa) e o desempenho dos investimentos favoritos do usuário. Sem rankings do mercado inteiro. O app HUB3 é a referência de layout, e a versão completa fica para o futuro.
- **\[Proposta\]** Depende de a fonte de preços oferecer os índices. Se não oferecer, a tela fica para o futuro (verificar na fase técnica).
- **\[Proposta\]** As informações da tela são apenas informativas e não são recomendação de compra.

### 4.7 Plataforma

- **\[Decidido\]** Somente celular na primeira versão e, a princípio, apenas Android. A tecnologia (você citou Java) será discutida na fase técnica.

## 5. Fora da primeira versão (implementação futura)

- Recomendação de boas opções de compra após análise de mercado.
- Rendimentos recebidos (por exemplo, dividendos).
- Imóvel físico.
- Aviso de oscilação grande de preço (**\[Decidido\]**).
- Versão para computador.
- Relatórios de períodos anteriores ao início do uso do app, caso exista fonte de preços antigos.

* Aba Mercado completa, baseada no HUB3: cotações do mercado inteiro e rankings de ações mais valorizadas, mais desvalorizadas e mais negociadas no dia.

- Importação de extrato ou planilha para cadastrar carteiras já existentes (na primeira versão o cadastro é manual).

## 6. Regras de negócio a detalhar

Ainda sem números e sem identificadores; vão para o documento de regras de negócio depois da sua revisão.

- Como o preço médio e o total pago são calculados a partir das compras.
- **\[Decidido\]** Quando há venda, usar o preço médio das compras para saber quanto do valor pago sai junto com a parte vendida.
- **\[Proposta\]** Porcentagem de rendimento ou perda = (valor atual − valor pago) dividido pelo valor pago, no total de cada investimento.
- Como obter o valor atual de cada tipo, em especial do Tesouro Direto (juros acumulados e vencimento).
- Como calcular a variação do valor total no dia quando houve compra ou venda no mesmo dia.
- Como tratar o fuso horário de cada usuário nos horários das notificações e nos períodos dos relatórios.

## 7. Riscos e pontos de atenção

- **Fonte de preços:** disponibilidade, custo, limites de consulta, termos de uso e existência de histórico variam por serviço e por tipo de investimento. Precisa ser verificada antes de qualquer decisão técnica.
- **Dados financeiros:** o app guarda informações sensíveis de duas pessoas. Segurança e privacidade fazem parte dos requisitos desde o início.
- **Natureza informativa:** os valores do app podem divergir dos extratos das corretoras. O app acompanha, não executa compras nem vendas.
- **Recomendação de compra (futuro):** recomendar investimentos pode ter implicações regulatórias (CVM). Avaliar com cuidado antes de incluir.

## 8. Pontos em aberto

- Nome do aplicativo.
- Fonte dos preços e como obter o valor atual do Tesouro Direto.
- Tecnologia e arquitetura (você citou Android com Java): decidir na fase técnica, depois dos requisitos.
- Forma de login (e-mail e senha, conta Google, biometria do celular): definir nos requisitos.
- Taxas cobradas ao longo do tempo (como custódia) e cálculo de impostos: ficam para o futuro; verificar as regras de cada tipo de investimento antes.
- Carteira existente do seu pai: cadastrar compra por compra à mão é aceitável, ou importar de extrato ou planilha seria desejável no futuro?

## 9. Próximos passos

1. Você revisa este rascunho e corrige o que estiver errado ou incompleto.
2. Eu transformo o escopo aprovado em requisitos com identificadores estáveis e critérios de aceitação, e detalho as regras de negócio e os fluxos principais.
3. Só depois entram a arquitetura, o plano técnico, o `AGENTS.md` e as instruções para o Antigravity e o Copilot.
4. Nenhuma implementação começa antes da sua aprovação do escopo e dos requisitos.

**Aprovação do usuário:** aprovado por você em 06/12/2026 (versão 0.4). Os pontos em aberto serão resolvidos junto com os requisitos.
