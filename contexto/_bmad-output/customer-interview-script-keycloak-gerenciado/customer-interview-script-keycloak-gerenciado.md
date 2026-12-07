---
title: "Roteiro de entrevistas: SSO enterprise em SaaS B2B brasileiros"
template: customer-interview-script
version: 1.2.0
status: draft
created: "2026-12-06"
updated: "2026-12-06"
sources:
  - company/company.md
  - company/founder.md
  - _bmad-output/forge-keycloak-gerenciado/forge-keycloak-gerenciado.md
  - _bmad-output/research-saas-b2b-brasileiros-candidatos-sso/digests/
---

# Roteiro de entrevistas: SSO enterprise em SaaS B2B brasileiros

## O que aprender
- **L-1:** quão complexo é, para o cliente, operar e manter Keycloak ou SSO próprio (upgrades, alta disponibilidade, incidentes, horas do time)? Muda: dor recorrente de operação sustenta o "gerenciado"; operação tranquila mata a ideia.
- **L-2:** SaaS B2B que oferece SSO aos clientes construiu ou comprou (Auth0, WorkOS, Keycloak, Cognito)? Muda: se construíram e não sofrem, a cunha morre.
- **L-3:** Quem paga por SSO enterprise ou M2M já tentou trocar por causa do custo? Muda: sem tentativa de troca, preço não é a dor.
- Fora do escopo: a premissa mais arriscada para o Ismael (a própria capacidade de operar o serviço para vários clientes) é testada por protótipo técnico, não por entrevista.

## Com quem conversar
- CTO, tech lead ou head de engenharia de SaaS B2B brasileiro que vende para empresas médias ou grandes; e devs ou SREs que operam Keycloak ou SSO próprio em produção.
- Canal principal: post nas comunidades de devs de que o Ismael participa, perguntando sobre experiências passadas (sem apresentar a ideia), e convidando para conversas de 20 minutos. Secundário: LinkedIn frio para os alvos da pesquisa.
- Triagem: "Algum cliente pediu login com o IdP corporativo (Azure AD, Google, Okta) no último ano?" e "Você decide ou executa a autenticação do produto?".
- Quantidade: 10 conversas até 2027-01-17. [ASSUMPTION: critério ainda não confirmado]
- Primeiros alvos (pesquisa, sinal público de SSO): Octadesk, Projuris Empresas, Clicksign, ZapSign, D4Sign, netLex. Fonte: `_bmad-output/research-saas-b2b-brasileiros-candidatos-sso/digests/`.

## O que conta como sinal
- **Forte:** já paga por Auth0, WorkOS, Clerk ou similar e reclama do valor; mantém Keycloak próprio e relata incidente ou horas de operação recentes; apresenta um colega; aceita mostrar como configura SSO hoje.
- **Fraco:** "seria legal", "eu usaria", elogio à ideia, interesse sem caso concreto.
- **Demanda:** 3 ou mais entrevistas com sinal forte, de 10. [ASSUMPTION: critério ainda não confirmado]

## Abertura
"Estou pesquisando como SaaS B2B brasileiros resolvem o login corporativo dos clientes. Não estou vendendo nada. Topa 20 minutos sobre como vocês fazem isso hoje?"

## Perguntas
1. Me conta da última vez que um cliente pediu SSO. O que aconteceu?
2. Como vocês implementaram? Quem fez e quanto tempo levou?
3. O que vocês usam hoje para autenticação? Por que escolheram isso na época?
4. Quanto custa hoje: licença, infraestrutura e horas do time?
5. Qual foi o último problema de autenticação em produção? O que fizeram?
6. Na última integração por API com um cliente, como vocês emitiram as credenciais?
7. Já tentaram trocar a solução de autenticação? O que impediu?
8. Quem mais participa dessa decisão e desse custo?

## Aprofundamentos
- "O que aconteceu depois?"
- "Por que isso foi difícil?"
- "Quanto isso custou?"
- "Pode me mostrar?"
- Se falar do futuro ou elogiar: "Teve algum caso real recente? Me conta."

## Pedido de fechamento
- Indicação de outra pessoa que lida com o mesmo problema.
- Uma segunda conversa para ver como configuram SSO hoje.

## Anotações
- No mesmo dia: o que disse (citações à parte), o que fez, sinal forte ou fraco pela lista acima, próximo passo.
- Salvar em `company/raw/AAAA-MM-DD-entrevista-<empresa>.md` e levar à Nadia (INTAKE) para `company/insights.md`.
