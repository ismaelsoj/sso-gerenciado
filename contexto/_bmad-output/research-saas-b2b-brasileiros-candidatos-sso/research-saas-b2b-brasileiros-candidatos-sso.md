---
title: 'market research: SaaS B2B brasileiros candidatos a Keycloak gerenciado'
type: 'market'
topic: 'SaaS B2B brasileiros candidatos a Keycloak gerenciado (SSO enterprise, M2M)'
decision: 'Com quem fazer as 10 conversas de validação até 2027-01-17'
source: 'run'
status: complete
preset: 'standard'
validation: 'normal'
created: '2026-12-06'
updated: '2026-12-06'
claims_verified: 8
claims_unverified: 3
---

# Pesquisa de mercado: SaaS B2B brasileiros candidatos a Keycloak gerenciado

**Decisão que esta pesquisa apoia:** com quem fazer as 10 conversas de validação até 2027-01-17.

## Resumo executivo

**O que a evidência diz para fazer:** começar as conversas por SaaS B2B brasileiros que já vendem SSO enterprise, sobretudo os de assinatura eletrônica e gestão jurídica, e por empresas que operam Keycloak no próprio stack. Os primeiros são bons para a pergunta "construíram ou compraram, e quanto custa manter". Os segundos, para a premissa central (L-1): quanto dói operar Keycloak.

1. **SSO enterprise já é recurso vendido à parte no Brasil.** Octadesk [1], ZapSign [4] e Pipefy [6] só o liberam em plano Enterprise ou personalizado. A Projuris o vende separado e ativa à mão em cerca de 5 dias úteis [2]. A Gupy cobra o recurso SAML à parte [10]. Isso confirma demanda de SSO dos clientes corporativos, não demanda pelo seu produto.
2. **Nenhuma candidata diz publicamente o que usa por baixo** (próprio, Auth0, WorkOS, Keycloak). Não há relatos brasileiros públicos de dor com custo do Auth0 ou operação do Keycloak. A ausência é um achado: a dor, se existe, só aparece em conversa.
3. **A rota "serviço dentro de uma nuvem" não é espaço vazio:** a Magalu Cloud lançou o ID Magalu (SSO com OIDC, grátis até 5 apps e 10 mil contas) em abril de 2024 [14][15].

**Maior ressalva:** a amostra é pequena e enviesada para empresas que os pesquisadores já suspeitavam ter SSO; porte em funcionários não foi confirmado para nenhuma candidata, e algumas podem pertencer a grupos grandes com time de identidade próprio.

## Empresas candidatas

| # | Empresa | Setor | Sinal público | Confiança |
|---|---|---|---|---|
| 1 | Projuris Empresas | Gestão jurídica corporativa | SSO (OAuth e SAML) vendido à parte, ativado manualmente em ~5 dias úteis [2] | alta |
| 2 | Octadesk | Atendimento/helpdesk | SSO (OpenID e SAML) só no Enterprise personalizado [1] | alta |
| 3 | Clicksign | Assinatura eletrônica | SSO listado nos planos; documentação de renovação de certificado SAML [3] | alta (plano exato: baixa) |
| 4 | ZapSign | Assinatura eletrônica | SSO SAML só em plano personalizado [4] | alta |
| 5 | D4Sign | Assinatura eletrônica | SSO SAML 2.0 com Okta documentado [5] | alta |
| 6 | netLex | Gestão de contratos (legaltech brasileira) [9] | SSO via SAML 2.0 ou LDAP, visto só em resumo de busca (página deu 403) [8] | média |
| 7 | Pipefy | Workflow | SSO só no Enterprise [6]; porte provavelmente acima do perfil (não verificado) | alta para o sinal |
| 8 | Blip (STILINGUE) | Conversacional | Documentação SSO SAML [7]; provavelmente grande demais (não verificado) | média |
| 9 | Layers Education | Edtech B2B | Oferece SSO às escolas [11]; pode ser concorrente ou parceira | média |
| 10 | Konviva | LMS corporativo | SSO SAML na integração com Udemy Business, visto só em resumo [12] | baixa |

**Operam Keycloak (para L-1, segundo stack inferido pelo TheirStack [13], confiança baixa):** GeekHunter (62 funcionários), Vegamonitoramento (47), Lyncas (140), UDS Tecnologia (191), MK Solutions (243). Lyncas e UDS parecem software houses, fora do perfil SaaS, mas servem para a pergunta de operação.

