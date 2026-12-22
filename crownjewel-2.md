# CrownJewel-2: Sherlock Hack The Box


- **Dificuldade:** Very Easy
- **Categoria:** DFIR
- **Tema:** Dump de NTDS.dit e persistência em domínio
- **Status:** concluído

## Cenário

Neste lab, eu trabalhei com o cenário abaixo.

Um dia após o dump do NTDS.dit no controlador de domínio, o atacante voltou com conta de administrador de domínio com acesso persistente, mesmo após a exclusão dos arquivos dumpados e restauração de snapshot limpo.

## O que eu investiguei

Horário de entrada do Volume Shadow Copy, caminho do NTDS.dit dumpado, criação e prontidão do banco, evento de criação e grupos enumerados pelo processo de dump.

## Evidências e achados principais

NTDS.dit dumpado via shadow copy; banco pronto para uso offline; persistência mantida com conta privilegiada.

## Ferramentas

Artefatos de controlador de domínio indicados no cenário. Ferramenta de análise não visível no print.

## Conclusão

Restaurar snapshot não remove persistência nem credenciais já roubadas, lição central de resposta a comprometimento de domínio.
