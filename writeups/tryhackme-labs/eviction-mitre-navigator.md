# Eviction (TryHackMe) — Threat Intelligence com MITRE ATT&CK Navigator

**Plataforma:** TryHackMe — módulo Cyber Defence Frameworks (SOC Level 1)
**Formato:** Análise de Cyber Threat Intelligence (CTI) aplicada a um grupo APT real

## Contexto do exercício

Cenário no qual, como analista de SOC, recebo um relatório de inteligência informando que o grupo **APT28** (grupo de ameaça real e documentado, associado a atividade de espionagem estatal) pode estar mirando organizações do mesmo setor da empresa fictícia do cenário. O objetivo é usar o **MITRE ATT&CK Navigator** para mapear as táticas e técnicas conhecidas do grupo, verificar se há indício de intrusão já em andamento, e orientar a resposta.

## Metodologia aplicada

Utilizei a camada (layer) do ATT&CK Navigator específica do APT28 para correlacionar táticas ao longo da cadeia de ataque:

- **Reconnaissance / Initial Access**: identifiquei a técnica em comum entre as duas táticas — phishing direcionado (spearphishing), usado tanto para coletar informação sobre o alvo quanto para obter o acesso inicial propriamente dito.
- **Resource Development**: mapeei como o grupo prepara a infraestrutura do ataque antecipadamente, incluindo o comprometimento de contas de e-mail legítimas para dar mais credibilidade às campanhas de phishing.
- **Execution**: identifiquei duas técnicas de engenharia social usadas para induzir a execução de código pela vítima — abertura de anexo malicioso e clique em link malicioso.

## Aprendizados

- Diferente de investigar um alerta isolado, esse exercício trabalhou com **Threat Intelligence proativa**: usar o perfil documentado de um grupo de ameaça real para antecipar como ele provavelmente tentaria atacar, antes de qualquer incidente confirmado.
- O MITRE ATT&CK Navigator é uma ferramenta central para visualizar rapidamente toda a cadeia de táticas/técnicas associadas a um adversário específico, facilitando priorizar quais controles de detecção reforçar primeiro.
- Grupos APT reais frequentemente reutilizam a mesma técnica em múltiplas fases da cadeia de ataque (nesse caso, phishing aparecendo tanto em reconhecimento quanto em acesso inicial) — reconhecer esse padrão ajuda a identificar rapidamente onde concentrar defesa.

## Referências de estudo
- TryHackMe — Cyber Defence Frameworks (MITRE ATT&CK Navigator)
- MITRE ATT&CK — attack.mitre.org