# Regras de negócio: App de Acompanhamento de Investimentos

*Rascunho v0.1 · 10/12/2026 · Status: regras aprovadas em 14/12/2026 · Baseado nos requisitos v0.2*

Este documento define, com exemplos numéricos, as regras que o app deve seguir para calcular e mostrar valores. Os exemplos servem de gabarito para os testes automáticos (RNF-10). Os identificadores RN-01 a RN-06 vêm do documento de requisitos e continuam com o mesmo significado.

**Legenda.** **\[Decidido\]** vem de uma decisão sua. **\[Proposta\]** é um detalhe que eu acrescentei e que precisa da sua aprovação. **\[Em aberto\]** depende de uma resposta que ainda não existe.

## 1. Convenções

- Todos os valores estão em reais.
- Nos exemplos, as quantidades são unidades inteiras, para simplificar.
- Quando uma regra fala em dia, vale o dia no fuso horário do usuário.
- As operações (compras e vendas) são processadas em ordem de data. Na mesma data, vale a ordem em que foram registradas **\[Decidido\]**.

## 2. Cálculos da carteira

### RN-01 · Preço médio **\[Decidido\]**

O preço médio é atualizado a cada compra: o novo preço médio é (valor pago antes da compra + quantidade comprada × preço + custos) dividido pela nova quantidade total. As vendas não alteram o preço médio. Quando a quantidade chega a zero, o preço médio é zerado e recomeça na próxima compra.

- Compras de 10 unidades a R$ 10,00 e de 5 unidades a R$ 16,00: (R$ 100,00 + R$ 80,00) ÷ 15 = preço médio R$ 12,00.
- Compra de 10 unidades a R$ 10,00 com custos de R$ 2,00: (R$ 100,00 + R$ 2,00) ÷ 10 = preço médio R$ 10,20.
- Compra de 10 a R$ 10,00, venda de 5 e compra de 5 a R$ 20,00: depois da venda ficam 5 unidades e valor pago R$ 50,00; na nova compra, (R$ 50,00 + R$ 100,00) ÷ 10 = preço médio R$ 15,00.

### RN-02 · Valor pago depois de uma venda **\[Decidido\]**

O valor pago do que sobrou é a quantidade restante × o preço médio.

- Com 15 unidades a preço médio de R$ 12,00, vender 6 deixa 9 unidades e valor pago de R$ 108,00. O preço médio continua R$ 12,00.
- Vender tudo deixa quantidade zero e valor pago zero.

### RN-03 · Porcentagem de rendimento ou perda **\[Decidido\]**

A porcentagem é (valor atual − valor pago) ÷ valor pago, em bruto, antes de impostos, mostrada com duas casas decimais. Se o valor pago for zero, a porcentagem não é mostrada.

- Com 9 unidades e valor pago de R$ 108,00, e preço atual de R$ 14,00: valor atual R$ 126,00 e porcentagem +16,67%.
- Com o mesmo valor pago e preço atual de R$ 10,00: valor atual R$ 90,00 e porcentagem −16,67%.

### RN-04 · Valor atual **\[Decidido; Tesouro Direto em aberto\]**

O valor atual é a quantidade × o preço atual. Se o preço atual não estiver disponível, o app usa o último preço conhecido e avisa que está desatualizado (RF-10).

- **\[Em aberto\]** No Tesouro Direto, o título tem preços diferentes para compra e para resgate (venda), além de data de vencimento. Qual preço usar e como tratar um título vencido fica para a fase técnica.

### RN-05 · Variação do dia **\[Decidido\]**

A variação do dia de um investimento é a quantidade que o usuário tinha no início do dia × (preço atual − preço de referência do dia anterior). A variação do total é a soma das variações, e em porcentagem é essa soma dividida pelo valor total no início do dia. Compras e vendas feitas no dia não contam como alta ou queda.

