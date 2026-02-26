# Integrando 3scale API Manager com Red Hat single sign-on (SSO) usando OpenID Connect identity provider e LDAP como base de usuarios.

## Pré-requisitos

Nesse lab utilizamos:

  Um cluster OpenShift 4.18 com um usuário tendo a função/papel `cluster-admin`.
  
  Um LDAP com o schema de grupos e usuários definidos.

   >> Neste Lab utilizamos o OpenLDAP instalado no cluster OpenShift.

  Red Hat 3scale API Management 2.15

  Red Hat Single Sign-On 7.5

Não sera demostrado a instalação de nenhum dos produdos, vamos focar na configuração e integração de uma API de teste do 3scale com o RH SSO usando OpenID connect.


## Configuração no Red Hat Single Sign-On (IDP)

Criar um Realm para gerenciar os clients

![](./imagens/realm_rhsso.png)



Criar um Client para o 3scale:

Este client permite que o componente Zync do 3scale se   comunique com o RH-SSO.

* O client deve ter o Service Accounts Enabled ativado.

![](./imagens/client_rhsso.png)

* Atribuir as "Service Account Roles" necessárias para gerenciar clients (a role manage-clients do realm-management).

![](./imagens/service_rhsso.png)

* Copiar o Client ID e do Client Secret deste client, além da URL do Realm (Issuer).

![](./imagens/credential_rhsso.png)


## Configuração do Red Hat 3scale API Management

No Admin Portal do 3scale:
* Selecionar o Produto: Vá em Products > [Nome do Produto] API > Integration > Settings

* Escolher o modo de autenticação: Em Authentication, selecione OpenID Connect.

Configurar o OIDC Basics:

    OpenID Connect Issuer: Insira a URL do realm no RH-SSO incluindo as credenciais do client criado no passo anterior. O formato é:
    https://<CLIENT_ID>:<CLIENT_SECRET>@<RH-SSO_HOST>/auth/realms/<REALM_NAME>

* Selecionar o Fluxo (OIDC Authorization Flow): Escolha os fluxos desejados (ex: Authorization Code, Service Accounts, etc.). O Authorization Code é o mais comum para aplicações web.

![](./imagens/openid_3scale.png)

* Salvar e Promover: Clique em Update Product e depois promova as configurações para o Staging e Production em Integration > Configuration.

![](./imagens/promote_3scale.png)


## Configurar LDAP no RH SSO  

Para objetivop do Lab foi utilizado o OpenLDAP instalado no OpenShift, configurado alguns grupos e usuarios conforme o arquivo LDIF:

