# Alert 02 — CVE-2025-53770 SharePoint ToolShell (Bypass de Autenticação e RCE)
**Data da investigação:** 12/08/2026
**Plataforma:** LetsDefend
**Alerta:** SOC342 - CVE-2025-53770 Bypass de autenticação e execução remota de código no SharePoint ToolShell
**Severidade:** Crítico
**Classificação final:** True Positive — Crítico
## Contexto do alerta
O servidor SharePoint01 (IP interno 172.16.20.17) recebeu uma requisição POST não autenticada do IP externo 107.191.58.76, direcionada ao endpoint `/_layouts/15/ToolPane.aspx?DisplayMode=Edit&a=/ToolPane.aspx`. Essa URL é conhecida pela exploração da vulnerabilidade CVE-2025-53770 (SharePoint ToolShell), que permite bypass de autenticação e execução remota de código.
## Investigação
**Indicadores da exploração identificados:**
- Payload de tamanho elevado (7699 bytes), incomum nesse endpoint.
- Ação do dispositivo registrada como "Allow", indicando que o controle de segurança não bloqueou a requisição maliciosa.
**Cadeia de técnicas MITRE ATT&CK identificadas**, confirmando um ataque estruturado e completo:
- Acesso inicial via exploração de aplicação exposta (T1190) e/ou uso de credencial válida (T1078)
- Execução de comando via Windows Command Shell, WMI e serviço (T1059.003, T1047, T1569.002, T1204.002)
- Estabelecimento de persistência via web shell e/ou serviço malicioso (T1505.003, T1543.003)
- Reconhecimento extenso do ambiente (T1016, T1033, T1049, T1057, T1082, T1083, T1087, T1518), abrangendo configuração de rede, usuários, conexões, processos, sistema, arquivos, contas e softwares instalados
## Conclusão
Classificação: **True Positive — Crítico**.
**Recomendação:** isolamento imediato do host SharePoint01, bloqueio do IP de origem (107.191.58.76) no perímetro, verificação urgente da aplicação do patch para CVE-2025-53770, análise do servidor para identificar possível web shell instalado, e varredura de outros hosts na rede com indicadores semelhantes.
## O que aprendi
A importância de correlacionar múltiplos indicadores (URL específica de exploit conhecido, tamanho de payload, status de bloqueio) com a cadeia completa de técnicas MITRE ATT&CK para confirmar um ataque estruturado, em vez de avaliar cada evidência isoladamente. Também reforcei que uma URL de exploração documentada (CVE conhecida) é uma das evidências mais fortes disponíveis numa investigação.