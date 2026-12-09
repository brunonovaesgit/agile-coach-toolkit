# Classificação de usos por risco

**Objetivo:** responder rápido à pergunta "posso usar IA nisso?".
**Dono:** áreas de risco, privacidade e segurança (segunda linha). O coach ajuda a levar a classificação para o refinamento.
**Revisão:** a cada trimestre.

| Classe | Exemplos | Condição | Quem aprova |
|---|---|---|---|
| Livre | Texto interno sem dados sensíveis, resumo de documentação pública, ideias de pauta, explicação de código sem segredos | Revisar antes de usar; nenhum dado pessoal ou confidencial | Ninguém (orientação geral) |
| Com cuidado | Código de produção, testes, texto para clientes, análise de dados internos agregados | Revisão humana registrada; dados anonimizados; item na definição de pronto | O time, dentro do acordo de trabalho |
| Com aprovação | Dados pessoais de clientes, decisões sobre pessoas, decisões de crédito, uso automatizado sem humano, conteúdo regulatório | Avaliação de risco antes de começar; atenção ao art. 20 da LGPD (revisão de decisões automatizadas) | Segunda linha e privacidade |

## Na triagem do refinamento
Acrescente uma pergunta: **"Este item usa IA? Em qual classe?"**
- Livre: segue.
- Com cuidado: item de revisão na definição de pronto.
- Com aprovação: não entra na sprint sem a avaliação feita.

## Referências
- NIST AI Risk Management Framework (AI RMF 1.0) e perfil de IA generativa (NIST AI 600-1).
- ISO/IEC 42001 (sistemas de gestão de IA).
- Lei nº 13.709/2018 (LGPD), art. 20.

---
Agile Coach Toolkit · Bruno Novaes · CC BY 4.0 · Artigo: "O coach e a IA: redesenhar o trabalho quando produzir fica barato"
