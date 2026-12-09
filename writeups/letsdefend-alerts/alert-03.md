# Alert 03: Phishing com Anexo Malicioso Explorando CVE-2025-21298 (Windows OLE Zero-Click RCE)

**Data da investigação:** 15/08/2026
**Plataforma:** LetsDefend
**Alerta:** Phishing direcionado ao usuário Austin@letsdefend.io
**Severidade:** Crítico
**Classificação final:** True Positive, Crítico

## Contexto do alerta

Um e-mail enviado para o usuário "Austin@letsdefend.io" tinha como assunto uma urgência em relação ao prazo de um projeto, demonstrando urgência e indicando uma possível técnica de phishing. O e-mail foi enviado por "projectmanagement@pm.me" e continha um anexo denominado `mail.rtf`.

## Investigação

**Análise do anexo:** após análise do hash do arquivo via VirusTotal, foi confirmada a suspeita de um arquivo malicioso do tipo Trojan.

**Vulnerabilidade identificada:** o anexo `mail.rtf` está associado à exploração da **CVE-2025-21298**, uma falha crítica (CVSS 9.8) de execução remota de código *zero-click* no Windows OLE (`ole32.dll`, especificamente na função `UtOlePresStmToContentsStm`). Diferente de exploits tradicionais, essa vulnerabilidade pode ser disparada apenas pela **pré-visualização** do e-mail no Microsoft Outlook, sem exigir que o usuário clique ou abra o arquivo manualmente, o que eleva significativamente a criticidade do caso, já que a simples chegada do e-mail na caixa de entrada já representa risco iminente.

**Análise do SMTP:** outra indicação de comprometimento identificada pelo VirusTotal foi em relação ao IP do SMTP, que não pertencia à rede interna e foi classificado de forma consistente como fonte de e-mails de phishing.

**Cadeia de técnicas MITRE ATT&CK identificadas:**
- Ataque iniciado via phishing (T1566), com entrega do arquivo malicioso `mail.rtf`.
- Exploração da CVE-2025-21298 via processamento de objeto OLE malformado no RTF, resultando em execução de código sem interação do usuário.
- Execução de comandos via PowerShell (T1059.001) após a exploração inicial.
- Técnica de hijacking de fluxo de execução via DLL side-loading (T1574.002), sugerindo tentativa de persistência e evasão de detecção através do sequestro de um processo legítimo.

## Conclusão

Classificação: **True Positive, Crítico**.

**Recomendação:**
- Bloqueio imediato do endereço de e-mail remetente ("projectmanagement@pm.me") e do IP do SMTP de origem no gateway de e-mail.
- Quarentena de qualquer outra mensagem já recebida do mesmo remetente ou IP.
- Devido à natureza *zero-click* da CVE-2025-21298, assumir possível comprometimento mesmo sem confirmação de que o usuário abriu o anexo ativamente, já que a mera pré-visualização no Outlook já é suficiente para disparar a exploração.
- Verificação imediata de processos anômalos filhos do Outlook/`ole32.dll` na máquina do usuário Austin.
- Confirmação urgente da aplicação do patch de janeiro de 2025 (Patch Tuesday) que corrige a CVE-2025-21298 em todos os hosts com Outlook.
- Como mitigação temporária em hosts ainda não corrigidos, configurar o Outlook para leitura de e-mails em texto simples, reduzindo o risco de renderização automática de RTF.
- Isolamento imediato de qualquer host onde o comprometimento seja confirmado.

## O que aprendi

A importância de identificar a CVE específica por trás de um exploit, não só reconhecer o vetor genérico (RTF malicioso): vulnerabilidades *zero-click* como a CVE-2025-21298 mudam completamente a resposta recomendada, já que não é possível assumir segurança apenas por o usuário não ter clicado no anexo. Também reforcei a importância de correlacionar hash do anexo, CVE associada e reputação do IP de origem para montar uma investigação completa.