# Campfire-1: Sherlock Hack The Box


- **Dificuldade:** Very Easy
- **Categoria:** Não visível no print
- **Tema:** Kerberoasting e logs de segurança do DC
- **Status:** concluído

## Cenário

Neste lab, eu trabalhei com o cenário abaixo.

Usuária viu arquivos estranhos no computador e alertou o SOC recém-formado. Suspeita de ataque Kerberoasting na rede, com logs de segurança do DC, logs operacionais PowerShell e arquivos prefetch fornecidos.

## O que eu investiguei

Horário UTC da atividade Kerberoasting, serviço alvo, IP da workstation, arquivo usado para enumerar contas Kerberoastáveis e horário de execução.

## Evidências e achados principais

Serviço alvo e workstation de origem identificados; ferramenta de enumeração de contas Kerberoastáveis localizada via prefetch e PowerShell.

## Ferramentas

Logs de segurança do DC, logs operacionais PowerShell e prefetch indicados no cenário.

## Conclusão

Kerberoasting aparece em log de DC e deixa rastro em PowerShell e prefetch, três fontes que se confirmam.
