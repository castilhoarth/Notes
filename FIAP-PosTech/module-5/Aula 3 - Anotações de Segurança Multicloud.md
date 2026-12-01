# Aula 3 - Segurança Multicloud

## 1. Visão geral

Em multicloud, o perímetro tradicional deixa de ser claro. Usuários podem trabalhar remotamente, aplicações podem estar no Azure, dados na AWS e serviços no GCP. O modelo de segurança baseado apenas no firewall do data center, conhecido como **castelo e fosso**, já não é suficiente.

A aula organiza a segurança moderna em uma tríade:

1. **Zero Trust Architecture, ou ZTA:** filosofia de segurança;
2. **SASE:** proteção do acesso e da conectividade;
3. **CNAPP:** proteção da infraestrutura, identidades e workloads cloud-native.

> **Ideia central:** em um ambiente sem perímetro confiável, cada acesso deve ser avaliado, cada conexão deve aplicar privilégio mínimo e cada workload deve ser protegido do código ao runtime.

---

## 2. Tríade da segurança multicloud

### ZTA: a filosofia

Define o princípio **nunca confiar, sempre verificar**. Nenhum usuário, dispositivo ou workload recebe confiança apenas por estar dentro de uma rede corporativa.

### SASE: rede e acesso

Aplica os conceitos de Zero Trust ao acesso de usuários e filiais. Converge funcionalidades de rede e de segurança entregues a partir da nuvem.

### CNAPP: workload e ativo

Protege os recursos que já estão na nuvem. Une postura de segurança, vulnerabilidades, permissões, Kubernetes, pipelines e proteção de runtime.

Os três pilares formam uma estratégia de defesa em profundidade.

---

## 3. Zero Trust Architecture

A referência principal é o **NIST SP 800-207**.

### 3.1 Princípios

- não existe confiança implícita baseada em localização de rede;
- autenticação e autorização ocorrem antes do acesso;
- acesso é concedido com privilégio mínimo;
- decisões consideram múltiplos sinais;
- confiança é reavaliada continuamente;
- políticas são aplicadas próximas ao recurso protegido.

### 3.2 Componentes lógicos

#### Policy Engine, PE

É o mecanismo de decisão. Avalia se o acesso deve ser concedido ou negado.

Possíveis sinais:

- identidade do usuário ou workload;
- postura e integridade do dispositivo;
- localização;
- horário;
- tipo e sensibilidade do recurso;
- comportamento e risco da sessão.

#### Policy Administrator, PA

Executa administrativamente a decisão do Policy Engine. Configura ou instrui o componente responsável por permitir ou bloquear a conexão.

#### Policy Enforcement Point, PEP

É o ponto que efetivamente aplica a decisão. Pode ser:

- API Gateway;
- proxy reverso;
- agente no endpoint;
- sidecar;
- gateway de aplicação;
- componente da própria aplicação.

### 3.3 Mudança do perímetro

No modelo antigo, o PEP era principalmente o firewall de borda. Após entrar na rede, um usuário ou invasor podia tentar movimento lateral.

Em Zero Trust, o PEP é posicionado próximo ao recurso protegido. O acesso é concedido por sessão e apenas ao recurso autorizado.

---

## 4. Zero Trust entre nuvens

Exemplo: uma aplicação no GCP precisa acessar um banco no Azure.

Fluxo conceitual:

1. A aplicação no GCP solicita acesso ao PEP que protege o banco no Azure.
2. O PEP interrompe temporariamente a conexão e consulta o Policy Engine.
3. O Policy Engine valida identidade, postura, contexto e política.
4. A identidade do workload pode ser comprovada por certificado X.509 ou identidade de workload.
5. O Policy Administrator instrui o PEP.
6. A conexão direta entre GCP e Azure é permitida com privilégio mínimo.

A segurança não depende de o tráfego voltar ao data center para atravessar um firewall central.

---

## 5. Migração para Zero Trust

Zero Trust é uma jornada incremental. Durante algum tempo, empresas operam em modo híbrido, combinando perímetro tradicional e controles Zero Trust.

### Fase 1: identificação e baseline

- identificar dados, aplicações e serviços;
- identificar usuários, dispositivos e workloads;
- mapear fluxos de tráfego;
- estabelecer capacidades mínimas de IAM, inventário, logs e risco.

### Fase 2: implementação inicial

- escolher um workflow de escopo controlado;
- implementar Policy Engine e Policy Administrator;
- posicionar PEPs próximos aos ativos;
- aplicar privilégio mínimo;
- habilitar monitoramento completo.

