# Estratégia de testes: App de Acompanhamento de Investimentos

*Rascunho v0.1 · 14/12/2026 · Status: estratégia aprovada em 14/12/2026 · Baseado nos requisitos v0.2, nas regras de negócio v0.1 e nos fluxos v0.1 (todos aprovados)*

Este documento define o que será testado, como e com que critério uma entrega pode ser considerada correta. O objetivo é que o Antigravity, o Copilot, o Claude e você consigam verificar o app com evidências, e não só com afirmações. Nenhuma ferramenta de teste foi escolhida: isso depende da tecnologia, que será decidida na fase técnica.

**Legenda.** **\[Proposta\]** é uma sugestão minha que precisa da sua aprovação. **\[Em aberto\]** depende de uma resposta que ainda não existe.

## 1. Níveis de teste **\[Decidido\]**

- **Testes de unidade (cálculos):** verificam as regras RN-01 a RN-12 com os exemplos numéricos do documento de regras. São os mais importantes e devem ser automáticos (RNF-10).
- **Testes de integração:** verificam o conjunto, como o cadastro de operações, o cálculo da carteira e a gravação dos dados. A fonte de preços é simulada, para o teste não depender da internet nem de uma fonte real.
- **Testes de interface e de fluxos:** percorrem os fluxos F-01 a F-13 em um emulador de Android e em pelo menos um celular real.
- **Testes de segurança:** isolamento entre usuários, tratamento de senhas e ausência de segredos no repositório.
- **Testes não funcionais:** desempenho, comportamento sem internet, legibilidade em tela pequena e fuso horário.
- **Testes manuais antes de cada entrega:** você usa o app em um celular real, seguindo os fluxos, com dados de exemplo.

## 2. Cenários críticos **\[Decidido\]**

Cada cenário tem um identificador, a origem nos documentos e o resultado esperado. Os valores dos testes de cálculo vêm dos exemplos das regras de negócio.

| ID | Cenário | Origem | Resultado esperado |
| --- | --- | --- | --- |
| T-01 | Compras de 10 a R$ 10,00 e de 5 a R$ 16,00 | RN-01, RF-09 | Preço médio R$ 12,00 e valor pago R$ 180,00 |
| T-02 | Compra de 10 a R$ 10,00 com custos de R$ 2,00 | RN-01 | Preço médio R$ 10,20 e valor pago R$ 102,00 |
| T-03 | Compra de 10 a R$ 10,00, venda de 5, compra de 5 a R$ 20,00 | RN-01, RN-02 | Preço médio R$ 15,00 e valor pago R$ 150,00 |
| T-04 | Venda de 6 unidades com 15 a preço médio de R$ 12,00 | RN-02 | 9 unidades, valor pago R$ 108,00, preço médio R$ 12,00 |
| T-05 | Vender tudo e depois comprar 4 a R$ 30,00 | RN-01, RN-02 | Preço médio R$ 30,00, sem influência das compras antigas |
| T-06 | Porcentagem com valor atual de R$ 126,00 e de R$ 90,00 sobre valor pago de R$ 108,00; e com valor pago zero | RN-03 | +16,67%, −16,67% e porcentagem não mostrada |
| T-07 | Variação do dia com 10 unidades (referência R$ 20,00, hoje R$ 21,00) e compra de mais 5 no mesmo dia | RN-05 | +5,00% nos dois casos |
| T-08 | Três unidades compradas por R$ 10,00 no total | RN-12 | Preço médio exibido R$ 3,33 e valor pago exibido R$ 10,00 |
| T-09 | Compra de 10 em março e venda de 4 em junho | RN-07 | Posição de 10 em 30/04 e de 6 em 30/06 |
| T-10 | Preço de R$ 20,00 no início do período e de R$ 23,00 no fim; mais de 3 investimentos | RN-08 | +15,00%, e no máximo 3 altas e 3 baixas no relatório |
| T-11 | Venda maior que a posse, data futura, quantidade zero, edição que deixa a quantidade negativa | RN-10, RF-05 a RF-07 | A operação é recusada com mensagem clara e nada é salvo |
| T-12 | Duas contas de teste: a conta A tenta ver ou acessar dados da conta B | RF-02 | A conta A nunca vê nem consegue acessar dados da B |
| T-13 | Fonte de preços fora do ar ao abrir o app | RF-10, RNF-06 | O app abre e mostra os últimos preços com aviso de data e hora |
| T-14 | Duas notificações com itens diferentes; item desligado; todos os itens desligados; horário alterado | RF-21 a RF-23 | Só os itens ligados aparecem; sem itens a notificação não é enviada; o novo horário vale a partir da próxima |
| T-15 | Horário da notificação sem preços novos | F-10 | A notificação é enviada com aviso de que os dados estão desatualizados |
| T-16 | Lista de períodos de relatório; período sem dados | RF-26, RF-27 | Só 12 semanas e 24 meses com dados, mais o período atual; período sem dados mostra aviso |
| T-17 | Login incorreto, recuperação de senha e falha da biometria | RF-01, RF-29, RF-30 | Mensagens claras; a redefinição vale só para a nova senha; a senha continua funcionando como alternativa |
| T-18 | Excluir a conta | RF-03 | Os dados e o login deixam de existir |
| T-19 | Abrir o dashboard com 50 investimentos | RNF-09 | Abre em até 3 segundos em um celular intermediário |
| T-20 | Procurar segredos no repositório | RNF-03 | Nenhuma senha, chave ou credencial versionada |

