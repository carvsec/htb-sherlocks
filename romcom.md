# RomCom: Sherlock Hack The Box


- **Dificuldade:** Very Easy
- **Categoria:** DFIR
- **Tema:** Alerta Defender, WinRAR e documento isca em hospital
- **Status:** concluído

## Cenário

Neste lab, eu trabalhei com o cenário abaixo.

Usuária de hospital recebeu alerta do Microsoft Defender e relatou que um documento abriu sozinho ao ser retirado do arquivo compactado. O grupo RomCom explorava vulnerabilidade do WinRAR para acesso inicial, com triagem leve fornecida.

## O que eu investiguei

CVE do WinRAR explorada em 2025, natureza da vulnerabilidade, arquivo isca nos Documentos, horários de criação e abertura, documento chamariz extraído e executável real dropado.

## Evidências e achados principais

Vulnerabilidade de path traversal no WinRAR; arquivo isca com tema de pesquisa médica; documento chamariz para enganar a usuária e executável real dropado.

## Ferramentas

Microsoft Defender citado no cenário como fonte do alerta. Ferramenta de análise não visível no print.

## Conclusão

Arquivo compactado com isca temática continua sendo vetor realista, e o alerta de EDR foi a pista que abriu a investigação.