### Fase 3: expansão e otimização

- migrar mais workflows;
- utilizar telemetria para refinar políticas;
- automatizar respostas;
- revogar acessos dinamicamente quando o risco mudar.

Exemplo: um dispositivo é identificado como comprometido e o acesso é revogado automaticamente.

---

## 6. SASE

O **Secure Access Service Edge** converge rede e segurança em serviços entregues pela nuvem.

### Problema do modelo tradicional

Um usuário em home office acessa uma VPN no data center e, depois, sai novamente para acessar Salesforce ou um recurso na AWS:

`Usuário -> Data center -> Firewall -> Internet -> SaaS/Nuvem`

Esse desvio é chamado de **hairpinning**, **tromboning** ou **traffic backhauling**. Ele aumenta:

- latência;
- consumo do link do data center;
- dependência de appliances centrais;
- impacto de falhas;
- complexidade operacional.

### Componentes do SASE

O SASE combina:

- **SD-WAN:** conectividade e roteamento inteligente;
- **SSE, Security Service Edge:** serviços de segurança para usuários, dados e aplicações.

---

## 7. Componentes do SSE

### 7.1 ZTNA

O Zero Trust Network Access é o substituto moderno da VPN em muitos cenários.

Em vez de dar acesso à rede inteira, concede acesso apenas à aplicação autorizada, considerando identidade e postura do dispositivo.

**VPN tradicional:** conecta o usuário a uma rede.

**ZTNA:** conecta uma identidade autorizada a uma aplicação específica.

### 7.2 CASB

O Cloud Access Security Broker atua entre usuários e aplicações SaaS, como Salesforce e Microsoft 365.

Funções:

- descoberta de aplicações SaaS;
- aplicação de políticas;
- monitoramento de uso;
- controle de acesso;
- Data Loss Prevention.

Exemplo: bloquear o download de dados do Salesforce em um dispositivo pessoal.

### 7.3 FWaaS

Firewall as a Service entrega funcionalidades de firewall de próxima geração pela nuvem.

Benefícios:

- reduz appliances em filiais;
- centraliza políticas;
- facilita escalabilidade;
- aplica inspeção consistente a usuários distribuídos.

### 7.4 SWG

O Secure Web Gateway filtra navegação e tráfego web.

Protege contra:

- malware;
- phishing;
- sites maliciosos;
- conteúdo incompatível com políticas corporativas.

---

## 8. CSPM e CNAPP

### 8.1 CSPM

O Cloud Security Posture Management analisa configurações e metadados de recursos cloud.

Exemplos de verificações:

- buckets S3 públicos;
- porta SSH aberta para a internet;
- ausência de criptografia;
- configurações fora de benchmarks de compliance.

O CSPM é forte em postura, mas não protege sozinho o que acontece dentro do workload em runtime.

### 8.2 CNAPP

O Cloud-Native Application Protection Platform unifica diversas capacidades antes isoladas. Seu objetivo é proteger o ciclo **do código à nuvem e ao runtime**.

Uma CNAPP combina contexto para priorizar riscos reais, em vez de apresentar milhares de alertas isolados.

---

## 9. Componentes de uma CNAPP

### CSPM

Gerencia a postura de segurança de infraestrutura IaaS e PaaS.

Exemplo: bucket S3 público.

### CWP ou CWPP

Protege workloads, como VMs, contêineres e serverless.

Pode identificar:

- vulnerabilidades;
- malware;
- atividade anômala;
- ameaças em runtime.

### KSPM

Gerencia a postura de segurança do Kubernetes.

Exemplos:

- contêiner privilegiado;
- execução como root;
- RBAC excessivo;
- configuração insegura de pods e clusters.

### CIEM

O Cloud Infrastructure Entitlement Management analisa identidades, papéis, permissões e privilégios em ambientes cloud.

Exemplo: uma VM possui uma role com privilégios administrativos além do necessário.

### Segurança de pipeline e shift-left

Executa verificações antes da implantação:

- SAST;
- análise de IaC;
- análise de dependências;
- escaneamento de imagens de contêiner;
- validação de políticas.

---

## 10. Correlação de risco

O valor principal de uma CNAPP está em conectar sinais.

Alertas isolados:

- vulnerabilidade RCE em uma imagem;
- contêiner executando com privilégios elevados;
- role com acesso administrativo;
- bucket com dados pessoais;
- serviço exposto à internet.

Alerta correlacionado:

