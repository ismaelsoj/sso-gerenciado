# Digest r1-3: sinais de demanda, dores públicas e concorrência local (Keycloak gerenciado no Brasil)

- Data de acesso: 2026-12-06
- Escopo: (A) vagas, (B) dores públicas, (C) concorrência local
- Esforço: 2 rodadas, 14 chamadas de pesquisa (11 buscas, 2 leituras de página), cerca de 11 fontes distintas usadas
- Resultado geral: **fraco em (A) e (B), razoável em (C)**. As buscas curtas na web aberta trouxeram poucas vagas com data e pouquíssimos relatos brasileiros em primeira pessoa. Os achados abaixo são o que de fato apareceu nesta execução. Nada foi completado com memória.

> Legenda de confiança: **alta** = página aberta e lida nesta execução; **média** = vista apenas no trecho ou resumo do resultado de busca; **baixa** = sinal indireto, como dado de stack inferido por terceiros, ou empresa e localização não confirmadas.

## Candidatas (vagas)

Nenhuma vaga datada de SaaS B2B brasileiro com 10 a 200 funcionários citando Keycloak, Auth0, SAML, OIDC ou IAM foi confirmada nesta execução. A tabela reúne os sinais mais próximos. A maioria vem de stack inferido pelo TheirStack, não de vaga aberta. Todos precisam ser validados antes de virar convite para entrevista.

| Empresa | Setor | Vaga / tecnologia citada | Data da vaga | URL | Confiança |
|---|---|---|---|---|---|
| GeekHunter | "Embedded Software Products" segundo o TheirStack; é plataforma de recrutamento tech, a verificar | Keycloak no stack (inferido pelo TheirStack), 62 funcionários | não informado (não é vaga) | https://theirstack.com/es/technology/keycloak/br | baixa |
| Vegamonitoramento | IT Services and IT Consulting | Keycloak no stack (TheirStack), 47 funcionários | não informado | https://theirstack.com/es/technology/keycloak/br | baixa |
| Lyncas | IT Services and IT Consulting (provável software house, fora do perfil SaaS) | Keycloak no stack (TheirStack), 140 funcionários | não informado | https://theirstack.com/es/technology/keycloak/br | baixa |
| UDS Tecnologia | IT Services and IT Consulting (provável software house) | Keycloak no stack (TheirStack), 191 funcionários, receita de "$5M" | não informado | https://theirstack.com/es/technology/keycloak/br | baixa |
| MK Solutions | IT Services and IT Consulting (software para provedores, a verificar) | Keycloak no stack (TheirStack), 243 funcionários, um pouco acima da faixa | não informado | https://theirstack.com/es/technology/keycloak/br | baixa |
| Gupy | SaaS B2B de RH | Não é vaga. É página de integração: SSO SAML com Keycloak como IdP, e o recurso "SAML - SSO" precisa ser comprado se não estiver ativo | não informado | https://www.gupy.io/integracao/keycloack-login-unico-saml | média (provavelmente acima de 200 funcionários, porte não verificado) |
| Empregador não identificado (via Jobgether/Lever) | não informado | "Pessoa Desenvolvedora Back-end Java Especialista": integrações com Keycloak, Auth0 e Okta, IdP e Authorization Server | não informado | https://jobs.lever.co/jobgether/869680e8-d7f1-4dee-b973-e7ba223fe3ee | baixa (agregador, empresa oculta) |

Observações:
- O TheirStack diz ter **164 empresas brasileiras** com Keycloak no stack, mas a página só mostrou 10. A lista completa pode render candidatas, e isso exige acesso à plataforma.
- **Excluídas da lista** por serem gigantes ou fora do perfil: Mercado Libre (vaga 100% remota pedindo Keycloak, realms, clients, mappers e OAuth 2.0 com PAR, JAR e DCR, vista só no resumo de busca de br.indeed.com), IBM (vagas de engenharia do núcleo do Keycloak), FCamara e act digital (consultorias grandes), Applaudo Studios (empresa estrangeira).

## Dores públicas

