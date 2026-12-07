---
idea: "Keycloak gerenciado: Keycloak por baixo, com interface simplificada para gestão de usuários, telas de login, service accounts e login social"
goal: "Testar se a ideia se sustenta"
status: open
---

## Decidido

- Objetivo duplo: projeto open source construído em público serve de portfólio de product engineering; o negócio continua em avaliação e só avança com evidência de clientes.

## Descartado

- Competir como SaaS com camada gratuita contra Auth0 e Clerk: as quotas gratuitas deles são generosas e manter infraestrutura gratuita equivalente não se paga. Confirmado nas páginas de preço (2026-12-06): Auth0 Free 25.000 MAU; Clerk Hobby 50.000 MRU.

- Empresa do Ismael como cliente: já tem cluster Kubernetes e plataforma de integrações; Keycloak é parte da própria infra (tokens M2M + login), então hospeda e não compraria gerenciado.

- Largar o open source para focar só em produto rentável: decisão prematura, sem nenhum cliente; open source ou fechado só volta à mesa com clientes.

## Pontos fracos

- Proposta "tudo o que o Keycloak faz, só que mais fácil" não diferencia de Auth0, Clerk, Supabase Auth, Firebase Auth nem de Keycloak gerenciado já existente (ex.: Cloud-IAM, Phase Two).
- Evidência até agora: observação de "alguns devs" usando Firebase Auth; nenhuma conversa sobre dor, contorno ou pagamento.
- "Não é dono da base" é parcialmente falso: o Firebase Auth exporta usuários com hashes de senha (`firebase auth:export`).
- Autorização pós-login é outro mercado (FGA, Permit.io, Oso) e é justamente a parte mais complexa do Keycloak; conflita com "mais fácil".

- Único caso concreto: a empresa do Ismael vai subir Keycloak próprio, por sugestão dele (evidência enviesada; é self-hosted, não gerenciado).
- Tensão: quem adota Keycloak busca controle sobre usuários, e terceirizar a operação devolve parte desse controle a um fornecedor.
- Dor de customizar telas de login já tem solução gratuita e open source (Keycloakify) e é custo pontual por projeto, não recorrente; difícil sustentar assinatura só com isso.

- Espremido entre dois lados: app simples usa Firebase/Clerk de graça; sistema complexo com time de plataforma hospeda o próprio Keycloak.

- Ideia nasceu da tecnologia (domínio de Keycloak + analogia Magalu Cloud/Harbor), não de um cliente com dor.
- Ismael não conhece ninguém do segmento do meio; sem acesso a clientes hoje.

- A cunha de SSO enterprise para SaaS B2B já tem um player focado nela (WorkOS: US$125/conexão/mês de 1 a 15 conexões, caindo até US$65 entre 51 e 100; print da página de preços, 2026-12-06).
- Preço alto não prova sensibilidade a preço: SaaS B2B costuma repassar o custo de SSO ao cliente enterprise ("SSO tax"). Sensibilidade plausível só onde o ticket é baixo (ex.: SaaS B2B brasileiro vendendo para médias empresas, cobrando em reais).
- Magalu Cloud já oferece identidade (ID Magalu, SSO via OIDC, desde abr/2024); a rota "serviço dentro de uma nuvem" não é espaço vazio. Fonte: pesquisa `research-saas-b2b-brasileiros-candidatos-sso`.
- Risco de "um pé em cada lado" virar desculpa para construir sem validar.

## Em aberto

- Escopo da demanda: o Ismael vê como necessidade do cliente "login seguro em geral" (cadastro e login, federação via LDAP, SSO). Autenticação em geral volta ao terreno da camada gratuita de Auth0/Clerk (descartado); a cunha candidata era SSO enterprise e M2M.

- Premissa mais arriscada (para o Ismael): quanto custa, em infraestrutura e horas, operar o serviço por cliente (SLA, segurança, upgrades), comparado ao teto de preço dos concorrentes. Não se testa por entrevista; pede estimativa de arquitetura e depois protótipo.

- POC como teste de demanda: só vale com prazo fechado, nota de corte definida antes e um pedido com custo para o usuário (configurar app real, piloto, compromisso de pagamento); também mede o custo de operação.
- Critério de parada: quantas conversas com SaaS B2B, até quando, e qual resultado faz o negócio avançar?

- Público: técnico ou não técnico (quem cria apps com IA)? Candidato atual: devs que usam Firebase Auth.
- Segmento do meio: times que precisam de recursos nível Keycloak (tokens M2M, SSO entre vários apps, OIDC/SAML) sem time de plataforma nem Kubernetes. Existe e é alcançável?
- Modelo: SaaS independente vendido a devs, ou serviço de identidade dentro de uma nuvem (como Container Registry da Magalu Cloud sobre Harbor)?
- Para quem é o portfólio e o que ele precisa provar?
- Cunha candidata: o gratuito é generoso em usuários, não em recursos B2B. SSO enterprise: Auth0 B2B Essentials US$150/mês (500 MAU, 3 conexões; +US$100/mês por conexão extra); Clerk Pro US$25/mês com 1 conexão (+US$75/mês cada). Sem MFA e sem papéis customizados no gratuito; M2M limitado (Auth0 1.000 tokens; Clerk 2.500 criações/mês). Keycloak tem tudo isso sem cobrança por recurso. Falta validar com SaaS B2B.
- Qual dor é a cunha (operar o Keycloak, tokens M2M, telas): gestão de usuários, autorização pós-login ou propriedade dos dados?
