---
title: "Experimento de validação: POC de Keycloak gerenciado"
template: validation-experiment
version: 1.2.0
status: draft
created: "2026-12-06"
updated: "2026-12-06"
sources:
  - company/company.md
  - company/founder.md
  - _bmad-output/forge-keycloak-gerenciado/forge-keycloak-gerenciado.md
  - _bmad-output/customer-interview-script-keycloak-gerenciado/customer-interview-script-keycloak-gerenciado.md
  - _bmad-output/research-saas-b2b-brasileiros-candidatos-sso/digests/
---

# Experimento de validação: POC de Keycloak gerenciado

## Premissa

Acreditamos que times de SaaS B2B brasileiros que precisam de SSO enterprise ou operam Keycloak próprio vão conectar um app real à POC e aceitar um piloto, porque operar e manter SSO hoje custa tempo e dinheiro a eles.

- Evidência atual (fraca): 7 SaaS brasileiros vendem SSO publicamente; o Projuris leva cerca de 5 dias úteis para configurar o SSO de cada cliente; nenhuma reclamação pública sobre a dor.
- O Ismael aceita um resultado que prove a frase errada e encerre a frente de negócio.
- Fora do teste: custo de operação por cliente, medido como subproduto (ver Custo e prazo).

## Teste
<!-- open -->

Tipo: POC funcional com piloto e carta de intenção. Cabe na fase porque testa uso real, não opinião, e mede o custo de operação ao mesmo tempo.

- O que o time vê: Keycloak compartilhado (um realm por cliente) com painel simplificado para criar app, configurar OIDC/SAML, conectar IdP corporativo (Azure AD, Google Workspace), personalizar a tela de login e emitir credenciais M2M.
- Passos pedidos, em ordem: (1) criar conta e conectar um app real, ao menos em homologação; (2) configurar uma conexão de SSO; (3) aceitar piloto gratuito de 60 dias e assinar carta de intenção de pagar um valor fixo mensal se funcionar; valor e limite de conexões a definir.

## Quem participa
<!-- open -->

## Nota de corte
<!-- open -->

## Custo e prazo
<!-- open -->

## O que os participantes ouvem
<!-- open -->

## Resultado
<!-- open -->

## Questões em aberto

- Preço fixo mensal e limite de conexões da carta. Dono: Ismael. Volta quando houver estimativa de hospedagem e custos fixos (Winston) e a conta de margem (Nadia).