- Com 10 unidades e referência de R$ 20,00, se o preço de hoje é R$ 21,00, a variação é R$ 10,00, ou +5,00%.
- Se o usuário comprar mais 5 unidades hoje a R$ 21,00, a variação do dia continua +5,00%, porque só as 10 unidades iniciais contam.
- A variação do dia é mostrada em porcentagem, em linha com a decisão de não mostrar ganhos em reais **\[Decidido\]**.
- O preço de referência é o último preço do dia anterior **\[Decidido\]**. Para criptomoedas, que operam 24 horas, a referência é o preço no fim do dia anterior no fuso do usuário **\[Em aberto: detalhes na fase técnica\]**.
- Um investimento sem preço de referência (por exemplo, no primeiro dia de uso) fica fora do cálculo, e o app indica isso **\[Decidido\]**.

### RN-06 · Semanas e meses **\[Decidido\]**

A semana vai de segunda a domingo e o mês é o mês do calendário. A semana atual e o mês atual vão até hoje. Os relatórios mostram as 12 últimas semanas e os 24 últimos meses, só com períodos que têm dados, e nunca períodos anteriores ao primeiro dia de uso (RF-26).

## 3. Histórico e relatórios

### RN-07 · Posição em uma data **\[Decidido\]**

A quantidade e o valor pago em uma data são calculados com as operações feitas até o fim daquele dia.

- Com uma compra de 10 unidades em março e uma venda de 4 unidades em junho, a posição em 30/04 é de 10 unidades e a posição em 30/06 é de 6 unidades.

### RN-08 · Maiores altas e baixas do período **\[Decidido\]**

Para cada investimento que o usuário tinha no período, calcula-se a variação percentual do preço entre o primeiro e o último preço registrados no período. Para um investimento comprado durante o período, a contagem começa no dia da primeira compra. O relatório mostra as 3 maiores altas e as 3 maiores baixas (menos, se houver menos investimentos). O cálculo não depende do que o usuário pagou.

- Preço de R$ 20,00 no início do período e de R$ 23,00 no fim: +15,00%.

### RN-09 · Evolução do valor total **\[Decidido\]**

A evolução é a série do valor atual total ao fim de cada dia do período, usando a posição (RN-07) e o preço registrado naquele dia (RF-11). Um dia sem preço registrado aparece como lacuna, e não como zero.

- Atenção: uma compra aumenta o valor total sem ser valorização. Por isso o relatório mostra as movimentações do período (RF-28) junto do gráfico.

## 4. Operações e dados

### RN-10 · Validação das operações **\[Decidido nos requisitos RF-05 a RF-07\]**

- Quantidade e preço devem ser maiores que zero, e custos não podem ser negativos. Custos existem só na compra.
- A data não pode ser futura.
- Não é permitido vender mais do que a quantidade possuída na data da venda.
- Uma edição ou exclusão que deixaria a quantidade negativa em qualquer data é recusada.

### RN-11 · Quantidades por tipo **\[Decidido, a confirmar na fase técnica\]**

Ações e FIIs usam quantidades inteiras. Criptomoedas aceitam até 8 casas decimais. O Tesouro Direto aceita frações de título, com até 2 casas decimais.

### RN-12 · Arredondamento **\[Decidido\]**

Os cálculos usam precisão decimal exata. O arredondamento para centavos (meio para cima) acontece só na exibição, e as porcentagens têm duas casas. O valor pago nunca é recalculado a partir de um preço médio já arredondado.

- Três unidades compradas por R$ 10,00 no total têm preço médio exibido de R$ 3,33, e o valor pago exibido continua R$ 10,00.

## 5. Pontos em aberto

- RN-04: qual preço do Tesouro Direto usar (compra ou resgate) e como tratar título vencido.
- RN-05: detalhes do preço de referência para criptomoedas.
- RN-11: casas decimais de cada tipo, a confirmar com as regras de cada ativo.
- RN-08: confirmar o número de altas e baixas no relatório (3 de cada).

## 6. Próximos passos

1. Você revisa estas regras e aprova, muda ou recusa cada **\[Proposta\]**.
2. Eu escrevo os fluxos principais das telas e a estratégia de testes.
3. Depois disso, começa a fase técnica: fonte de preços, arquitetura e plano de implementação.
4. Nenhuma implementação começa antes da sua aprovação.

**Aprovação do usuário:** aprovadas por você em 14/12/2026 (RN-01 a RN-12). Os pontos em aberto ficam para a fase técnica.
