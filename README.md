# 01incode
# 🚀 Desafio DIO - Gerenciamento de Instâncias EC2 na AWS

Este repositório contém minhas anotações sobre o laboratório de **Amazon EC2** realizado na DIO.  

---

## 🎯 Objetivos
- Criar e gerenciar uma instância EC2.  
- Conectar via SSH.  
- Instalar pacotes básicos.  
- Documentar o processo no GitHub.  

---

## 🛠️ Passo a Passo

### 1. Criar Instância EC2
- Abrir AWS Console → EC2 → Launch Instance.  
- Nome: `lab-ec2`  
- AMI: **Ubuntu 22.04**  
- Tipo: **t2.micro (Free Tier)**  
- Criar par de chaves `lab-key.pem`.  
- Security Group: liberar **SSH (22)** e **HTTP (80)**.  

---

### 2. Conectar via SSH
No terminal:  
```bash
chmod 400 lab-key.pem
ssh -i lab-key.pem ubuntu@<IP_DA_INSTANCIA>
