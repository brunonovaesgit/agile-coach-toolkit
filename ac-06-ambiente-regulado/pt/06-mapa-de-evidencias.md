# Mapa de evidências

**Objetivo:** mostrar, para cada etapa do fluxo, que evidência nasce do próprio trabalho e onde a auditoria a encontra.
**Quando:** na oficina "controles no fluxo" (passo 3) e sempre que uma ferramenta mudar.
**Quem preenche:** time, engenharia ou plataforma, com a segunda linha. **Quem valida se basta:** segunda linha, ouvindo a auditoria quando possível.

## Mapa

| Etapa | Controle | Evidência | Ferramenta onde fica | Como consultar (sem depender de uma pessoa) | Retenção | Basta? (segunda linha) |
|---|---|---|---|---|---|---|
| Refinamento | Triagem de risco, critérios de aceite | Campos do item | | | | |
| Desenvolvimento | Revisão por outra pessoa | Aprovação registrada | | | | |
| Pipeline | Testes e varredura de segurança | Logs e relatórios | | | | |
| Implantação | Autorização e registro | O quê, quem, quando | | | | |
| Produção | Monitoração | Alertas e incidentes ligados à mudança | | | | |

## Checagens
- [ ] Toda evidência pode ser encontrada por alguém de fora do time em poucos minutos.
- [ ] Não existe planilha paralela repetindo o que a ferramenta registra.
- [ ] O prazo de retenção atende à política interna.
- [ ] Quem escreveu o código não consegue aprovar a própria mudança (segregação de funções).

---
Agile Coach Toolkit · Bruno Novaes · CC BY 4.0 · Artigo: "Agilidade em ambiente regulado: compliance e risco dentro do fluxo"
