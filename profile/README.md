<h1 align="center">
  <img src="https://github.com/user-attachments/assets/54f21caa-4fdb-4cb8-a282-104bda580d30" alt="FCG Logo" width="180">
  <br>
  FIAP Agro Solutions - Fase 5
</h1>

# 🌾 FiapAgro - Plataforma de Agricultura 4.0

A **FiapAgro** é uma plataforma baseada em microsserviços desenvolvida para modernizar a cooperativa AgroSolutions, aplicando conceitos de **Agricultura 4.0**, IoT, mensageria e observabilidade.

O sistema permite:

- Autenticação de produtores rurais
- Cadastro de propriedades e talhões
- Ingestão de dados de sensores IoT
- Processamento inteligente de alertas
- Escalabilidade via Kubernetes
- Pipeline automatizado de CI/CD

---

# 🏗️ Arquitetura da Solução

A solução foi construída utilizando **Arquitetura de Microsserviços**, seguindo os princípios de:

- Clean Architecture
- SOLID
- Domain-Driven Design (DDD)
- Comunicação Assíncrona
- Containerização
- Orquestração com Kubernetes

---

## 📦 Microsserviços

### 🔐 Users Service
Responsável por:
- Cadastro de usuários
- Login
- Geração de JWT
- Segurança e autenticação

📂 Repositório: `FIAP-USERS`

---

### 🌾 Propriedades Service
Responsável por:
- Cadastro de propriedades
- Cadastro de talhões
- Processamento de alertas de seca
- Consumo de eventos do RabbitMQ

📂 Repositório: `FIAP-PROPRIEDADES`

---

### 🌱 Sensores Service
Responsável por:
- Ingestão de dados IoT
- Publicação de eventos no RabbitMQ
- Simulação de sensores agrícolas

📂 Repositório: `FIAP-SENSORES`

---

# 🔄 Fluxo de Comunicação

1. O usuário autentica via **Users Service**.
2. O produtor cadastra propriedades no **Propriedades Service**.
3. Sensores enviam dados ao **Sensores Service**.
4. O evento é publicado no RabbitMQ.
5. O **Propriedades Service** consome o evento.
6. Se a umidade < 30% por mais de 24h → gera **Alerta de Seca**.
7. O alerta é exibido no dashboard.

---

# 🛠️ Stack Tecnológica

* [.NET 8](https://dotnet.microsoft.com/)
* Entity Framework Core
* SQL Server
* RabbitMQ
* Rebus / MassTransit
* Elasticsearch
* Swagger
* Docker
* Kubernetes
* GitHub Actions

---

# ☸️ Orquestração com Kubernetes

A aplicação é executada em cluster Kubernetes com:

- Deployments
- Services
- ConfigMaps
- Secrets
- Horizontal Pod Autoscaler (HPA)

Todos os manifestos estão na pasta:

```
/k8s
```

---

# 🔁 CI/CD

Pipeline automatizado utilizando **GitHub Actions**:

- Build da aplicação
- Execução de testes automatizados
- Build da imagem Docker
- Push para DockerHub
- Deploy automático em ambiente Kubernetes

---

# 📊 Observabilidade

A solução contempla monitoramento com:

- Prometheus
- Grafana
- Zabbix

Permite:

- Monitoramento de pods
- Uso de CPU e memória
- Status dos serviços
- Saúde das aplicações

---

# 🧪 Executando Localmente

Clone os repositórios:

```bash
git clone https://github.com/FIAP-FASE-5-ARQUITETURA-SISTEMAS-NETT8/FIAP-USERS.git
git clone https://github.com/FIAP-FASE-5-ARQUITETURA-SISTEMAS-NETT8/FIAP-PROPRIEDADES.git
git clone https://github.com/FIAP-FASE-5-ARQUITETURA-SISTEMAS-NETT8/FIAP-SENSORES.git
```

Suba a infraestrutura:

```bash
docker-compose up -d
```

Execute cada microsserviço individualmente via:

```bash
dotnet run
```

---

# 📌 Requisitos Atendidos

✅ Arquitetura baseada em Microsserviços  
✅ Comunicação assíncrona com RabbitMQ  
✅ Orquestração com Kubernetes  
✅ Observabilidade  
✅ CI/CD automatizado  
✅ Autenticação com JWT  
✅ Motor de alertas simples  

---

# 👥 Equipe

**Equipe Grupo 05**

- Brayan Fernandes - Brayanfj  
- Vinicius Chantres - Vini-Chantres  
- Rafael Nunes - rafaelnunes93  

---

# 📄 Licença

Este projeto está sob a licença MIT.

---

# 🎯 Objetivo Acadêmico

Projeto desenvolvido para a **Pós-Graduação FIAP - Arquitetura de Sistemas .NET 8**  
Hackathon Fase 5 - Arquitetura, Microsserviços e DevOps.

---

⌨️ com ❤️ por Equipe Grupo 05 🚜🌱
