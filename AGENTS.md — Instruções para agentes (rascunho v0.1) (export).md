# AGENTS.md: instruções para agentes de IA neste repositório

*Rascunho v0.1 · 14/12/2026 · Status: aguardando revisão e aprovação do usuário*

Este arquivo é lido pelo Google Antigravity e pelo GitHub Copilot CLI antes de qualquer trabalho. Ele é curto de propósito. O protocolo completo de colaboração está em `AI_COLLABORATION_WORKFLOW.md`.

## 1. O projeto

Aplicativo Android (nome a definir) para duas pessoas acompanharem os próprios investimentos em um só lugar: ações, FIIs, Tesouro Direto e criptomoedas. Tem dashboard, notificações duas vezes ao dia e relatórios sob demanda. Todos os valores são em reais. O app é informativo: não recomenda compras e não executa operações.

## 2. Leia antes de trabalhar

Estes documentos, em `docs/`, são a fonte de verdade. Se o código contradiz um deles, vale o documento, e a divergência deve ser avisada.

- `PROJECT_BRIEF.md`: escopo e decisões de produto.
- `REQUIREMENTS.md`: requisitos funcionais (RF) e não funcionais (RNF).
- `BUSINESS_RULES.md`: regras RN-01 a RN-12, com exemplos numéricos.
- `USER_FLOWS.md`: telas e fluxos (F-01 a F-13).
- `TEST_STRATEGY.md`: cenários T-01 a T-20 e critérios de aprovação.
- `ARCHITECTURE.md`: decisões AD-01 a AD-08.

## 3. Papéis

- **Usuário:** decide e aprova. Nenhuma conclusão de agente vale como aprovação dele.
- **Claude:** especifica, documenta e avalia as entregas.
- **Antigravity:** planeja e implementa o que foi aprovado.
- **Copilot CLI:** audita de forma independente e **não altera** arquivos do produto.

## 4. Regras de trabalho (valem para todos)

1. **Plano antes de código.** Para qualquer mudança relevante, apresente um plano e espere a aprovação do usuário.
2. **Não invente.** Requisitos, regras e decisões não escritas não existem. Diante de ambiguidade ou contradição, pare a parte afetada e registre a dúvida para o usuário e o Claude.
3. **Não altere os documentos aprovados** em `docs/`, exceto `IMPLEMENTATION_STATUS.md` e `docs/reports/`. Mudanças nos documentos são propostas por texto ao Claude e ao usuário.
4. **Evidência, não afirmação.** Nunca diga que testes passaram sem executá-los. Informe os comandos e os resultados reais. O que não foi executado é **não verificado**, nunca aprovado.
5. **Não enfraqueça testes** nem remova validações para fazer uma execução passar.
6. **Segredos fora do repositório.** Nunca versione chaves de API, tokens, arquivos `.env` ou credenciais de contas de serviço. O tratamento do arquivo de configuração do Firebase para Android será decidido no plano técnico.
7. **Peça autorização antes de:** apagar dados ou arquivos, fazer deploy, alterar o plano de faturamento do Firebase ou do Google Cloud, contratar ou ativar serviços pagos, publicar qualquer coisa, instalar dependências fora do escopo.
8. **Dados fictícios.** Nunca use dados financeiros reais do usuário ou de familiares em código, testes, logs ou relatórios.
9. **Mudanças pequenas e revisáveis**, um assunto por commit.

## 5. Tecnologia aprovada

- **App:** Android, em Java. Os testes manuais são feitos no Android 13 e no Android 14 ou superior. A versão mínima do Android será proposta no plano técnico.
- **Backend:** Firebase, com Authentication, Cloud Firestore, Cloud Functions em TypeScript e Cloud Messaging. O desenvolvimento usa os emuladores locais.
- **Preços:** sempre por uma camada própria de adaptadores (AD-05). As fontes candidatas são brapi ou HG Brasil (ações, FIIs e índices, a decidir pela prova de conceito), o arquivo CSV do Tesouro Transparente e a CoinGecko.
- **Valores exatos:** use `BigDecimal` no app e aritmética decimal exata nas funções. Nunca use `double` ou `float` para dinheiro ou quantidade (AD-06 e RN-12).
- **Ambiente do usuário:** Windows 11. Exemplos de comandos devem funcionar no `cmd`, não no PowerShell.

## 6. Estrutura do repositório

```text
/
├── AGENTS.md
├── AI_COLLABORATION_WORKFLOW.md
├── README.md
├── docs/
│   ├── PROJECT_BRIEF.md, REQUIREMENTS.md, BUSINESS_RULES.md
│   ├── USER_FLOWS.md, TEST_STRATEGY.md, ARCHITECTURE.md
│   ├── IMPLEMENTATION_STATUS.md
│   ├── decisions/
│   └── reports/ (code-review/, test-results/, poc/)
├── app/         (Android, Java)
├── functions/   (Firebase Functions, TypeScript)
├── firebase/    (regras do Firestore e configuração)
├── poc/         (provas de conceito descartáveis)
└── .github/copilot-instructions.md
```

## 7. Regras de domínio que não podem ser violadas

- Os exemplos das regras RN-01 a RN-12 e os cenários T-01 a T-10 são o gabarito dos cálculos. Qualquer cálculo deve bater com eles.
- Venda não altera o preço médio. A porcentagem é bruta, antes de impostos. A variação do dia considera só a posição de antes das operações do dia.
- Nenhum preço é inventado: dia sem dado é lacuna.
- O app nunca recomenda compra ou venda.
- Isolamento entre usuários é obrigatório (RF-02 e T-12).

## 8. Antes de entregar

- Build e testes executados, com resultados reais registrados.
- Documentação de status atualizada em `docs/IMPLEMENTATION_STATUS.md`.
- Resumo com arquivos alterados, comandos executados, resultados, limitações e pendências.
- Definition of Done conforme a seção 8 do `AI_COLLABORATION_WORKFLOW.md`.

## 9. Convenções

- Branches: `main` é a versão estável. Trabalho em `feature/nome` e `fix/nome`.
- Commits pequenos, com mensagem que explique a mudança.
- Textos da interface e documentação em português do Brasil. Nomes no código em inglês.

## 10. Se você é o Antigravity

Leia os documentos, confirme os requisitos envolvidos, inspecione o repositório, apresente o plano e espere a aprovação. Depois implemente, teste, registre os resultados e resuma.

## 11. Se você é o Copilot CLI

Inspecione o código e o diff reais, sem confiar só no resumo de quem implementou. Não altere arquivos do produto. Entregue um relatório em `docs/reports/` com severidade (crítico, alto, médio, baixo, sugestão), arquivo e local, cenário, impacto, evidência, recomendação e teste de confirmação, e informe o que foi realmente executado.
