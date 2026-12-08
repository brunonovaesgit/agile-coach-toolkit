# Catálogo de indicadores de fluxo

**Objetivo:** ter definições comuns para os indicadores de fluxo que ligam a transformação ao resultado do negócio.
**Uso:** escolha os indicadores na oficina da árvore. Não é preciso usar todos.

| Indicador | Pergunta do negócio | Definição sugerida | Como calcular | Frequência | Cuidado |
|---|---|---|---|---|---|
| Tempo de ponta a ponta | Quanto tempo uma ideia leva para chegar ao cliente? | Do registro do pedido até o uso pelo cliente | Percentis 50 e 85 dos itens concluídos no período | Semanal, lido por tendência mensal | Medir só o desenvolvimento esconde a espera antes e depois |
| Vazão por tipo | Quanto entregamos, e de quê? | Itens concluídos no período, por tipo (funcionalidade, defeito, risco, débito) | Contagem por tipo | Semanal | Não comparar times; o tamanho dos itens varia |
| Distribuição do trabalho | Para onde vai a nossa capacidade? | Percentual de itens concluídos por tipo | Itens do tipo / total de itens | Mensal | Débito zero não é saúde; pode ser débito ignorado |
| Eficiência de fluxo | Quanto do tempo o trabalho fica parado? | Tempo em etapas ativas / tempo total | Requer marcar as etapas de espera no quadro | Mensal | Sem registro de espera, o número engana |
| Previsibilidade | Podemos confiar no que prometemos? | Objetivos entregues / objetivos planejados no ciclo, ou faixa entre percentis 50 e 85 do tempo | Por ciclo de planejamento | Por ciclo | Não usar pontos de história |
| Estabilidade da entrega (DORA) | Entregamos rápido sem quebrar? | Vazão: tempo de mudança, frequência de implantação, tempo de recuperação de implantação com falha. Instabilidade: taxa de falha de mudança, taxa de retrabalho | Conforme o guia do DORA (dora.dev) | Mensal | Só para fluxos de software |

## Orientações
- **Percentis, não média.** "85% dos pedidos ficam prontos em até X dias" é a frase para a liderança.
- **Coleta automática.** Extraia das ferramentas de trabalho. Planilha preenchida à mão não dura.
- **Mesma definição em todos os fluxos.** Senão a leitura do portfólio fica impossível.
- **Pontos de história e velocidade ficam fora.** Servem ao planejamento do time, não à conversa com o negócio.

## Ficha de cada indicador escolhido

| Campo | Preenchimento |
|---|---|
| Nome | |
| Pergunta que responde | |
| Definição (início, fim, o que conta) | |
| Fonte e forma de extração | |
| Frequência de leitura | |
| Dono | |
| Par (ver arquivo 06) | |
| Decisão que apoia | |

---
Agile Coach Toolkit · Bruno Novaes · CC BY 4.0 · Artigo: "Medir a transformação pelo resultado do negócio"