**Fora do perfil:** Gupy (provável porte grande; útil como referência de SSO pago com Keycloak do lado do cliente [10]), Mercado Libre, IBM, consultorias grandes.

**Lacunas:** nenhuma candidata confirmada em saúde, finanças ou RH; nenhuma vaga datada de SaaS do perfil citando Keycloak ou Auth0.

## Dores públicas

Nenhum relato brasileiro em primeira pessoa sobre custo do Auth0, Clerk ou WorkOS, nem sobre operar Keycloak. O mais próximo: o IFTM, instituto federal, opera Keycloak próprio gerenciado com Terraform [20]; um artigo opinativo (autor não confirmado como brasileiro) defende trocar Auth0 por Keycloak para cortar custos em apps B2B [18]; o próprio WorkOS admite que seu preço pode pesar para SaaS B2B em crescimento [19]. Confiança baixa a média.

## Concorrência local

- **Magalu Cloud:** ID Magalu (SSO com OIDC, plano gratuito de 5 apps e 10 mil contas) e Turia IAM (IAM corporativo interno), desde abril de 2024 [14][15]. As matérias não mencionam SAML nem M2M; falta checar a documentação atual.
- **Keycloak gerenciado estrangeiro:** Skycloak (site em português, a partir de US$ 29/mês por cluster, visto só em resumo [16]), Cloud-IAM (com consultoria e plantão 24/7 [17]), Phase Two e Bare.ID. Presença ou região de dados no Brasil não confirmada.
- **VPS com Keycloak pré-instalado** (Hostinger, Cloudzy, Elestio): infraestrutura sem operação especializada.
- Nenhuma consultoria brasileira vendendo hospedagem ou suporte de Keycloak foi encontrada.

## Insights cruzados

- **O SSO é upsell no Brasil, e quem vende parece operar à mão.** Ativação manual em dias [2] e documentação de renovação de certificado SAML [3] sugerem custo operacional por cliente enterprise. Isso é uma inferência, não um fato; é exatamente o que L-1 e L-2 do roteiro testam.
- **O concorrente local mais próximo mira outro público.** O ID Magalu foca login de consumidor com OIDC; o espaço "SSO enterprise SAML + M2M para SaaS B2B" parece menos atendido localmente, mas os estrangeiros (WorkOS, Skycloak) já servem o Brasil pela internet.

## Recomendações

1. **Primeiros convites:** Projuris Empresas, Octadesk, Clicksign, ZapSign e D4Sign, por sinal público forte e verificado. Alimenta "Who to talk to" do roteiro. Confiança alta no sinal, baixa no porte.
2. **Para a premissa L-1 (operação):** recrutar pelo post nas comunidades de devs e, em paralelo, testar Vegamonitoramento e GeekHunter (stack Keycloak inferido, confiança baixa).
3. **Antes de decidir a rota "nuvem":** ler a documentação atual do ID Magalu para saber se há SAML e M2M.

## Questões em aberto

- Porte e grupo econômico de cada candidata (LinkedIn, páginas "sobre"): define se têm time de identidade próprio.
- O que cada uma usa por baixo do SSO: só a conversa responde.
- Lista completa das 164 empresas com Keycloak do TheirStack: exige acesso à plataforma.
- Saúde, finanças e RH: buscar OAuth client credentials nas documentações de API (Asaas, iugu, Vindi, Kobana) e nomes como Feegow, Memed, Qulture.Rocks.

## Fontes

