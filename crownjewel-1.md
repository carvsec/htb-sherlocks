# CrownJewel-1: Sherlock Hack The Box


- **Dificuldade:** Very Easy
- **Categoria:** DFIR
- **Tema:** NTDS.dit, shadow copy e conta administradora comprometida
- **Status:** concluído

## Cenário

Neste lab, eu trabalhei com o cenário abaixo.

Controlador de domínio sob ataque, conta administradora provavelmente comprometida e suspeita de dump do NTDS.dit. Artefatos fornecidos para triagem rápida e contenção.

## O que eu investiguei

Horário de entrada do Volume Shadow Copy, grupos do processo, PID do serviço, GUID do snapshot, caminho do NTDS.dit dumpado e horário de criação.

## Evidências e achados principais

Shadow copy criada para extrair NTDS.dit; processo e snapshot identificados; arquivo dumpado localizado em disco.

## Ferramentas

Artefatos de controlador de domínio indicados no cenário. Ferramenta de análise não visível no print.

## Conclusão

Dump de NTDS.dit é comprometimento de todas as credenciais do domínio e exige resposta em escala de domínio inteiro.