> Um contêiner exposto com vulnerabilidade explorável executa em um cluster que permite escalonamento de privilégio e utiliza uma identidade com acesso administrativo a dados sensíveis.

A correlação ajuda a priorizar o caminho de ataque mais perigoso, em vez de tratar cada finding com a mesma urgência.

---

## 11. Plataformas CNAPP

### Wiz

- forte abordagem agentless;
- implantação rápida;
- forte visibilidade de CSPM e CIEM;
- boa correlação de riscos;
- pode ter limitações para detecção de ameaças de runtime em tempo real quando comparada a abordagens baseadas em agentes.

### Palo Alto Networks Prisma Cloud

- plataforma ampla;
- combina capacidades agentless e agent-based;
- cobertura de código, postura, rede e runtime;
- integração com o ecossistema Palo Alto;
- pode apresentar maior custo e complexidade operacional.

### Orca Security

- abordagem agentless chamada SideScanning;
- visibilidade de postura e vulnerabilidades sem agentes residentes;
- implantação simplificada;
- compartilha limitações agentless em alguns cenários de detecção ativa em tempo real.

A escolha precisa considerar profundidade de runtime, facilidade de implantação, cobertura multicloud, integrações, custo e maturidade operacional.

---

## 12. IA na segurança multicloud

### IA para defesa

CNAPPs podem utilizar IA para:

- reduzir ruído;
- correlacionar findings;
- identificar caminhos de ataque;
- priorizar riscos exploráveis;
- sugerir remediações;
- reduzir o tempo médio de resolução.

### IA para ataque

Atacantes podem utilizar IA para:

- localizar configurações incorretas;
- acelerar reconhecimento;
- gerar phishing e scripts maliciosos;
- explorar ambientes complexos em maior escala.

A IA aumenta a velocidade dos dois lados. Boa telemetria, identidade forte, automação e governança tornam-se ainda mais importantes.

---

## 13. Convergência de AppSec e CloudSec

Historicamente:

- **AppSec:** código, SAST e DAST;
- **CloudSec:** infraestrutura, IAM e CSPM.

Kubernetes e IaC aproximaram essas áreas:

- um arquivo `deployment.yaml` é código e infraestrutura;
- uma vulnerabilidade da aplicação pode se tornar crítica por causa de uma configuração cloud;
- permissões e exposição mudam o impacto real de uma falha.

CNAPP conecta vulnerabilidades do código à configuração e ao contexto de produção, possibilitando uma visão unificada do risco.

---

## 14. Arquitetura de referência

Uma estratégia integrada pode seguir este modelo:

1. ZTA define que nenhum acesso é implicitamente confiável.
2. Um provedor de identidade alimenta o Policy Engine.
3. ZTNA aplica acesso por aplicação para usuários remotos.
4. CASB protege o uso de SaaS e dados.
5. FWaaS e SWG inspecionam tráfego e navegação.
6. CNAPP monitora postura, workloads, Kubernetes e permissões.
7. Scanners no CI/CD implementam shift-left.
8. SIEM e SOAR recebem eventos e automatizam respostas.
9. Políticas são refinadas continuamente com base na telemetria.

---

## 15. Pontos para revisão

- Zero Trust é uma arquitetura e filosofia, não um produto.
- O NIST SP 800-207 define PE, PA e PEP.
- O Policy Engine decide; o Policy Administrator executa; o PEP aplica.
- O PEP deve ficar próximo ao recurso protegido.
- SASE combina SD-WAN e SSE.
- SSE inclui ZTNA, CASB, FWaaS e SWG.
- ZTNA fornece acesso à aplicação, não acesso amplo à rede.
- CSPM avalia configuração e postura.
- CNAPP reúne CSPM, CWP/CWPP, KSPM, CIEM e segurança de pipeline.
- A correlação de contexto permite priorizar caminhos de ataque reais.
- Wiz e Orca se destacam por abordagens agentless; Prisma Cloud oferece uma suíte ampla.
- AppSec e CloudSec estão convergindo devido a Kubernetes, contêineres e IaC.
- A migração para Zero Trust deve ser incremental e orientada por telemetria.

## 16. Palavras-chave

`Zero Trust` · `NIST SP 800-207` · `Policy Engine` · `Policy Administrator` · `Policy Enforcement Point` · `SASE` · `SD-WAN` · `SSE` · `ZTNA` · `CASB` · `FWaaS` · `SWG` · `CSPM` · `CNAPP` · `CWPP` · `KSPM` · `CIEM` · `Shift-left`
