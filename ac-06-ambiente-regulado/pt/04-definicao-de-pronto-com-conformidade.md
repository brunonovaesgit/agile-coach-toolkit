# Definição de pronto com conformidade

**Objetivo:** levar para o pronto do time os controles que valem para todo item, e escrever os demais como critérios de aceite verificáveis.
**Quando:** na revisão da definição de pronto (a cada trimestre ou quando um controle mudar).
**Quem participa:** time, PO, ponto focal da segunda linha e coach.
**Duração sugerida:** 60 minutos.

## Modelo (exemplo para adaptar)

| Item do pronto | Origem | Como se verifica | Evidência gerada |
|---|---|---|---|
| Critérios de aceite atendidos e testados | Time | Testes do item | Resultado dos testes |
| Código revisado por outra pessoa, com registro na ferramenta | Segunda linha (segregação de funções) | Aprovação no repositório | Registro da revisão |
| Testes automatizados passando no pipeline | Time | Pipeline | Log do pipeline |
| Varredura de segurança sem vulnerabilidade crítica ou alta em aberto | Segunda linha (segurança) | Varredura no pipeline | Relatório da varredura |
| Nenhum dado pessoal em log ou em ambiente de teste | Segunda linha (privacidade) | Revisão e varredura | Registro da verificação |
| Triagem de risco registrada no item | Segunda linha | Campo no item | Histórico do item |
| Implantação registrada com responsável e horário | Segunda linha (gestão de mudanças) | Ferramenta de implantação | Registro automático |

## Critérios de aceite verificáveis
Trocar frases genéricas por condições que alguém consiga checar.

| Genérico (evitar) | Verificável (usar) |
|---|---|
| "Atender à LGPD" | "O consentimento fica registrado com data, hora e versão do termo aceito" |
| "Ser seguro" | "A rota exige autenticação e devolve 403 para perfil sem permissão" |
| "Ter rastreabilidade" | "Cada alteração de limite registra usuário, valor anterior, valor novo e horário" |

## Calendário regulatório
- [ ] Normas com data de vigência estão no backlog e no portfólio, com dono e prazo.
- [ ] A data entra no planejamento com antecedência suficiente para não virar urgência.

---
Agile Coach Toolkit · Bruno Novaes · CC BY 4.0 · Artigo: "Agilidade em ambiente regulado: compliance e risco dentro do fluxo"
