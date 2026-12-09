# Health Hazard — Supply Chain Attack via Pacote npm Malicioso

**Data da investigação:** 20/08/2026
**Plataforma:** TryHackMe — Threat Hunting Simulator
**Cenário:** Health Hazard
**Severidade:** Crítico
**Classificação final:** True Positive — Crítico

## Contexto do alerta

O co-fundador da empresa PawPressMe, Tom Whiskers, construiu o primeiro site da empresa seguindo tutoriais online e instalando pacotes de terceiros via npm. Um desses pacotes, `healthchk-lib` (versão 1.0.1), estava comprometido e continha um script `postinstall.ps1` malicioso, que executou automaticamente durante a instalação, sem interação adicional do usuário.

## Investigação

**Reconstrução da cadeia de processos**, a partir de logs do Sysmon no host `paw-tom`:

O evento de criação de processo mais relevante mostrou `powershell.exe` (PID 5880), filho de `cmd.exe` (PID 1616), executando um comando com as flags `-NoP -W Hidden -EncodedCommand`, com `CurrentDirectory` apontando para `C:\Development\node_modules\healthchk-lib\` — confirmando que o comando partiu de dentro do pacote npm instalado, não de ação manual do usuário.

**Decodificação do comando** (Base64 → PowerShell) revelou um script de 3 etapas:
1. Download de `SystemHealthUpdater.exe` a partir de `hxxp://global-update.wlndows[.]thm/SystemHealthUpdater[.]exe` — domínio com typosquatting de "windows" (substituição do "i" por "l").
2. Salvamento do payload em `%APPDATA%\SystemHealthUpdater.exe`.
3. Criação de persistência via chave de registro `HKCU:\Software\Microsoft\Windows\CurrentVersion\Run`, disfarçada com o nome "Windows Update Monitor", garantindo execução automática a cada login.

**Cadeia de técnicas MITRE ATT&CK identificadas:**
- T1195.002 (Compromise Software Dependencies) — pacote npm comprometido como vetor inicial.
- T1059 (Command and Scripting Interpreter) — execução via PowerShell.
- T1027 (Obfuscated Files or Information) — comando codificado em Base64.
- T1564.003 (Hide Artifacts: Hidden Window) — flag `-W Hidden`.
- T1105 (Ingress Tool Transfer) — download do payload externo.
- T1547.001 (Registry Run Keys) — persistência via registro.
- T1036 (Masquerading) — nomes e domínio disfarçados de itens legítimos do Windows.

## Conclusão

Classificação: **True Positive — Crítico**.

**Recomendação:**
- Isolamento imediato do host `paw-tom` (impede comunicação com C2 e movimento lateral).
- Hibernação da máquina, em vez de desligamento, para preservação de evidências forenses.
- Remoção da chave de registro de persistência e do arquivo `SystemHealthUpdater.exe`.
- Bloqueio do domínio `global-update.wlndows[.]thm` no firewall/proxy.
- Verificação em outras máquinas de desenvolvimento se o pacote `healthchk-lib` foi instalado.
- Reporte do pacote malicioso ao registro oficial do npm.

## O que aprendi

A importância do campo `CurrentDirectory` nos logs do Sysmon para identificar a real origem de um comando, mesmo quando o processo executor (powershell.exe) é um binário legítimo e assinado pela Microsoft. Também reforcei que ataques de supply chain via scripts `postinstall` de pacotes de gerenciadores de dependência (npm, pip, etc.) executam automaticamente na instalação, sem exigir nenhuma ação adicional da vítima além de confiar e instalar a dependência — um vetor cada vez mais relevante para times de desenvolvimento.