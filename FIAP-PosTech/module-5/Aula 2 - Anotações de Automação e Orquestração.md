# Aula 2 - Automação e Orquestração Multicloud

## 1. Visão geral

Em ambientes multicloud, operar recursos manualmente por consoles, prática conhecida como **ClickOps**, não escala. A automação é um requisito de gerenciabilidade, segurança, consistência e auditoria.

A aula apresenta uma evolução em camadas:

1. Terraform ou OpenTofu para provisionar infraestrutura;
2. Ansible para configurar sistemas e aplicações;
3. GitOps e Argo CD para entregar aplicações;
4. Crossplane como plano de controle contínuo;
5. OPA para aplicar governança como código.

> **Ideia central:** a automação multicloud evolui de scripts pontuais para sistemas declarativos que reconciliam continuamente o estado real com o estado desejado.

---

## 2. Automação no ciclo de vida da nuvem

### Dia 0

Fase de desenho e planejamento da arquitetura.

### Dia 1

Criação e implantação inicial dos recursos.

### Dia 2

Operação contínua do ambiente:

- correções;
- atualizações;
- escalabilidade;
- monitoramento;
- segurança;
- resposta a falhas;
- otimização de custos.

O Dia 2 concentra a maior parte do esforço operacional. Sem automação, surge o **toil**, trabalho manual, repetitivo e com baixo valor estratégico.

---

## 3. Paradigmas imperativo e declarativo

### 3.1 Imperativo

Define **como** executar uma mudança, descrevendo uma sequência de passos.

Exemplo conceitual:

1. verificar se o servidor existe;
2. criar o servidor;
3. instalar o Apache;
4. iniciar o serviço.

Características:

- exige controle explícito de fluxo;
- requer tratamento de erros;
- pode deixar estados parciais;
- pode criar duplicidade na reexecução;
- precisa implementar idempotência cuidadosamente.

Exemplos: scripts Bash, Python com SDK de nuvem e comandos shell executados pelo Ansible.

### 3.2 Declarativo

Define **o que** deve existir. A ferramenta calcula como transformar o estado atual no estado desejado.

Exemplo: "deve existir um servidor com Apache em execução".

Características:

- favorece idempotência;
- reduz lógica procedural;
- facilita auditoria;
- permite reconciliação;
- torna a intenção mais clara.

Exemplos: Terraform, Kubernetes e Crossplane.

### 3.3 Idempotência

Uma operação idempotente pode ser executada várias vezes sem produzir resultados adicionais ou inconsistentes. Se o estado já estiver correto, a ferramenta não realiza mudanças desnecessárias.

---

## 4. Configuration Drift

O **drift** acontece quando o estado real diverge do estado definido no código.

Causas comuns:

- alterações manuais no console;
- Shadow IT;
- falhas parciais de implantação;
- atualizações automáticas;
- recursos criados fora da IaC.

Consequências:

- perda da fonte única da verdade;
- riscos de segurança;
- custos não rastreados;
- comportamento inconsistente;
- dificuldade de reproduzir ambientes.

Exemplo: uma porta de firewall é aberta manualmente para um teste e permanece exposta.

Ferramentas e planos de controle modernos procuram detectar ou corrigir o drift automaticamente.

---

## 5. Terraform

O Terraform abstrai APIs de diferentes provedores por meio da linguagem HCL.

### 5.1 Arquitetura

- **Terraform Core:** interpreta configurações, cria o grafo de dependências e gerencia o ciclo de vida dos recursos.
- **Providers:** plugins que traduzem os recursos declarados para APIs específicas, como AWS, Azure, GCP, GitHub e Datadog.

### 5.2 Grafo de dependências

O Terraform identifica relações entre recursos e determina a ordem correta de criação ou destruição. Recursos independentes podem ser processados em paralelo.

### 5.3 State file

O arquivo `terraform.tfstate` mapeia recursos lógicos do código para recursos existentes no mundo real.

Ele contém informações como:

- IDs de instâncias;
- ARNs;
- atributos dos recursos;
- relações necessárias ao gerenciamento do ciclo de vida.

