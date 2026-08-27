# Mini-SOC Homelab — Wazuh + MITRE ATT&CK

Laboratório de SOC caseiro, isolado em rede interna, construído para caracterizar
vetores de ataque comuns e avaliar a eficácia de detecção de um SIEM open source
(Wazuh) — apresentado no JORNACITEC (Fatec Botucatu).

## Tese central do projeto

A eficácia de um SIEM não depende só da ferramenta em si, mas do ciclo completo
de **detection engineering**: alerta → triagem → ajuste de regra → alerta melhorado.
O projeto compara a taxa de detecção de regras padrão do Wazuh contra regras
customizadas, criadas a partir da análise dos próprios ataques simulados.

## Arquitetura

3 VMs isoladas em rede interna (VirtualBox), sem exposição à internet:

| VM | Papel | SO | IP |
|---|---|---|---|
| **Manager** | Servidor Wazuh (dashboard, engine de correlação) | Ubuntu Server 24.04 LTS | 10.0.0.10 |
| **Victim** | Alvo dos ataques — SSH exposto + DVWA (via Docker) + agente Wazuh | Ubuntu Server 24.04 LTS | 10.0.0.20 |
| **Attacker** | Origem dos ataques simulados | Kali Linux | 10.0.0.30 |

Rede interna dedicada (`soclab`) no VirtualBox, com adaptador host-only adicional
na Manager para acesso ao dashboard via navegador.

## Vetores de ataque simulados

| Vetor | Técnica MITRE ATT&CK | Superfície atacada |
|---|---|---|
| SSH Brute Force | T1110 — Brute Force | Autenticação |
| SQL Injection (via DVWA) | T1190 — Exploit Public-Facing Application | Aplicação web |
| Port Scan (Nmap) | T1046 — Network Service Discovery | Reconhecimento |

Os dois vetores principais (T1110 e T1190) foram escolhidos por cobrirem
superfícies de ataque distintas — autenticação e aplicação web — gerando tipos
de log diferentes, o que torna a comparação entre regras padrão e customizadas
mais significativa.

## Status atual

- [x] Setup das 3 VMs (Manager, Victim, Attacker)
- [x] Instalação do Wazuh Manager + agente na Victim
- [x] Resolução de incompatibilidade de versão (Manager atualizado para 4.14.7)
- [x] Dashboard acessível, agente ativo e reportando
- [ ] Configuração de log source do Apache (DVWA) no agente
- [ ] Finalização de rede do Attacker (Kali)
- [ ] Execução dos ataques com regras padrão + captura de resultados
- [ ] Criação de regras customizadas + repetição dos ataques
- [ ] Comparação de taxa de detecção (padrão x customizada)

## Documentação detalhada

- [Setup completo do ambiente](./setup.md)
- [Desafios técnicos e soluções](./troubleshooting.md)
- [Resultados dos ataques](./results.md) *(em construção)*

## Tecnologias

Wazuh · VirtualBox · Ubuntu Server 24.04 LTS · Kali Linux · Docker · DVWA · MITRE ATT&CK