# Operation Blackout 2025: Phantom Check: Sherlock Hack The Box


- **Dificuldade:** Very Easy
- **Categoria:** DFIR
- **Tema:** Checagens anti-virtualização em logs de eventos
- **Status:** concluído

## Cenário

Neste lab, eu trabalhei com o cenário abaixo.

Suspeita de que o ator de ameaça executou checagens anti-virtualização para evitar detecção em ambiente sandbox. A tarefa é analisar logs de eventos e identificar técnicas e procedimentos do atacante.

## O que eu investiguei

Classe WMI de sistema, query WMI de temperatura, função do script PowerShell de detecção, chave de registro consultada, processo comparado para VirtualBox e artefatos de checagem.

## Evidências e achados principais

Script PowerShell com função de checagem de VM; consultas WMI e registro para detectar virtualização e VirtualBox.

## Ferramentas

Logs de eventos e script PowerShell indicados nas tasks. Ferramenta de análise não visível no print.

## Conclusão

Checagens anti-VM são sinal de malware tentando fugir de sandbox, e aparecem em telemetria comum de Windows.