## 3. Dados e ambiente de teste **\[Decidido\]**

- Os testes usam dados fictícios. Nenhum dado real seu ou do seu pai entra no repositório.
- O conjunto de referência são os exemplos das regras de negócio, que dão resultados conhecidos.
- A fonte de preços é simulada nos testes automáticos. Uma verificação separada confirma que a fonte real responde no formato esperado.
- Há pelo menos duas contas de teste, e pelo menos um teste com um usuário em fuso horário diferente do de Brasília (RNF-07).

## 4. Critérios de qualidade e de aprovação **\[Decidido\]**

- Todo requisito funcional e não funcional tem pelo menos um teste ou uma verificação indicada.
- Todos os exemplos numéricos das regras RN-01 a RN-12 passam nos testes automáticos.
- O build e os testes passam antes de cada entrega.
- Nenhum achado crítico ou alto em aberto, salvo aceitação explícita sua.
- Os relatórios de teste mostram o que foi realmente executado. O que não foi executado aparece como **não verificado**, nunca como aprovado.

## 5. Quem faz o quê na verificação **\[Decidido\]**

- **Antigravity:** cria e executa os testes de unidade e de integração durante a implementação e registra os resultados.
- **Copilot:** faz a auditoria independente, executa verificações próprias e entrega um relatório por severidade, com evidências.
- **Claude:** compara os resultados com os critérios de aceitação e recomenda aprovar, corrigir ou pedir mais evidências.
- **Você:** faz os testes manuais em um celular real e decide a aprovação de cada etapa.

## 6. Pontos em aberto

- Ferramentas de teste e forma de executá-los: a escolha foi delegada ao Claude e será feita junto com o plano técnico, usando as ferramentas padrão da tecnologia escolhida.
- Resolvido em 14/12/2026: os testes manuais começam no Samsung A03 (Android 13) e depois passam ao Samsung A26 do seu pai (você acredita ser Android 14 ou superior; versão a confirmar). O A03 é um aparelho de entrada, então também serve como teste exigente de desempenho (RNF-09).
- Resolvido em 14/12/2026 (a critério do Claude): nos testes, a fonte de preços é simulada com respostas fixas de exemplo, e o app acessa os preços por uma camada própria, para a fonte poder ser trocada e simulada. O formato real depende da fonte escolhida na fase técnica.

## 7. Próximos passos

1. Você revisa esta estratégia e aprova, muda ou recusa cada **\[Proposta\]**.
2. Com requisitos, regras, fluxos e testes aprovados, o pacote de especificação fica fechado.
3. Começa a fase técnica: fonte de preços, arquitetura e plano de implementação, e depois o `AGENTS.md` e as instruções para o Antigravity e o Copilot.
4. Nenhuma implementação começa antes da sua aprovação.

**Aprovação do usuário:** aprovado por você em 14/12/2026. O pacote de especificação está fechado.
