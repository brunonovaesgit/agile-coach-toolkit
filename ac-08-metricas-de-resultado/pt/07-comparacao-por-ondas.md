# Comparação por ondas

**Objetivo:** estimar quanto da mudança em um indicador vem da transformação, comparando o fluxo de valor que entrou na onda com outro que ainda não entrou, no mesmo período.
**Técnica:** diferença das diferenças. A planilha `07-comparacao-por-ondas.xlsx` faz o cálculo.
**Quem faz:** coach com alguém de BI ou analytics.

## Escolha dos grupos

| Campo | Preenchimento |
|---|---|
| Indicador comparado | |
| Grupo A (entrou na onda) | |
| Grupo B (ainda não entrou) | |
| Data de início da onda do grupo A | |
| Semanas de transição (fora do cálculo) | |
| Período "depois" (já estabilizado) | |

**Critérios para o grupo B:** trabalho parecido, mesma régua de medição, sem previsão de entrar na transformação durante o período comparado.

## Cálculo

| | Grupo A | Grupo B |
|---|---|---|
| Média antes | | |
| Média depois | | |
| Mudança (depois menos antes) | | |
| **Diferença das diferenças** (mudança A menos mudança B) | | |

## Verificações antes de concluir
- [ ] **Tendência antes:** os dois grupos andavam parecido nas semanas anteriores à onda? (A planilha calcula a diferença de inclinação; perto de zero é bom sinal.)
- [ ] **Seleção:** o grupo A foi escolhido por estar mais preparado? Se sim, registre que o efeito pode estar superestimado.
- [ ] **Contágio:** o grupo B adotou práticas da onda antes da hora?
- [ ] **Eventos do período:** algo afetou só um dos grupos (produto novo, regulação, mudança de sistema)?
- [ ] **Repetição:** quando o grupo B entrar na onda, o efeito se repete?

## Como comunicar
"No mesmo período, o indicador X mudou ___ no grupo A e ___ no grupo B. A contribuição estimada da mudança é de cerca de ___. Confiança: alta / média / baixa, porque ___."

## Sobre a planilha
- Preencha as células amarelas: semana, valor do grupo A, valor do grupo B e período ("Antes", "Transição" ou "Depois").
- As semanas de "Transição" ficam fora do cálculo, para não misturar o período de ajuste com o resultado estabilizado.
- O exemplo da planilha é ilustrativo (Banco Fictício). Como ela usa médias de períodos, o valor difere um pouco da leitura de ponta a ponta do gráfico do artigo.

---
Agile Coach Toolkit · Bruno Novaes · CC BY 4.0 · Artigo: "Medir a transformação pelo resultado do negócio"
