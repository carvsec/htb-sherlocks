# Unit42: Sherlock Hack The Box


- **Dificuldade:** Very Easy
- **Categoria:** Não visível no print
- **Tema:** Logs Sysmon e campanha UltraVNC trojanizado
- **Status:** concluído

## Cenário

Neste lab, eu trabalhei com o cenário abaixo.

Familiarização com logs Sysmon e análise de execução de malware em Windows, inspirado em campanha real com UltraVNC trojanizado para acesso inicial. Event IDs de Sysmon são explicados no cenário.

## O que eu investiguei

Quantidade de logs Event ID 11, processo malicioso, serviço de nuvem de exfiltração, timestomping de PDF, arquivo renomeado em disco e domínio de C2.

## Evidências e achados principais

Processo malicioso identificado em Sysmon; exfiltração por serviço de nuvem; timestomping usado para esconder arquivo.

## Ferramentas

Logs Sysmon e Event Viewer indicados no cenário.

## Conclusão

Sysmon bem configurado conta a história do malware processo a processo, base do trabalho de triagem em SOC.
