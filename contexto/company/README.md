# Registro de negócio

Esta pasta é o registro de negócio: os fatos que todo pitch, proposta e atualização citam, as pessoas abordadas, as decisões e o material recebido. A Nadia, Founder Advisor, mantém o registro, e qualquer agente ou pessoa pode lê-lo sem ela. Quando a memória de alguém discorda do registro, vale o registro, ou ele é corrigido.

Ele guarda dados de captação e pessoais. Versioná-lo ou não é decisão do time.

## Estrutura

- `company.md`: a empresa. Seções Negócio (o que é, a quem atende), Estágio, Métricas (cada uma com a data da medição), Runway, O pedido (o quê, de quem, quanto, até quando) e Documentos (uma linha por pedido ativo: o caminho do documento atual; o status fica no frontmatter do próprio documento). Quando um pedido fecha, a linha vai para `## Histórico` com o resultado.
- `founder.md`: o fundador. Quem é e suas forças, a parte mais difícil do negócio para ele, o que espera de um conselheiro, seu tempo, runway e quem mais está envolvido, como recebe um empurrão e o que evitar.
- `people/<slug>.md`: investidor, financiador, cliente, parceiro ou conselheiro. Começa com `Kind: <investor|funder|customer|partner|advisor>`, depois uma seção Quem (empresa, cargo, o que financia ou compra) e uma linha `Where it stands: <estágio> · next: <passo ou none> · <AAAA-MM-DD>`.
- `insights.md`: o que as conversas com clientes mostram: o que fazem e pagam hoje, padrões contados como quantos de quantos, citações com a fonte, quem pagou ou se comprometeu, e o que isso diz sobre a premissa mais arriscada.
- `objections.md`: as perguntas difíceis de investidores e clientes, uma entrada cada, com quantos perguntaram e a melhor resposta até agora.
- `data-room.md`: o que investidores deste estágio vão pedir, onde está cada item e o que falta, está velho ou inconsistente.
- `numbers/`: `cap-table.json`, o cap table que a calculadora de rodada lê, e modelos datados (`AAAA-MM-DD-model.csv`).
- `decisions/AAAA-MM-DD-<slug>.md`: a pergunta, as opções, a escolha e o porquê, o resultado esperado, os critérios de parada (que evidência, até que data, reverte a decisão) e uma linha `Review: AAAA-MM-DD · open`, cujo status vira `held`, `changed` ou `stopped` quando um check-in a testa.
- `check-ins/AAAA-MM-DD.md`: o que andou, o que travou e uma linha `Assignment: <ação> · due <AAAA-MM-DD> · open`, marcada `done` quando concluída.
- `raw/AAAA-MM-DD-<fonte>-<descritor>.<ext>`: material como foi recebido (e-mails, feedback, notas de conversa, exportações), nunca editado. Frontmatter `status: raw` ou `distilled`, e `distilled_to:` listando os arquivos do registro gerados a partir dele; cada um deles cita o original numa linha `source:`.

## Regras

- `company.md`, `founder.md`, `insights.md`, `objections.md`, `data-room.md` e os arquivos de pessoas dizem o que é verdade agora. Um fato alterado substitui a linha que o continha. `## Histórico` recebe uma linha datada só em pontos de virada, como uma rodada fechando, um pivô ou um financiador dizendo não.
- O que aconteceu numa data tem seu próprio arquivo datado.

## Onde este projeto difere

Quando o AGENTS.md do projeto diz onde ficam pessoas, decisões ou originais, as regras dele valem. Registre cada diferença aqui.

- Títulos de seção em pt-BR (regra de idioma do AGENTS.md): Negócio, Estágio, Métricas, Runway, O pedido, Documentos, Histórico.
