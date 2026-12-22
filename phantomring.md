# PhantomRing: Sherlock Hack The Box


- **Dificuldade:** Very Easy
- **Categoria:** Malware Analysis
- **Tema:** Análise estática de agente pós-exploração
- **Status:** concluído

## Cenário

Neste lab, eu trabalhei com o cenário abaixo.

O SOC interceptou um binário suspeito durante threat hunting em um servidor. O arquivo estava em uma pasta incomum, tentava conexões de saída e a análise inicial sugeria um agente pós-exploração.

## O que eu investiguei

Hash SHA256 do binário, IP e porta de C2 embutidos, intervalo de reconexão, comandos suportados pelo agente, arquivo usado para evasão de sandbox, método de enumeração de usuários e diretório de busca de tokens.

## Evidências e achados principais

C2 com IP e porta identificados; agente com conjunto amplo de comandos; técnicas de evasão e enumeração de usuários e tokens presentes no binário.

## Ferramentas

Análise estática indicada no cenário. Ferramenta exata não visível no print.

## Conclusão

Mesmo sem executar o binário, a análise estática entrega IOCs de rede e capacidades do agente para bloqueio e hunting.
