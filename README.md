# SOC Analyst Portfolio

Projetos práticos e investigações documentadas na minha jornada para atuar como analista de SOC (Blue Team).

> **About (EN):** Systems Analysis and Development student at Fatec Botucatu (Brazil), focused on security operations. This portfolio includes a home SOC lab built with Wazuh, where custom detection rules cut SSH brute force detection time from 27 to 7 seconds, plus documented investigations of real phishing emails and LetsDefend/TryHackMe alerts mapped to MITRE ATT&CK. TOEIC 925 (advanced English).

## Sobre mim

Estudante de Análise e Desenvolvimento de Sistemas na Fatec Botucatu. Fui bolsista de Iniciação Científica (PIBIC/UNESP), onde desenvolvi um sistema de gestão de dados de laboratório com controle de acesso, trilha de auditoria e backup automatizado (Node.js, TypeScript e Prisma). Hoje meu foco é operações de segurança: monitoramento, triagem de alertas, engenharia de detecção e resposta a incidentes.

- LinkedIn: [linkedin.com/in/joaomarcos-vazalmeida](https://www.linkedin.com/in/joaomarcos-vazalmeida/)
- Contato: jm.andrevaz@gmail.com

## Destaque: Mini-SOC com Wazuh

Laboratório com 3 VMs isoladas (Manager, Victim e Attacker) para simular ataques e comparar regras de detecção padrão com regras customizadas. Apresentado na 15ª JornaCITEC (Fatec Botucatu).

| Ataque | Técnica | Regra padrão | Regra customizada |
|---|---|---|---|
| Força bruta SSH | T1110 | Detecção em 27 s, com falso positivo | Detecção em 7 s, sem falso positivo |
| SQL Injection (DVWA) | T1190 | Nível 6, sem tag MITRE | Nível 12, com T1190 mapeado |

[Ver o projeto completo](projects/mini-soc-wazuh/README.md)

## Investigações documentadas

| Caso | Tipo | Principais técnicas (MITRE ATT&CK) | Veredito |
|---|---|---|---|
| [Alert 01: escalação de privilégio (CVE-2024-49138)](writeups/letsdefend-alerts/alert-01.md) | Alerta LetsDefend | T1059.001, T1068 | Verdadeiro positivo, crítico |
| [Alert 02: SharePoint ToolShell (CVE-2025-53770)](writeups/letsdefend-alerts/alert-02.md) | Alerta LetsDefend | T1190, T1505.003, T1059.003 | Verdadeiro positivo, crítico |
| [Alert 03: anexo malicioso explorando CVE-2025-21298](writeups/letsdefend-alerts/alert-03.md) | Alerta LetsDefend | T1566, T1059.001, T1574.002 | Verdadeiro positivo, crítico |
| [Alert 04: Lumma Stealer via ClickFix](writeups/letsdefend-alerts/alert-04.md) | Alerta LetsDefend | T1204.001, T1059.001, T1574.002, T1027 | Verdadeiro positivo, crítico |
| [Caso 01: phishing "Amazon Security Update"](writeups/phishing-analysis/analysis-01.md) | E-mail de phishing | T1566.002 | Phishing confirmado |
| [Caso 02: phishing "Security Alert"](writeups/phishing-analysis/analysis-02.md) | E-mail de phishing | T1566 | Phishing confirmado |
| [Caso 03: phishing "Bradesco Livelo"](writeups/phishing-analysis/analysis-03.md) | E-mail de phishing real | T1566.002, T1204.001, T1036, T1584 | Phishing confirmado |
| [Health Hazard: ataque de supply chain via npm](writeups/tryhackme-labs/health-hazard.md) | Lab TryHackMe | T1195.002, T1059, T1027 | Verdadeiro positivo, crítico |
| [Eviction: CTI com ATT&CK Navigator](writeups/tryhackme-labs/eviction-mitre-navigator.md) | Lab TryHackMe | Mapeamento de TTPs de um APT | Exercício de inteligência |
| [Relatório de inteligência 01: golpe dos pontos expirando](writeups/threat-intelligence/cti-01-golpe-pontos-livelo.md) | Inteligência de ameaças (CTI) | T1583.003, T1598.003, T1656, T1027 | Campanha persistente, confiança moderada |

Todos os indicadores (IPs, domínios e URLs) estão com defang (`hxxp`, `[.]`) para evitar cliques acidentais.

## Próximos projetos

| Ordem | Projeto | Descrição | Previsão |
|---|---|---|---|
| 1 | Investigação de tráfego malicioso (PCAP) | Análise no Wireshark de uma captura real de infecção: identificar o host comprometido, o download do malware e a comunicação com o C2, extrair IOCs e entregar um relatório de incidente | Dez/2026 |
| 2 | Detecção de persistência no Windows | Nova VM Windows no Mini-SOC com Sysmon e agente Wazuh. Simular tarefa agendada (T1053.005) e chave Run (T1547.001) e criar regras de detecção para cada técnica | Jan/2027 |
| 3 | Relatório de inteligência 02 | Investigação de um golpe recente com urlscan.io, VirusTotal, WHOIS e crt.sh, com julgamentos de confiança, mapeamento ATT&CK e IOCs | Jan/2027 |
| 4 | Análise estática de malware | Triagem de um executável suspeito com pestudio e strings: hashes, importações, IOCs e decodificação de dados ocultos | Fev/2027 |
| 5 | Enriquecimento automático de IOCs | Script em Python que recebe IPs, domínios e hashes, consulta VirusTotal e AbuseIPDB e gera um relatório pronto para o chamado | Fev/2027 |
| 6 | Governança do Mini-SOC (ISO 27001 e NIST CSF) | Declaração de Aplicabilidade (SoA) com os controles do Anexo A aplicáveis ao laboratório, status e evidências tiradas do Wazuh, mapeamento ao NIST CSF 2.0 e playbooks de resposta (NIST SP 800-61) | Mar/2027 |

## Certificações e cursos

- Cisco Ethical Hacker (Cisco Networking Academy)
- Cisco Introdução à Cibersegurança (Cisco Networking Academy)
- Cisco IT Essentials (Cisco Networking Academy)
- AWS Academy Cloud Foundations
- TOEIC Listening & Reading: 925 pontos
- CompTIA Security+ (SY0-701): em preparação
- TryHackMe SOC Level 1: em andamento

## Ferramentas usadas neste portfólio

`Wazuh` `VirtualBox` `Docker` `Kali Linux` `Hydra` `DVWA` `MITRE ATT&CK` `ATT&CK Navigator` `VirusTotal` `CyberChef` `LetsDefend` `TryHackMe`

## Estrutura do repositório

```
projects/
  mini-soc-wazuh/        laboratório de SOC (setup, regras, troubleshooting)
writeups/
  letsdefend-alerts/     alertas investigados no LetsDefend
  phishing-analysis/     análises de e-mails de phishing
  threat-intelligence/   relatórios de inteligência de ameaças
  tryhackme-labs/        laboratórios do TryHackMe
```
