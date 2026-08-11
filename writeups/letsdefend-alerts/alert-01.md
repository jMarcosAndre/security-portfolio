# Alert 01 — Escalação de Privilégio via Exploração de CVE-2024-49138

**Data da investigação:** 11/08/2026
**Plataforma:** LetsDefend
**Alerta:** SOC335 - CVE-2024-49138 Exploitation Detected
**Severidade:** Medium
**Classificação final:** True Positive — Crítico

## Contexto do alerta

O host EC2AMAZ-ILGVOIN (uma instância EC2 da AWS, com o IP interno 172.16.17.207) executou o processo "svohost.exe" (usado como uma tentativa de mascarar o processo real "svchost.exe") a partir de "C:\temp\service_installer\", originado por uma sessão do "powershell.exe" localizado em uma pasta temporária, o que não é comum em processos do sistema operacional.

## Investigação

O hash do arquivo em questão, através do uso da ferramenta VirusTotal, apresentou esse arquivo com grandes possibilidades de ser malicioso, associado à exploração da CVE-2024-49138 (Escalada de Privilégio).

As técnicas utilizadas por meio das métricas do MITRE ATT&CK foram: execução via PowerShell (T1059.001), exploração de vulnerabilidade para escalação de privilégio (T1068), abuso de mecanismo de elevação (T1548), injeção de processo (T1055) e possível força bruta subsequente (T1110), mostrando ser um ataque estruturado e ativo.

O controle de segurança marcou o evento como "Allowed", indicando falha de prevenção.

## Conclusão

Classificação: **True Positive — Crítico**.

Recomenda-se isolamento imediato do host, término do processo malicioso, análise do arquivo "svohost.exe", e verificação de outros hosts na rede com o mesmo hash ou padrão de comportamento.

## O que aprendi

A importância de comparar nomes de processo com atenção (masquerading é fácil de passar despercebido numa leitura rápida) e que o status "Allowed" num log de segurança não significa que está tudo bem, significa que o controle preventivo não identificou a ameaça a tempo.