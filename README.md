# 🔐 Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Sou participante do programa Santander - Cibersegurança 2025, em parceria com a DIO (Digital Innovation One). Este projeto tem como objetivo demonstrar, na prática, como funcionam ataques de força bruta em serviços de rede, utilizando o Kali Linux e a ferramenta Medusa em um ambiente controlado e propositalmente vulnerável (Metasploitable 2 e DVWA).

## Objetivos de Aprendizagem

- Compreender ataques de força bruta em serviços FTP, Web (DVWA) e SMB;
- Utilizar o Kali Linux e o Medusa para auditoria de segurança;
- Documentar processos técnicos de forma clara;
- Identificar vulnerabilidades e propor medidas de mitigação;
- Utilizar o GitHub como portfólio técnico.

## 🖥️ Ambiente Utilizado

- **VirtualBox**
- **Kali Linux** (máquina atacante)
- **Metasploitable 2** (máquina vulnerável)
- **DVWA (Damn Vulnerable Web Application)**
- Rede: **Host-Only / Rede Interna**

## Ferramentas Utilizadas

- `nmap` — varredura de portas e serviços
- `medusa` — força bruta e password spraying
- `enum4linux` — enumeração de usuários SMB
- `ftp` — verificação de acesso
- `smbclient` — acesso a compartilhamentos SMB

## 🔎 Cenários de Ataque Implementados

### 1. Força Bruta em FTP

- Identificação da porta vulnerável com nmap;
- Criação de wordlists simples;
- Ataque automatizado com Medusa;
- Validação do acesso via cliente FTP.

### 2. Ataque em Formulário Web (DVWA)

- Identificação do endpoint de login;
- Análise da requisição via DevTools do navegador;
- Automação de tentativas utilizando o módulo HTTP do Medusa;
- Identificação do primeiro login válido.

### 3. Password Spraying em SMB

- Enumeração de usuários com enum4linux;
- Criação de listas reduzidas de usuários e senhas;
- Execução de password spraying com Medusa;
- Validação de acesso com smbclient.

## Resultados Obtidos

- Identificação de portas vulneráveis;
- Descoberta de usuários e senhas fracas;
- Acesso bem-sucedido via FTP e SMB;
- Comprovação da eficácia de ataques simples com wordlists básicas.

## Medidas de Mitigação

- Implementação de **MFA (Autenticação Multifator)**;
- Uso de **senhas fortes e troca periódica**;
- **Bloqueio de IP após múltiplas tentativas**;
- Monitoramento de logs e detecção de comportamento suspeito;
- Auditorias de segurança e testes de intrusão regulares;
- Princípio do menor privilégio e treinamento contínuo de usuários.

## ⚠️ Aviso Legal

Este projeto foi desenvolvido exclusivamente para fins educacionais, em ambiente controlado e autorizado. Qualquer uso indevido dessas técnicas em sistemas reais sem permissão é ilegal.

## Arquivo Complementar

➡️ Consulte o arquivo `comandos-e-passo-a-passo.md` para ver todos os comandos utilizados.

## Autora

Milla Regina Lopes Vieira 🔗 [LinkedIn](https://www.linkedin.com/in/milla-regina-468020206/)