Sem o estado, o Terraform perde a referência confiável dos recursos que gerencia.

### 5.4 Remote backend e state locking

Em equipes, o state não deve permanecer apenas na máquina de um desenvolvedor.

**Remote backend:** armazena o estado em um serviço durável e protegido, como AWS S3, Azure Blob Storage ou Google Cloud Storage.

**State locking:** impede que duas execuções alterem o state ao mesmo tempo, evitando race conditions e corrupção.

Boas práticas:

- criptografar o state;
- restringir permissões;
- habilitar versionamento;
- usar locking;
- não armazenar state sensível em repositórios Git.

---

## 6. Terraform e OpenTofu

O OpenTofu surgiu como um fork open source do Terraform após a mudança de licença do Terraform para BSL.

### Terraform

- ecossistema consolidado;
- forte integração com produtos HashiCorp, como Vault e Consul;
- ampla adoção corporativa.

### OpenTofu

- governança sob a Linux Foundation;
- foco em código aberto;
- alternativa para organizações preocupadas com dependência da licença e vendor lock-in da ferramenta.

A escolha deve considerar governança, compatibilidade, suporte empresarial, integrações existentes e política de software open source.

---

## 7. Ansible

O Ansible é voltado principalmente para configuração de sistemas, instalação de pacotes, patches e automação operacional.

### 7.1 Arquitetura agentless

- usa SSH em Linux;
- usa WinRM em Windows;
- não exige um agente residente permanente nos servidores.

No modelo push, o nó de controle envia módulos aos hosts, executa as tarefas e remove os módulos temporários.

### 7.2 Terraform versus Ansible

Uma analogia útil:

- **Terraform constrói a casa:** VPC, VMs, load balancers, bancos e redes.
- **Ansible organiza o interior:** pacotes, arquivos, serviços, configurações e patches.

| Ferramenta | Uso principal |
|---|---|
| Terraform/OpenTofu | Ciclo de vida da infraestrutura |
| Ansible | Configuração do sistema operacional e aplicações |

Embora o Ansible possa provisionar infraestrutura, ele não possui um state file tão adequado quanto o Terraform para acompanhar criação e destruição de recursos.

### 7.3 Inventário dinâmico

IPs em nuvem são frequentemente efêmeros, tornando inventários estáticos frágeis. Plugins de inventário dinâmico consultam APIs dos provedores e localizam hosts por tags e metadados.

Exemplo: executar um playbook em todos os hosts da região `us-east-1` com as tags `Environment=Production` e `Role=WebServer`.

---

## 8. GitOps e Argo CD

### 8.1 Modelo push de CI/CD

No modelo tradicional, Jenkins, GitLab CI ou outra ferramenta mantém credenciais do cluster e envia mudanças diretamente para o ambiente.

Risco: se o servidor de CI for comprometido, as credenciais administrativas podem ser utilizadas contra produção.

### 8.2 Modelo pull de GitOps

Um agente como Argo CD ou Flux executa dentro do cluster e monitora o repositório Git.

Fluxo:

1. uma mudança é aprovada e versionada no Git;
2. o agente detecta a alteração;
3. o agente puxa a configuração;
4. o estado desejado é aplicado ao cluster;
5. divergências são sinalizadas ou corrigidas.

Benefícios:

- Git como fonte única da verdade;
- histórico de commits como trilha de auditoria;
- aprovação via Pull Request;
- menos credenciais administrativas fora do cluster;
- detecção e correção de drift de aplicações.

### 8.3 ApplicationSets

Os ApplicationSets permitem gerar aplicações Argo CD dinamicamente.

O Cluster Generator pode identificar novos clusters registrados e implantar componentes padronizados, como:

- Prometheus;
- agentes de segurança;
- controladores de ingress;
- componentes de observabilidade.

Isso facilita a gestão de frotas de clusters em múltiplas nuvens.

---

## 9. Crossplane

O Crossplane estende o Kubernetes para gerenciar recursos externos, como:

