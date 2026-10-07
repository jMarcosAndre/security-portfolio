# Setup do Ambiente

## 1. Infraestrutura de VMs

As VMs Victim e Manager rodam Ubuntu Server 24.04 LTS (sem interface gráfica) — decisão tomada por dois motivos: economia de RAM (essencial rodando 3 VMs simultâneas num único notebook) e fidelidade a um cenário real, já que servidores de produção e SIEMs corporativos não rodam com GUI.

| VM | RAM | Disco |
|---|---|---|
| Manager | 4096 MB | 40 GB (redimensionado de 20GB para 40GB após falha do wazuh-indexer por disco cheio — ver troubleshooting) |
| Victim | 2048 MB | padrão |
| Attacker (Kali) | 2048 MB | padrão |

Rede interna (`soclab`) criada no VirtualBox para isolar o laboratório da rede real, com adaptador host-only adicional em **cada** VM (não só na Manager) para permitir acesso via SSH a partir do host, sem depender do console gráfico.

## 2. Wazuh Manager

Servidor Wazuh instalado na VM Manager (10.0.0.10), responsável por receber logs, correlacionar eventos e exibir alertas no dashboard.

## 3. Agente Wazuh na Victim

Instalado na VM Victim (10.0.0.20), reportando ao Manager. A fonte de log do Apache foi configurada em `/var/ossec/etc/ossec.conf` (bloco `localfile`), apontando para o log exportado do container do DVWA (ver item 4) — essencial para que a detecção de SQL Injection funcione:

```xml
<localfile>
  <log_format>apache</log_format>
  <location>/var/log/dvwa-apache/access.log</location>
</localfile>
```
```bash
sudo systemctl restart wazuh-agent
```

## 4. DVWA via Docker

DVWA (Damn Vulnerable Web Application) implantado via Docker na Victim, servindo como alvo para os testes de SQL Injection.

**Detalhe crítico:** o container precisa ser criado com o log do Apache **exposto ao host via volume** desde a criação — sem isso, o agente Wazuh não enxerga o log, mesmo com a fonte configurada corretamente no `ossec.conf` (volume não pode ser adicionado a um container já existente, precisa recriar):

```bash
sudo mkdir -p /var/log/dvwa-apache
sudo docker run -d -p 80:80 --name dvwa -v /var/log/dvwa-apache:/var/log/apache2 vulnerables/web-dvwa
```

Setup do banco: `http://10.0.0.20/setup.php` → **Create / Reset Database**. Login padrão `admin`/`password`. Ajustar **DVWA Security** para `low`.

## 5. Attacker — Kali Linux

A primeira tentativa usou uma imagem Kali de terceiros (Cisco/NetAcad), que se mostrou **incompatível** com a arquitetura da VM — todos os binários falhavam com `cannot execute binary file`. A VM foi recriada do zero com a **ISO oficial do Kali Linux** (Installer Image, 64-bit), disponível em kali.org.

Configurado com IP 10.0.0.30 na rede interna `soclab`. Diferente das VMs Ubuntu Server (que usam netplan), o Kali usa **NetworkManager**, e a configuração de IP estático foi feita via `nmcli`:

```bash
nmcli device status
sudo nmcli connection add type ethernet ifname eth0 con-name soclab-interna ipv4.method manual ipv4.addresses 10.0.0.30/24
sudo nmcli connection up soclab-interna
sudo nmcli connection add type ethernet ifname eth1 con-name soclab-hostonly ipv4.method auto
sudo nmcli connection up soclab-hostonly
```

Hydra e Nmap já vêm pré-instalados na distribuição.

## 6. Regras de detecção customizadas

Criadas em `/var/ossec/etc/rules/local_rules.xml` na Manager. **Atenção:** o arquivo já vem com um exemplo padrão usando o ID `100001` — regras novas devem usar IDs a partir de `100010` para evitar conflito.

```xml
<group name="local,ssh_bruteforce,">
  <rule id="100010" level="12" frequency="8" timeframe="30">
    <if_matched_sid>5760</if_matched_sid>
    <same_source_ip />
    <description>SSH brute force customizada: 8+ falhas em 30s do mesmo IP</description>
    <mitre><id>T1110</id></mitre>
  </rule>
</group>

<group name="local,web,sqli,">
  <rule id="100020" level="12">
    <if_sid>31164</if_sid>
    <description>SQL Injection confirmado — prioridade elevada (Detection Engineering)</description>
    <mitre><id>T1190</id></mitre>
  </rule>
</group>
```
```bash
sudo systemctl restart wazuh-manager
```

## 7. Execução dos ataques

**SSH Brute Force**, a partir do Attacker, com wordlist própria (~100 senhas comuns + a senha real inserida no meio da lista):
```bash
hydra -l <usuario> -P /tmp/senhas100.txt ssh://10.0.0.20 -t 4
```

**SQL Injection**, via navegador, no campo da página de SQLi do DVWA (security level `low`):
```
' OR '1'='1
```

Para cada teste, o horário exato (`date -u +"%Y-%m-%d %H:%M:%S UTC"`) foi anotado antes da execução, e comparado com o timestamp do alerta correspondente no Wazuh Events, para calcular o tempo de detecção (Td).

## 8. Validação e acesso remoto

Dashboard Wazuh acessível via navegador (`https://10.0.0.10` ou pelo IP host-only da Manager), com o agente da Victim aparecendo como ativo e reportando eventos.

Gerenciamento das três VMs feito via SSH a partir do host (PowerShell/Windows Terminal), usando os IPs da rede host-only de cada uma — elimina a dependência do console gráfico do VirtualBox para o dia a dia.