``` 

# 1. Criar Unidade para Grupos (Setores)
dn: ou=setores,dc=exemplo,dc=com,dc=br
changetype: add
objectClass: organizationalUnit
ou: setores

# 2. Criar Unidade para Usuários (Pessoas)
dn: ou=pessoas,dc=exemplo,dc=com,dc=br
changetype: add
objectClass: organizationalUnit
ou: pessoas

# --- GRUPO 1: Infraestrutura ---
dn: cn=infra,ou=setores,dc=exemplo,dc=com,dc=br
changetype: add
objectClass: posixGroup
cn: infra
gidNumber: 6001
memberUid: admin.infra

dn: uid=admin.infra,ou=pessoas,dc=exemplo,dc=com,dc=br
changetype: add
objectClass: inetOrgPerson
objectClass: posixAccount
uid: admin.infra
sn: Infra
cn: admin.infra
uidNumber: 20001
gidNumber: 6001
homeDirectory: /home/admin.infra
userPassword: password123

# --- GRUPO 2: Desenvolvimento ---
dn: cn=desenvolvedores,ou=setores,dc=exemplo,dc=com,dc=br
changetype: add
objectClass: posixGroup
cn: desenvolvedores
gidNumber: 6002
memberUid: dev.coder

dn: uid=dev.coder,ou=pessoas,dc=exemplo,dc=com,dc=br
changetype: add
objectClass: inetOrgPerson
objectClass: posixAccount
uid: dev.coder
sn: Coder
cn: dev.coder
uidNumber: 20002
gidNumber: 6002
homeDirectory: /home/dev.coder
userPassword: password123

# --- GRUPO 3: Segurança (Security) ---
dn: cn=security,ou=setores,dc=exemplo,dc=com,dc=br
changetype: add
objectClass: posixGroup
cn: security
gidNumber: 6003
memberUid: sec.guard

dn: uid=sec.guard,ou=pessoas,dc=exemplo,dc=com,dc=br
changetype: add
objectClass: inetOrgPerson
objectClass: posixAccount
uid: sec.guard
sn: Guard
cn: sec.guard
uidNumber: 20003
gidNumber: 6003
homeDirectory: /home/sec.guard
userPassword: password123

# --- GRUPO 4: Suporte ---
dn: cn=suporte,ou=setores,dc=exemplo,dc=com,dc=br
changetype: add
objectClass: posixGroup
cn: suporte
gidNumber: 6004
memberUid: help.desk

dn: uid=help.desk,ou=pessoas,dc=exemplo,dc=com,dc=br
changetype: add
objectClass: inetOrgPerson
objectClass: posixAccount
uid: help.desk
sn: Desk
cn: help.desk
uidNumber: 20004
gidNumber: 6004
homeDirectory: /home/help.desk
userPassword: password123
``` 
![](./imagens/openldap.png)


#### Integrar o OpenLDAP com o Red Hat Single Sign-On via User Federation

1. Acesse o Console do RHSSO

    * Faça login no console de administração do RHSSO.

    * No menu lateral, selecione o Realm onde deseja importar os usuário (3scale).

    * Clique em User Federation no menu à esquerda.

    * No dropdown "Add provider", selecione ldap.

![](./imagens/federation_rhsso.png)

Clique em Test Connection e Test Bind Credentials antes de salvar para garantir que o RHSSO alcança o pod do OpenLDAP.


#### Mapeamento de Grupos (Mappers)

Para que os grupos do LDAP apareçam no RHSSO é necessario configurar Mappers:

* Após criar o provider, vá na aba Mappers.

* Clique em Create.

![](./imagens/mappers_rhsso.png)

No final da página principal do User Federation, clicar nos botões para:

    Sync all users: Importa todos os usuarios agora.

    Sync changed users: Sincroniza apenas modificações recentes.

Clique no menu Users do RHSSO e clique em View all users. Os usuários do OpenLDAP aparecerão na lista com o ícone de federação ao lado.


## Fluxo de Funcionamento

Após a integração:

* Sincronização: Quando um desenvolvedor cria uma aplicação no Portal do Desenvolvedor do 3scale, o Zync cria automaticamente um client correspondente no RH-SSO.

* Autenticação: O usuário final da API se autentica no RH-SSO e recebe um token JWT.

* Validação: O usuário envia a requisição para a API com o token. O gateway APIcast do 3scale intercepta a chamada, valida o JWT junto ao RH-SSO e verifica se a aplicação tem um contrato ativo no 3scale antes de liberar o acesso ao backend.


## Testar configuração 

Apos configuração do 3scale automaticamente o processo do sync cria um client no RH SSO com os dados Client ID e Client Secret.

![](./imagens/application_3scale.png)

Vamos utilizar o Insomnia para solicitar a geração do token e testar o acesso a API.

* Capturar token do RHSSO

![](./imagens/token_insomnia.png)

* Acesso a API usando metodo GET e passando o token no Header da requisição:

![](./imagens/get_insomnia.png)

# Referências:

- https://ldap.com/_

- https://www.openldap.org/

- https://docs.redhat.com/en/documentation/red_hat_3scale_api_management/2.15/html/administering_the_api_gateway/integrating-threescale-with-an-openid-connect-identity-provider#integrating-threescale-with-rhsso-as-the-openid-connect-identity-provider_oidc_

- https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html/release_notes/ocp-4-18-release-notes_