- bancos RDS;
- buckets S3;
- redes;
- máquinas virtuais;
- serviços gerenciados Azure e GCP.

Esses recursos passam a ser representados como Custom Resource Definitions, ou CRDs.

### 9.1 Crossplane versus Terraform

| Terraform | Crossplane |
|---|---|
| Executa principalmente durante `plan` e `apply` | Mantém controladores ativos |
| Usa state file | Usa recursos e estado do Kubernetes |
| Verifica mudanças quando executado | Reconcilia continuamente |
| Foco em provisionamento IaC | Foco em plano de controle contínuo |

Se um recurso for alterado manualmente, o Crossplane pode detectar a divergência e restaurar o estado desejado.

### 9.2 Composite Resources

Arquitetos de plataforma podem criar abstrações corporativas, como `CorporateDB`.

A solicitação pode ser traduzida de forma diferente em cada nuvem:

- AWS: RDS PostgreSQL + Security Group + IAM Role;
- Azure: Azure Database for PostgreSQL + rede e identidades correspondentes.

O desenvolvedor solicita a capacidade de negócio, sem precisar conhecer todos os detalhes de IAM, rede e segurança de cada provedor.

Benefícios:

- self-service;
- padronização;
- redução da complexidade multicloud;
- segurança por padrão;
- melhor experiência do desenvolvedor.

---

## 10. Governança como código com OPA

O Open Policy Agent permite escrever políticas em Rego e avaliar requisições antes que elas sejam aplicadas.

Exemplos:

- bloquear load balancers públicos sem uma tag de exceção;
- permitir apenas imagens de registros confiáveis;
- exigir criptografia;
- impedir recursos fora de regiões aprovadas.

Essa abordagem transforma compliance de reativo em preventivo.

---

## 11. FinOps e GreenOps

### FinOps

Integra informações de custo ao fluxo de engenharia.

Exemplos:

- Infracost estimando o impacto financeiro em Pull Requests Terraform;
- tags obrigatórias para alocação de custos;
- cálculo de custo por produto ou transação;
- budgets e alertas automatizados.

### GreenOps

Aplica automação para reduzir o impacto ambiental da computação.

Exemplo: escolher uma região ou horário para executar batch jobs considerando a intensidade de carbono da fonte de energia.

A multicloud amplia as opções, mas exige considerar latência, residência de dados, preço, disponibilidade e custos de transferência.

---

## 12. Arquitetura de referência

Uma combinação coerente pode seguir este fluxo:

1. Desenvolvedores alteram código de infraestrutura ou aplicação no Git.
2. Pull Requests são avaliados por políticas OPA e estimativas do Infracost.
3. Terraform ou OpenTofu provisiona a infraestrutura base.
4. Ansible configura sistemas quando necessário.
5. Argo CD entrega aplicações Kubernetes pelo modelo pull.
6. Crossplane oferece serviços de infraestrutura por meio de abstrações e reconciliação contínua.
7. Telemetria e FinOps monitoram operação, drift, custo e eficiência.

---

## 13. Pontos para revisão

- Automação é essencial para as operações de Dia 2.
- O modelo declarativo descreve o estado desejado.
- Idempotência permite reexecução segura.
- Drift é a divergência entre estado real e desejado.
- Terraform provisiona infraestrutura e depende do state.
- Remote backend e locking são essenciais para trabalho em equipe.
- Ansible é forte em configuração e usa arquitetura agentless.
- GitOps utiliza Git como fonte da verdade e favorece o modelo pull.
- Argo CD detecta estados `Out of Sync` e pode fazer auto-sync.
- Crossplane transforma Kubernetes em plano de controle para recursos externos.
- OPA implementa políticas preventivas como código.
- FinOps e GreenOps ampliam a automação para custos e sustentabilidade.

## 14. Palavras-chave

`IaC` · `Terraform` · `OpenTofu` · `Ansible` · `Idempotência` · `Configuration Drift` · `State Locking` · `GitOps` · `Argo CD` · `Crossplane` · `CRD` · `Reconciliation Loop` · `OPA` · `FinOps` · `GreenOps`
