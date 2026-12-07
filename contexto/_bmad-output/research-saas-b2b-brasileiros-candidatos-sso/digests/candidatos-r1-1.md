# Digest r1-1: SaaS B2B brasileiros candidatos a SSO gerenciado (Saúde, Jurídico, Educação)

Escopo: SaaS B2B de origem brasileira em saúde, jurídico e educação, com cerca de 10 a 200 funcionários e algum sinal público de demanda por SSO (SAML/OIDC), identidade federada ou tokens máquina a máquina.
Data de acesso de todas as fontes: 2026-12-06.
Orçamento usado: 15 chamadas de ferramenta (9 buscas, 3 leituras de página, 1 leitura que falhou com 403, 1 página não encontrada e esta escrita). O resultado é **ralo**: só 4 candidatas, e nenhuma com porte em funcionários confirmado nesta rodada.

## Candidatas

| Empresa | Setor | O que vende / para quem | Porte (se publicado, com fonte) | Sinal público | URL da evidência | Data de acesso (2026-12-06) | Confiança (alta/média/baixa) |
|---|---|---|---|---|---|---|---|
| netLex | Jurídico (CLM, gestão de contratos) | Plataforma de ciclo de vida de contratos para empresas ("leading companies", segundo a listagem do GetApp) | Não publicado nas fontes vistas | A central de ajuda documenta configuração de SSO via **SAML 2.0 ou LDAP**, com metadados SAML em Settings > Single Sign-On e login "conta corporativa" separado do login com senha | https://netlex.zendesk.com/hc/en-us/articles/4403230406679-Single-Sign-On-SSO-Configuration | 2026-12-06 | Alta para o sinal; **origem brasileira não verificada nesta rodada** (crença não confirmada) |
| Layers Education | Educação (edtech B2B para escolas) | SuperApp que unifica as ferramentas digitais de escolas, alunos e famílias, mais rostering automático. Ecossistema de mais de 4.000 edtechs | Mais de 1.600 instituições, 18 redes e mais de 800 mil alunos (alcance, não funcionários). Fundada em 2018 em São Caetano do Sul (SP). Fonte: Startups.com.br, 20/03/2025 | Oferece Single Sign-On (login único) às escolas, além de rostering e integração com a Clever | https://startups.com.br/negocios/edtech/layers-se-une-a-clever-para-apoiar-escolas-e-edtechs-latinas/ | 2026-12-06 | Média. É brasileira e tem sinal claro, mas, como hub de SSO, pode ser **concorrente ou parceira** e não cliente. Vale entrevistar como contraponto |
| Konviva | Educação (LMS/LXP corporativo) | LMS e LXP para treinamento corporativo, integrado à Udemy Business | Não publicado nas fontes vistas | Página de integração da Udemy Business citada nos resultados de busca: login único via **SAML 2.0** para automatizar a gestão de usuários. A leitura direta retornou 403 | https://business.udemy.com/partners-and-integrations/konviva/ | 2026-12-06 | Baixa a média (fonte de terceiro, visto só no resumo da busca). Origem brasileira não verificada nesta rodada |
| VOA Health | Saúde (healthtech B2B; a documentação cita TISS e SP/SADT) | Produto não confirmado. A documentação de API sugere integração com faturamento de convênios | Não publicado | Portal de documentação com páginas "Autenticação" (plugin) e "Chaves de API". Indica API pública com credenciais de aplicação (**chave de API, não OAuth client credentials confirmado**) | https://docs.voa.health/api-reference/autenticacao (404; a página sugeriu `api-reference/chaves-de-api` e `integracao/plugin/autenticacao`) | 2026-12-06 | Baixa |

## Afirmações

