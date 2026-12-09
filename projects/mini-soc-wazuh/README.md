# Mini-SOC Homelab — Wazuh + MITRE ATT&CK

Laboratório de SOC caseiro, isolado em rede interna, construído para caracterizar vetores de ataque comuns e avaliar a eficácia de detecção de um SIEM open source (Wazuh) — apresentado no JORNACITEC (Fatec Botucatu).

## Tese central do projeto

A eficácia de um SIEM não depende só da ferramenta em si, mas do ciclo completo de detection engineering: alerta → triagem → ajuste de regra → alerta melhorado. O projeto compara a taxa de detecção de regras padrão do Wazuh contra regras customizadas, criadas a partir da análise dos próprios ataques simulados.

## Arquitetura

3 VMs isoladas em rede interna (VirtualBox), sem exposição à internet:

| VM | Papel | SO | IP |
|---|---|---|---|
| Manager | Servidor Wazuh (dashboard, engine de correlação) | Ubuntu Server 24.04 LTS | 10.0.0.10 |
| Victim | Alvo dos ataques — SSH exposto + DVWA (via Docker) + agente Wazuh | Ubuntu Server 24.04 LTS | 10.0.0.20 |
| Attacker | Origem dos ataques simulados | Kali Linux | 10.0.0.30 |

```mermaid
flowchart LR
    A["Attacker<br/>Kali Linux<br/>10.0.0.30"] -- "Hydra (SSH) e SQLi (HTTP)" --> V["Victim<br/>Ubuntu Server + DVWA<br/>10.0.0.20"]
    V -- "Agente Wazuh envia logs" --> M["Manager<br/>Wazuh SIEM<br/>10.0.0.10"]
    M -- "Alertas e regras customizadas" --> D(("Dashboard"))
```

Rede interna dedicada (`soclab`) no VirtualBox, com adaptador host-only adicional em cada VM para acesso via SSH e ao dashboard a partir do host, sem depender do console gráfico.

## Vetores de ataque simulados

| Vetor | Técnica MITRE ATT&CK | Superfície atacada | Status |
|---|---|---|---|
| SSH Brute Force | T1110 — Brute Force | Autenticação | Concluído, regra padrão e customizada comparadas |
| SQL Injection (via DVWA) | T1190 — Exploit Public-Facing Application | Aplicação web | Concluído, regra padrão e customizada comparadas |
| Port Scan (Nmap) | T1046 — Network Service Discovery | Reconhecimento | Planejado, próximo passo |

Os dois vetores já concluídos (T1110 e T1190) foram escolhidos por cobrirem superfícies de ataque distintas — autenticação e aplicação web — gerando tipos de log diferentes, o que torna a comparação entre regras padrão e customizadas mais significativa.

## Resultados

### Força Bruta SSH (T1110)

| Condição | Regra | Td | Falso Positivo |
|---|---|---|---|
| Padrão | 40112 — Multiple authentication failures followed by a success | 27s | Sim — regra 2502 classificou 2 tentativas legítimas como ataque |
| Customizada | 100010 — 8+ falhas em 30s do mesmo IP | 7s | Não |

### SQL Injection (T1190)

| Condição | Regra | Td | Severidade / MITRE |
|---|---|---|---|
| Padrão | 31164 — SQL injection attempt | 49s | Nível 6, sem tag MITRE |
| Customizada | 100020 — herda da 31164, eleva severidade | 45s | Nível 12, T1190 mapeado |

**Achado principal:** a regra padrão de SQLi não é um "ponto cego" — ela detecta o ataque, mas com severidade baixa demais para ser acionável em ambiente de produção com volume real de alertas. O ganho da engenharia de detecção, nesse caso, não foi velocidade, foi **priorização**.

## Status atual

- [x] Setup das 3 VMs (Manager, Victim, Attacker)
- [x] Instalação do Wazuh Manager + agente na Victim
- [x] Resolução de incompatibilidade de versão (Manager atualizado para 4.14.7)
- [x] Dashboard acessível, agente ativo e reportando
- [x] Configuração de log source do Apache (DVWA) no agente
- [x] Finalização de rede do Attacker (Kali)
- [x] Execução dos ataques com regras padrão + captura de resultados
- [x] Criação de regras customizadas + repetição dos ataques
- [x] Comparação de taxa de detecção (padrão x customizada)
- [ ] Execução e análise do vetor de Port Scan (T1046)

## Documentação detalhada

- [Setup completo do ambiente](./setup.md)
- [Desafios técnicos e soluções](./troubleshooting.md)
- [Regras customizadas do Wazuh](./rules/local_rules.xml)
- Resultados completos — ver seção "Resultados" acima e tabela de regras em `setup.md`

## Tecnologias

Wazuh · VirtualBox · Ubuntu Server 24.04 LTS · Kali Linux · Docker · DVWA · MITRE ATT&CK