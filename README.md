# Sherlocks do Hack The Box

Sou Pedro Carvalho, estudante de Segurança da Informação com foco em SOC e Blue Team. Neste repositório eu documento os Sherlocks que concluí no Hack The Box como prática de estudo em laboratório.

São 18 labs concluídos, todos de dificuldade Very Easy, cobrindo DFIR, análise de malware e threat intelligence. Em cada arquivo eu conto o cenário, o que eu investiguei, os achados principais e a conclusão que tirei da investigação.

Ferramentas que eu usei nesses labs: Wireshark nos labs de tráfego, CyberChef nos que pedem decodificação, MFTECmd, ShellBags Explorer e Timeline Explorer em forense Windows, e MITRE ATT&CK nos labs de threat intelligence.

## Labs documentados

- [Brutus](brutus.md): brute force SSH e persistência em Linux
- [Assistant](assistant.md): acesso remoto não autorizado e coleta de dados em Windows
- [SSHole](sshole.md): tráfego suspeito e exploração em jumpbox
- [Baggage](baggage.md): artefatos ShellBags e acesso a dados sensíveis
- [PhantomRing](phantomring.md): análise estática de agente pós exploração
- [MangoBleed](mangobleed.md): exploração de vulnerabilidade MongoDB e acesso remoto
- [RomCom](romcom.md): alerta Defender, WinRAR e documento isca em hospital
- [Operation Blackout 2025 Phantom Check](operation-blackout-2025-phantom-check.md): checagens anti virtualização em logs de eventos
- [Dream Job 1](dream-job-1.md): campanha de espionagem Operation Dream Job
- [SmartyPants](smartypants.md): ransomware, coleta de documentos e exfiltração em nuvem
- [UFO 1](ufo-1.md): grupo Sandworm e técnicas MITRE ATT&CK
- [CrownJewel 2](crownjewel-2.md): dump de NTDS.dit e persistência em domínio
- [CrownJewel 1](crownjewel-1.md): NTDS.dit, shadow copy e conta administradora comprometida
- [Reaper](reaper.md): captura de rede, logs de eventos e interceptação de credenciais
- [Campfire 2](campfire-2.md): AS REP Roasting em controlador de domínio
- [Campfire 1](campfire-1.md): Kerberoasting e logs de segurança do controlador de domínio
- [Unit42](unit42.md): logs Sysmon e campanha UltraVNC trojanizado
- [BFT](bft.md): artefatos MFT e arquivo ZIP malicioso

## Os que eu mais recomendo para quem avalia meu perfil SOC

Reaper, porque eu correlacionei captura de rede com logs de eventos a partir de um alerta de SIEM, que é o fluxo de triagem de um analista N1.

Campfire 1, porque eu investiguei Kerberoasting com logs de segurança do controlador de domínio, PowerShell e prefetch.

Unit42, porque eu analisei malware processo a processo com logs Sysmon, timestomping e exfiltração.
