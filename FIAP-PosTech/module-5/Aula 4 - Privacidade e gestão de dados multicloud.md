# Aspecto legal
* Arquitetos devem entender os conceitos legais pois os dados fluem entre nuvens e países que, por sua vez, possuem diferentes leis a respeito de gestão de dados;
* Leis
	* LGPD - Lei Geral de Proteção de Dados do Brasil
	* GDPR - União Europeia
### Residência de dados vs Soberania
* Residência: 
	* Fato geográfico
	* Onde estão os dados fisicamente?
* Soberania:
	* Conceito Legal / Político
	* Leis que se aplicam aos dados
	* Dados do cidadão europeu seguem essas leis mesmo que tenham residência em outro lugar
### Conflitos entre Leis de proteção e Cloud Act
* GDPR e LGPD dizem que dados de cidadãos não podem ser acessados por governos estrangeiros
* CLOUD Act (EUA) diz que os EUA tem autoridade sobre qualquer dado hospedados por empresas americanas
* Solução técnica: 
	* HYOK - Hold Your Own Key
# Aspecto técnico
## HYOK - BYOK
- PMEK - Provider Managed: O padrão. O provedor possui a chave de acesso.
- BYOK (Bring Your Own Key): O cliente importa a chave para o KMS do provedor
- HYOK (Hold Your Own Key): O cliente mantém a chave em seu HSM on-premise. Nuvem não tem acesso à ela
### Identidade federada e DLP
- Cada nuvem tem seu próprio IAM
- Isso pode causar fragmentação, levando à múltiplos logins, dificuldade de gestão da quantidade de acessos etc.
- Solução é a federação de identidade com SSO
### Arquitetura de federação
- Utiliza uma única fonte da verdade para identidade
- Usa um provedor de identidade único como Okta
- Padrão: SAML 2.0 ou OIDC
### DLP - Data Loss Prevention
- Ferramenta que descobre, classifica e protege dados sensívels contra vazamento
- Ex: bloqueia upload de PII para um S3 público
#### Data Masking
- Static: cria cópia limpa do BD para testes
- Dynamic: 