- **Gupy (SaaS B2B de RH)**: o cliente corporativo precisa de SSO SAML e a Gupy vende isso como recurso pago, com Keycloak como IdP documentado. Isso mostra que clientes enterprise brasileiros pedem SSO aos fornecedores SaaS e que o SSO vira item de upsell. O que fizeram: implementaram SAML e cobram à parte. URL: https://www.gupy.io/integracao/keycloack-login-unico-saml. Data: não informada.
- **IFTM (instituto federal, setor público)**: adotou Keycloak para SSO e integração com gov.br, com a configuração gerenciada via Terraform "for versioning, reproducibility, and safer change management". O que fizeram: self-hosted com IaC. Não é SaaS B2B, mas mostra o custo operacional de manter o Keycloak. URL: https://www.cncf.io/case-studies/iftm/. Data: não informada. Visto só no resumo de busca.
- **Autor no TabNews (perfil "Nilzao")**: discussão sobre construir um "bloco" de autenticação, roles, planos e cobrança para SaaS. Indica a dor de reconstruir auth em cada SaaS. O que fizeram: não verificado, o post não foi aberto. URL: https://www.tabnews.com.br/Nilzao/268e0401-92e7-42a0-a90c-7a21e0658064. Data: não informada.
- **Custo do Auth0 com Keycloak como alternativa (autor não confirmado como brasileiro)**: artigo opinativo no dev.to cujo título defende trocar o Auth0 pelo Keycloak para "cortar custos de identidade em 60% em apps B2B". O que fizeram: migração para Keycloak, segundo o título. URL: https://dev.to/johalputt/opinion-why-you-should-ditch-auth0-for-keycloak-25-cutting-identity-costs-by-60-for-b2b-apps-3nea. Data: não informada. Só o título foi visto.
- **Atrito de migração do Auth0 (global)**: o guia da Zitadel diz que exportar hashes de senha do Auth0 exige ticket de suporte com aprovação. Um guia (ossalt.com) diz que as senhas não migram, e outro (Skycloak) diz que migram em bcrypt, o que é contraditório. URLs: https://zitadel.com/docs/guides/migrate/sources/auth0-guide, https://ossalt.com/guides/how-to-migrate-from-auth0-to-keycloak-2026, https://skycloak.io/blog/migrate-auth0-to-keycloak-step-by-step/. Data: não informada.
- **Preço do WorkOS (fonte do próprio WorkOS, global)**: uma comparação de provedores de SSO reconhece que o preço do WorkOS "pode se tornar desafiador" para SaaS B2B em crescimento. URL: https://workos.com/blog/the-best-saml-providers-for-b2b-saas-in-2025. Data: 2025, pelo slug. Visto só no resumo de busca.

## Concorrência local

- **Magalu Cloud: ID Magalu e Turia IAM**. Lançados em 16/04/2024. O ID Magalu é autenticação com SSO para sites e apps de terceiros, "implementa o padrão OIDC (Open ID Connect)" e tem plano gratuito para até 5 aplicações e 10.000 contas ativas. O Turia IAM é IAM como serviço para o workforce, controlando acesso a Google Workspace, Office 365, TOTVS e SAP, e "já administra cerca de 270 mil identidades". O artigo não menciona SAML para o cliente nem tokens machine-to-machine. **Conclusão: a principal nuvem brasileira oferece identidade/auth como serviço desde 2024**, embora o foco aparente seja login de consumidor (ID Magalu) e IAM corporativo interno (Turia). URL: https://tiinside.com.br/16/04/2024/magalu-cloud-lanca-produtos-de-armazenamento-e-seguranca/. Data: 2024-04-16. Fonte complementar: https://www.baguete.com.br/noticias/magalu-cloud-lanca-tres-primeiros-servicos.
- **Skycloak**: Keycloak gerenciado, com site em português. Segundo o resumo de busca, custa a partir de US$ 29 por mês por cluster, o plano Business sai a US$ 599 por mês, e o SLA vai de 99,9% a 99,99%. Também publica guias de migração do Auth0. A sede e a presença de dados no Brasil não foram confirmadas. URLs: https://skycloak.io/pt/, https://skycloak.io/pt/pricing/, https://skycloak.io/pt/solutions/managed-keycloak/. Data: não informada.
- **Cloud-IAM**: Keycloak gerenciado "Consulting Included", com consultoria (instalação, extensões, treinamento), SLA de 99,95% e plantão 24/7, segundo o resumo. Presença no Brasil não verificada. URLs: https://www.cloud-iam.com/consulting, https://www.cloud-iam.com/support. Data: não informada.
- **Phase Two**: hospedagem de Keycloak e suporte 24/7/365, segundo o resumo de busca da página no G2. Presença no Brasil não verificada. URL: https://www.g2.com/products/phase-two/discuss.
- **Bare.ID**: consultoria em Keycloak (arquitetura, migração, extensões). Presença no Brasil não verificada. URL: https://www.bare.id/en/keycloak-consulting.
- **Hostinger Brasil, Cloudzy e Elestio**: VPS com Keycloak instalado em um clique ou hospedagem de apps. É infraestrutura sem operação especializada. A Cloudzy custa a partir de cerca de US$ 2,48 por mês. URLs: https://www.hostinger.com/br/applications/keycloak, https://cloudzy.com/pt/marketplace/keycloak/, https://docs.elest.io/books/keycloak/page/migrating-from-another-iam-provider-to-keycloak.
- **Consultorias brasileiras vendendo suporte ou hospedagem de Keycloak**: nenhuma foi encontrada nesta execução. Ver "Procurado e não encontrado".

