---
topic: SaaS B2B brasileiros candidatos a Keycloak gerenciado
type: market
decision: Com quem fazer as 10 conversas de validação até 2027-01-17
preset: standard
created: 2026-12-06T23:12
---

- (decision) Plano aprovado: dimensões (1) empresas candidatas por setor, (2) dores públicas Auth0/Keycloak no BR, (3) concorrência local; breadth-first, 3 pesquisadores (saúde+jurídico; financeiro+RH; educação+horizontais+vagas); standard, validation normal, red team off, sem workflow.
- (decision) Ajuste de divisão: A = saúde, jurídico, educação; B = financeiro, RH, SaaS horizontais; C = vagas (Keycloak/Auth0/SAML) + dores públicas + concorrência local. Cada pesquisador faz até 2 rodadas internas.
- (event) Rodada 1 concluída: digests candidatos-r1-1 (saúde/jurídico/educação, 4 candidatas, fraco), candidatos-r1-2 (horizontais, 7 candidatas com SSO público), sinais-r1-3 (vagas fracas, sem dores públicas BR, concorrência local).
- (event) Achado: Magalu Cloud oferece ID Magalu (SSO OIDC) desde abr/2024; afeta a rota 'serviço dentro de uma nuvem'.
- (source) Lote candidatos-r1-1: Startups.com.br (Layers), netLex Zendesk/GetApp, Udemy Business (Konviva), docs VOA Health.
- (source) Lote candidatos-r1-2: centrais de ajuda Octadesk, Projuris, Clicksign, ZapSign, D4Sign, Blip; preços Pipefy e Clicksign.
- (source) Lote sinais-r1-3: TheirStack, Gupy, CNCF IFTM, TabNews, dev.to, Zitadel, WorkOS blog, TI Inside, Baguete, Skycloak, Cloud-IAM, Phase Two, Bare.ID.
- (source) Lote verificacao-r1: ZapSign, D4Sign, Gupy, netLex (403), netLex site, Baguete.
- (claim) ref=[1] status=verified class=signal pub=2025-10 — Octadesk oferece SSO (OpenID e SAML) só no plano Enterprise personalizado
- (claim) ref=[2] status=verified class=signal pub=2026-12 — Projuris Empresas vende SSO à parte, ativado manualmente em ~5 dias úteis
- (claim) ref=[3] status=verified class=signal pub=2026-12 — Clicksign lista SSO nos planos e documenta renovação de certificado SAML
- (claim) ref=[4] status=verified class=signal pub=2026-12 — ZapSign oferece SSO SAML só em plano personalizado
- (claim) ref=[5] status=verified class=signal pub=2026-12 — D4Sign documenta SSO SAML 2.0 com Okta
- (claim) ref=[6] status=verified class=pricing pub=2026-12 — Pipefy inclui SSO só no plano Enterprise
- (claim) ref=[8] status=unverified class=signal pub=2026-12 — netLex documenta SSO via SAML 2.0 ou LDAP (página 403)
- (claim) ref=[10] status=verified class=signal pub=2026-12 — Gupy vende SSO SAML como recurso contratado, com Keycloak como IdP do cliente
- (claim) ref=[13] status=unverified class=signal pub=2026-12 — TheirStack: 164 empresas brasileiras com Keycloak no stack (inferido)
- (claim) ref=[14] status=verified class=competitor pub=2024-04 — Magalu Cloud lançou ID Magalu (SSO OIDC, grátis até 5 apps e 10 mil contas)
- (claim) ref=[16] status=unverified class=pricing pub=2026-12 — Skycloak vende Keycloak gerenciado a partir de US$29/mês por cluster
- (event) Relatório montado: 10 candidatas, 5 com stack Keycloak inferido; 8 afirmações verificadas, 3 não verificadas.