| [n] | Sustenta | Publicador | Publicação | Acesso | Confiança |
|---|---|---|---|---|---|
| [1] | SSO do Octadesk só no Enterprise | [Octadesk](https://help.octadesk.com/a/como-ativo-e-configuro-a-autenticacao-unica-sso-para-fazer-login) | 2025-10-28 | 2026-12-06 | alta |
| [2] | SSO da Projuris à parte, ~5 dias úteis | [Projuris](https://centraldeajuda.projuris.com.br/space/PE/528142/Acesso+via+SSO+no+Projuris+Empresas) | não informada | 2026-12-06 | alta |
| [3] | SSO nos planos da Clicksign; certificado SAML | [Clicksign](https://www.clicksign.com/planos) | não informada | 2026-12-06 | alta |
| [4] | SSO SAML da ZapSign em plano personalizado | [ZapSign](https://clients.zapsign.com.br/en/help/sso-implementation-in-azure-microsoft) | não informada | 2026-12-06 | alta |
| [5] | SSO SAML 2.0 da D4Sign com Okta | [D4Sign](https://ajuda.d4sign.com.br/criando-aplicativo-sso-no-okta) | não informada | 2026-12-06 | alta |
| [6] | SSO da Pipefy só no Enterprise | [Pipefy](https://www.pipefy.com/pt-br/pricing/) | não informada | 2026-12-06 | alta |
| [7] | SSO SAML do STILINGUE | [Blip](https://help.blip.ai/hc/en-us/articles/18560601486103-SSO-STILINGUE) | não informada | 2026-12-06 | média |
| [8] | SSO SAML/LDAP do netLex | [netLex (Zendesk)](https://netlex.zendesk.com/hc/en-us/articles/4403230406679-Single-Sign-On-SSO-Configuration) | não informada | 2026-12-06 | média (403) |
| [9] | netLex é legaltech brasileira | [netLex](https://netlex.io/en/) | não informada | 2026-12-06 | alta |
| [10] | Gupy vende SSO SAML; Keycloak como IdP do cliente | [Gupy](https://www.gupy.io/integracao/keycloack-login-unico-saml) | não informada | 2026-12-06 | alta |
| [11] | Layers oferece SSO às escolas | [Startups.com.br](https://startups.com.br/negocios/edtech/layers-se-une-a-clever-para-apoiar-escolas-e-edtechs-latinas/) | 2025-03-20 | 2026-12-06 | alta |
| [12] | Konviva usa SAML 2.0 com Udemy Business | [Udemy Business](https://business.udemy.com/partners-and-integrations/konviva/) | não informada | 2026-12-06 | baixa |
| [13] | Empresas brasileiras com Keycloak no stack | [TheirStack](https://theirstack.com/es/technology/keycloak/br) | não informada | 2026-12-06 | baixa (inferido) |
| [14] | Lançamento do ID Magalu e Turia IAM | [TI Inside](https://tiinside.com.br/16/04/2024/magalu-cloud-lanca-produtos-de-armazenamento-e-seguranca/) | 2024-04-16 | 2026-12-06 | alta |
| [15] | ID Magalu: SSO, OIDC, plano gratuito | [Baguete](https://www.baguete.com.br/noticias/magalu-cloud-lanca-tres-primeiros-servicos) | 2024-04-17 | 2026-12-06 | alta |
| [16] | Preço do Skycloak | [Skycloak](https://skycloak.io/pt/pricing/) | não informada | 2026-12-06 | média |
| [17] | Cloud-IAM com consultoria e 24/7 | [Cloud-IAM](https://www.cloud-iam.com/consulting) | não informada | 2026-12-06 | média |
| [18] | Opinião: trocar Auth0 por Keycloak corta custos | [dev.to](https://dev.to/johalputt/opinion-why-you-should-ditch-auth0-for-keycloak-25-cutting-identity-costs-by-60-for-b2b-apps-3nea) | não informada | 2026-12-06 | baixa |
| [19] | Preço do WorkOS pode pesar para SaaS B2B | [WorkOS](https://workos.com/blog/the-best-saml-providers-for-b2b-saas-in-2025) | 2025 | 2026-12-06 | baixa |
| [20] | IFTM opera Keycloak com Terraform | [CNCF](https://www.cncf.io/case-studies/iftm/) | não informada | 2026-12-06 | média |

## Mapa de validade

Calculado pelo `recon_kit.py staleness` (sinais e preços: 3 meses). Páginas sem data usam a data de acesso.

| Afirmação | Reverificar em |
|---|---|
| [14][15] Plano gratuito do ID Magalu (dado de 2024) | vencido; checar a documentação atual |
| [1] SSO do Octadesk só no Enterprise (página de 2025-10) | vencido; reconfirmar antes do contato |
| [2][3][4][6][16] Sinais e preços lidos em 2026-12-06 | 2027-03-06 |

A reverificação mais antiga já venceu: o plano gratuito do ID Magalu.
