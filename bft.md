# BFT: Sherlock Hack The Box


- **Dificuldade:** Very Easy
- **Categoria:** Não visível no print
- **Tema:** Artefatos MFT e arquivo ZIP malicioso
- **Status:** concluído

## Cenário

Neste lab, eu trabalhei com o cenário abaixo.

Introdução a artefatos MFT do NTFS e ferramentas de análise para identificar atividade maliciosa. O cenário ensina a usar MFTECmd para parsear o arquivo MFT, gerar CSV e analisar no Timeline Explorer.

## O que eu investiguei

ZIP baixado de e-mail, URL de origem no Zone Identifier, executável malicioso dropado, horário de criação no MFT e host offset do registro.

## Evidências e achados principais

ZIP de e-mail com origem rastreável; executável dropado identificado; linha do tempo do arquivo reconstruída pelo MFT.

## Ferramentas

MFTECmd.exe, confirmado por mim e citado no cenário, com CSV analisado no Timeline Explorer, também confirmado por ele.

## Conclusão

O MFT guarda a linha do tempo do sistema de arquivos mesmo quando o arquivo some, evidência forte de execução e download.
