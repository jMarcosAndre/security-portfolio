# Alert 04 — Lumma Stealer via Phishing com Técnica Click Fix e DLL Side-Loading

**Data da investigação:** [06/10/2026]
**Plataforma:** LetsDefend
**Alerta:** SOC338 — Lumma Stealer — DLL Side-Loading via Click Fix Phishing, direcionado ao usuário <dylan@letsdefend.io>
**Severidade:** Crítico
**Classificação final:** True Positive — Crítico

## Contexto do alerta

Um e-mail enviado para o usuário "<dylan@letsdefend.io>" tinha como assunto "Upgrade your system to Windows 11 Pro for FREE", oferecendo uma atualização gratuita e indicando uma possível técnica de engenharia social baseada em oferta vantajosa demais. O e-mail foi enviado por "<update@windows-update.site>", domínio que simula comunicação oficial da Microsoft através de typosquatting, e foi permitido pelo controle de e-mail (Device Action: Allowed).

## Investigação

**Análise do remetente e domínio:** o domínio "windows-update.site" não possui relação legítima com a Microsoft, e o padrão de nome segue técnica clássica de typosquatting usada para induzir confiança da vítima.

**Análise do link e do site de destino:** o link contido no e-mail redireciona para um site já classificado como malicioso. A página utiliza a técnica **Click Fix**, onde o próprio site instrui a vítima a copiar e colar manualmente um comando no PowerShell, disfarçado de correção ou verificação necessária do sistema — contornando proteções tradicionais por depender da execução manual da própria vítima dentro de um terminal legítimo.

**Análise do IP de origem:** o IP associado ao envio do e-mail (132.232.40.201) já está catalogado como suspeito, com histórico de uso em ações fraudulentas, reforçando que não se trata de infraestrutura isolada e sim de campanha já conhecida.

**Cadeia de técnicas MITRE ATT&CK identificadas:**

- Execução induzida pelo usuário ao clicar no link malicioso (T1204 / T1204.001).
- Execução de comando via PowerShell seguindo o padrão Click Fix (T1059 / T1059.001).
- Técnica de hijacking de fluxo de execução via DLL side-loading (T1574 / T1574.002), carregando DLL maliciosa através de processo legítimo e assinado, dificultando detecção por antivírus.
- Ofuscação do payload entregue, dificultando análise estática (T1027).
- Transferência de ferramenta/componente adicional para o ambiente comprometido (T1105).

## Conclusão

Classificação: **True Positive — Crítico**.

**Recomendação:**

- Bloqueio imediato do domínio "windows-update.site" e do IP de origem (132.232.40.201) no gateway de e-mail e firewall.
- Isolamento imediato do endpoint do usuário dylan, assumindo possível execução do comando malicioso.
- Reset de credenciais e revogação de sessões ativas do usuário afetado, dado o objetivo de exfiltração de credenciais característico do Lumma Stealer.
- Busca por outros destinatários que possam ter recebido e-mail da mesma campanha.
- Verificação de logs de execução do PowerShell e presença de DLLs não assinadas no host afetado.
- Reforço de conscientização sobre a técnica Click Fix junto aos usuários, dado seu crescimento recente como vetor de execução em campanhas de phishing.

## O que aprendi

A importância de reconhecer a técnica Click Fix como vetor de execução, já que ela não depende de exploração de vulnerabilidade técnica e sim de engenharia social aplicada diretamente sobre a ação do usuário dentro de um terminal legítimo do sistema — tornando a simples reputação de domínio e IP, combinada ao mapeamento MITRE ATT&CK completo, essencial para confirmar o veredito mesmo sem análise de binário disponível.
