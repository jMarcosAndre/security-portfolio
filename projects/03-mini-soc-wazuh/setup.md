# Setup do Ambiente

## 1. Infraestrutura de VMs

As VMs Victim e Manager rodam **Ubuntu Server 24.04 LTS** (sem interface gráfica) — decisão
tomada por dois motivos: economia de RAM (essencial rodando 3 VMs simultâneas
num único notebook) e fidelidade a um cenário real, já que servidores de produção
e SIEMs corporativos não rodam com GUI.

| VM | RAM | Disco |
|---|---|---|
| Manager | 4096 MB | 25-30 GB |
| Victim | 2048 MB | conforme padrão |
| Attacker (Kali) | conforme imagem original | - |

Rede interna (`soclab`) criada no VirtualBox para isolar o laboratório da rede
real, com adaptador host-only adicional na Manager para acesso ao dashboard.

## 2. Wazuh Manager

Servidor Wazuh instalado na VM Manager (10.0.0.10), responsável por receber
logs, correlacionar eventos e exibir alertas no dashboard.

## 3. Agente Wazuh na Victim

Instalado na VM Victim (10.0.0.20), reportando ao Manager. Configuração
adicional pendente: incluir a fonte de log do Apache (`/var/ossec/etc/ossec.conf`,
bloco `localfile`) para capturar tentativas de exploração via DVWA.

## 4. DVWA via Docker

DVWA (Damn Vulnerable Web Application) implantado via Docker na Victim, servindo
como alvo para os testes de SQL Injection.

## 5. Attacker — Kali Linux

Imagem Kali (disponibilizada pela Cisco/Netacad) configurada com IP 10.0.0.30 na
mesma rede interna, com Hydra e Nmap disponíveis para os testes de brute force
e reconhecimento.

## 6. Validação

Dashboard Wazuh acessível via navegador (`https://10.0.0.10`), com o agente
da Victim aparecendo como ativo e reportando eventos.