- {claim: "O netLex permite configurar SSO via SAML 2.0 ou LDAP e expõe metadados SAML em Settings > Single Sign-On", source: https://netlex.zendesk.com/hc/en-us/articles/4403230406679-Single-Sign-On-SSO-Configuration, publisher: netLex (central de ajuda Zendesk), pub_date: não informado, accessed: 2026-12-06, confidence: alta (resumo do resultado de busca; página não aberta diretamente), class: signal}
- {claim: "Usuários do netLex têm um único método de login. Contas criadas com senha netLex não podem ter SSO, e a conta é convertida para SSO automaticamente se o e-mail entrar via SSO", source: https://netlex.zendesk.com/hc/en-us/articles/1500002821802, publisher: netLex, pub_date: não informado, accessed: 2026-12-06, confidence: média (resumo de busca), class: signal}
- {claim: "Segundo o GetApp, o netLex é uma plataforma de ponta a ponta usada por grandes empresas para gerir o ciclo de vida de contratos", source: https://www.getapp.com/legal-law-software/legal-document-management/f/single-sign-on/, publisher: GetApp, pub_date: não informado, accessed: 2026-12-06, confidence: média, class: signal}
- {claim: "As escolas atendidas pela Layers terão acesso a funcionalidades como o Single Sign-On (SSO)", source: https://startups.com.br/negocios/edtech/layers-se-une-a-clever-para-apoiar-escolas-e-edtechs-latinas/, publisher: Startups.com.br, pub_date: 2025-03-20, accessed: 2026-12-06, confidence: alta, class: signal}
- {claim: "A Layers atende mais de 1.600 instituições, 18 redes e mais de 800 mil alunos, e foi fundada em 2018 em São Caetano do Sul (SP)", source: https://startups.com.br/negocios/edtech/layers-se-une-a-clever-para-apoiar-escolas-e-edtechs-latinas/, publisher: Startups.com.br, pub_date: 2025-03-20, accessed: 2026-12-06, confidence: alta, class: size}
- {claim: "A Layers Education captou R$ 11,2 mi (pelo título da matéria; corpo não lido)", source: https://startups.com.br/negocios/layers-education-levanta-r-112-mi-para-unificar-tecnologias-educacionais, publisher: Startups.com.br, pub_date: não informado, accessed: 2026-12-06, confidence: baixa (só o slug da URL foi visto), class: size}
- {claim: "A Konviva usa login único via SAML 2.0 para automatizar a gestão de usuários na integração com a Udemy Business", source: https://business.udemy.com/partners-and-integrations/konviva/, publisher: Udemy Business, pub_date: não informado, accessed: 2026-12-06, confidence: baixa (página retornou 403; afirmação vinda do resumo da busca), class: signal}
- {claim: "O portal de docs da VOA Health tem as páginas 'Autenticação' (plugin) e 'Chaves de API' e conteúdo sobre TISS e SP/SADT", source: https://docs.voa.health/api-reference/autenticacao, publisher: VOA Health (docs), pub_date: não informado, accessed: 2026-12-06, confidence: baixa (só os títulos foram vistos, numa página 404), class: signal}

## Pistas

- **netLex**: confirmar origem brasileira, porte e se o SSO é restrito a um plano (página de preços). Ler https://netlex.io/en/funcionalities/integrations.html, que cita integração com serviços de diretório. É a candidata mais forte do jurídico: já resolveu o SSO, então serve para entrevistar sobre custo de manutenção do que construíram.
- **Layers Education**: ler a matéria da captação (URL acima) e procurar a documentação de desenvolvedor. A parceria com a Clever sugere necessidade de OIDC e OAuth para edtechs parceiras, ou seja, um caso de M2M e federação.
- **Konviva**: abrir o site próprio e a ajuda para confirmar SAML, origem e porte.
- **VOA Health**: abrir `https://docs.voa.health/api-reference/chaves-de-api` e `.../integracao/plugin/autenticacao` para ver se o modelo é chave de API ou OAuth.
- **Vixting** (provável SaaS de saúde ocupacional): apareceu nos resultados uma página de autenticação de API em https://vixting.readme.io/reference/autenticação. Não foi aberta; verificar o método e a origem.
- **Clínica nas Nuvens** (software de gestão de clínicas): tem central de ajuda com integração à Memed (https://intercom.help/clinicanasnuvens/pt-BR/articles/7225342-integracao-com-a-memed). Nenhum sinal de SSO visto; buscar "SSO" ou "API" na central.
- **Twygo** (LMS corporativo brasileiro, segundo o B2B Stack): nenhuma menção a SSO encontrada, só login por CPF (https://www.b2bstack.com.br/compare/lms-vs-twygo). Pode ser um alvo cuja dor ainda não foi resolvida. Verificar na central de ajuda.
- Hipóteses de treinamento ainda **não verificadas nesta rodada** (não usar sem evidência): Memed, Feegow, Amplimed, Conexa, Looplex, Juridoc, Turivius, ADVBOX, Astrea (Aurum), Skore, Alura para Empresas, Árvore, Agenda Edu, ClassApp.
- Próximas buscas sugeridas: "Feegow API", "Looplex SSO", "Skore login SAML", "vaga Auth0 gupy", "site:gupy.io Keycloak", "Azure AD" combinado com o nome de cada candidata.

## Procurado e não encontrado

- "SSO SAML plano enterprise healthtech": só fornecedores estrangeiros e guias genéricos. Nenhuma healthtech brasileira com plano Enterprise listando SSO.
- "software jurídico login único Azure AD": só guias genéricos (Microsoft, miniOrange). Nenhum software jurídico brasileiro.
- "vaga Keycloak healthtech": nenhuma vaga. Só conteúdo genérico sobre Keycloak em saúde.
- "prontuário eletrônico API OAuth client_credentials": nenhum PEP brasileiro com documentação OAuth client credentials. Só e-SUS/RNDS e fornecedores estrangeiros.
- "Memed API integração autenticação token": nenhuma documentação oficial de API da Memed encontrada.
- Looplex, Juridoc e Docket: nenhum sinal de SSO nos resultados de busca.
- Skore: nenhum resultado relevante.
- Páginas de preço com plano Enterprise listando SSO, em qualquer dos três setores: nenhuma encontrada nesta rodada.
- Porte em número de funcionários: não obtido para nenhuma candidata. LinkedIn não foi consultado.