## Afirmações

- {claim: "O TheirStack lista 164 empresas no Brasil com Keycloak no stack; entre as 10 visíveis estão GeekHunter (62 func.), Vegamonitoramento (47), Lyncas (140), UDS Tecnologia (191) e MK Solutions (243)", source: https://theirstack.com/es/technology/keycloak/br, publisher: TheirStack, pub_date: "não informado", accessed: 2026-12-06, confidence: média (página aberta; dado inferido pelo publicador), class: signal}
- {claim: "A Gupy oferece SSO SAML com Keycloak como IdP, e o recurso 'SAML - SSO' precisa ser adquirido se não estiver disponível", source: https://www.gupy.io/integracao/keycloack-login-unico-saml, publisher: Gupy, pub_date: "não informado", accessed: 2026-12-06, confidence: média (resumo de busca), class: signal}
- {claim: "Uma vaga (empregador oculto, via Jobgether) pede integração com Keycloak, Auth0 e Okta e o projeto de IdP e Authorization Server", source: https://jobs.lever.co/jobgether/869680e8-d7f1-4dee-b973-e7ba223fe3ee, publisher: Jobgether/Lever, pub_date: "não informado", accessed: 2026-12-06, confidence: baixa, class: signal}
- {claim: "A Magalu Cloud lançou ID Magalu (SSO, OIDC, grátis até 5 apps e 10 mil contas ativas) e Turia IAM (IAM corporativo, cerca de 270 mil identidades)", source: https://tiinside.com.br/16/04/2024/magalu-cloud-lanca-produtos-de-armazenamento-e-seguranca/, publisher: TI Inside, pub_date: 2024-04-16, accessed: 2026-12-06, confidence: alta, class: competitor}
- {claim: "A matéria de lançamento do ID Magalu não menciona SAML nem machine-to-machine", source: https://tiinside.com.br/16/04/2024/magalu-cloud-lanca-produtos-de-armazenamento-e-seguranca/, publisher: TI Inside, pub_date: 2024-04-16, accessed: 2026-12-06, confidence: alta (ausência no artigo, não na documentação), class: competitor}
- {claim: "A Skycloak vende Keycloak gerenciado com site em PT, a partir de US$ 29/mês por cluster, e plano Business a US$ 599/mês", source: https://skycloak.io/pt/pricing/, publisher: Skycloak, pub_date: "não informado", accessed: 2026-12-06, confidence: média (resumo de busca), class: competitor}
- {claim: "A Cloud-IAM vende Keycloak gerenciado com consultoria incluída e SLA de 99,95%", source: https://www.cloud-iam.com/consulting, publisher: Cloud-IAM, pub_date: "não informado", accessed: 2026-12-06, confidence: média, class: competitor}
- {claim: "O IFTM usa Keycloak para SSO e gov.br, com configuração via Terraform", source: https://www.cncf.io/case-studies/iftm/, publisher: CNCF, pub_date: "não informado", accessed: 2026-12-06, confidence: média, class: pain}
- {claim: "Exportar hashes de senha do Auth0 exige ticket de suporte com aprovação", source: https://zitadel.com/docs/guides/migrate/sources/auth0-guide, publisher: Zitadel, pub_date: "não informado", accessed: 2026-12-06, confidence: média, class: pain}
- {claim: "Há um artigo opinativo defendendo trocar o Auth0 pelo Keycloak para cortar 60% do custo de identidade em apps B2B", source: https://dev.to/johalputt/opinion-why-you-should-ditch-auth0-for-keycloak-25-cutting-identity-costs-by-60-for-b2b-apps-3nea, publisher: DEV Community, pub_date: "não informado", accessed: 2026-12-06, confidence: baixa (só o título visto; nacionalidade do autor desconhecida), class: pain}
- {claim: "O Mercado Libre anuncia vaga remota exigindo Keycloak e OAuth 2.0/OIDC em produção (excluído das candidatas por ser gigante)", source: https://br.indeed.com/q-java-backend-vagas.html?start=130, publisher: Indeed Brasil, pub_date: "não informado", accessed: 2026-12-06, confidence: baixa (resumo de agregador), class: signal}

## Pistas

- **Lista completa do TheirStack (164 empresas BR com Keycloak)**: filtrar por "Software Development" e 10 a 200 funcionários. É a fonte mais promissora de candidatas.
- **Páginas de integração SSO de SaaS brasileiros** (modelo Gupy): buscar "login único SAML" ou "SSO corporativo" em sites de SaaS B2B brasileiros. Quem documenta SSO pago tem a dor e pode ser candidata ou referência de preço.
- **Gupy, Programathor, Trampos e LinkedIn direto**: as buscas pela web aberta não indexam bem as vagas da Gupy. Vale buscar dentro das plataformas por "Keycloak", "SSO", "SAML" e "IAM".
- **Magalu Cloud**: ler a documentação do ID Magalu (docs.magalu.cloud) para confirmar se há SAML, client credentials ou M2M e enterprise SSO multi-tenant. Isso define se é concorrente direto ou adjacente.
- **Post no TabNews (Nilzao)**: abrir e ler os comentários. Pode trazer devs brasileiros discutindo Auth0, Clerk ou Keycloak.
- **Hospedagem de dados**: verificar se Skycloak e Cloud-IAM oferecem região no Brasil (São Paulo). A LGPD e a residência de dados podem ser um diferencial local.

## Procurado e não encontrado

- Vagas **datadas** (últimos 12 meses) de SaaS B2B brasileiro de 10 a 200 funcionários citando Keycloak, Auth0, SAML ou OIDC: nenhuma confirmada. As buscas "vaga Keycloak desenvolvedor SaaS", "Keycloak gupy vaga", "vaga SAML OIDC SaaS B2B" e "vaga desenvolvedor Keycloak remoto 2026" devolveram agregadores, vagas de gigantes ou conteúdo de fornecedores.
- Relatos brasileiros em primeira pessoa sobre **custo do Auth0, Clerk ou WorkOS**: nenhum. "Auth0 caro migração" e "migramos Auth0 para Keycloak" só trouxeram guias de fornecedores.
- Relatos brasileiros sobre **dificuldade de operar ou customizar o Keycloak**: nenhum. "Keycloak em produção dificuldades" só trouxe documentação oficial, e "Keycloak TabNews" não trouxe nada.
- **Consultorias brasileiras** vendendo suporte ou hospedagem de Keycloak: nenhuma apareceu em "Keycloak gerenciado Brasil" nem em "consultoria Keycloak suporte hospedagem".
- **Locaweb e outras nuvens brasileiras** com serviço de identidade: não pesquisado por falta de orçamento. A ausência não foi verificada.
- Presença no Brasil (entidade, time ou região de dados) de Skycloak, Cloud-IAM, Phase Two e Bare.ID: não confirmada.
