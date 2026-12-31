![Samurai Shodown RPG em português do Brasil](imagens/topo.png)

*Samurai Shodown RPG* (*Shinsetsu Samurai Spirits: Bushidou Retsuden*) de Neo Geo CD, com textos em português do Brasil. As vozes são as originais.

**Tradução por [@GuhClemente](https://youtube.com/@GuhClemente)**

**Discord:** [Guh and Friends](https://discord.gg/rUDHaXDTPD), para falar das traduções, e [Karamelo Emu](https://discord.gg/tXKCvvybWq), para o emulador.

## Baixar

| O que é | Download | Tamanho |
|---|---|---|
| **Patches para CHD e para BIN/CUE** | [Samurai_Shodown_RPG_PTBR.zip](https://github.com/GuhClemente/Samurai-Shodown-RPG-NeoGeoCD-PTBR/releases/latest/download/Samurai_Shodown_RPG_PTBR.zip) | 1,7 MB |

[Ver todas as versões](https://github.com/GuhClemente/Samurai-Shodown-RPG-NeoGeoCD-PTBR/releases)

> **O jogo não vem junto.** Você precisa da sua própria cópia: jogo já com o **patch em inglês 1.10**. Guarde o seu original.

## Qual versão do jogo usar

O jogo é de **Neo Geo CD**, versão **japonesa**, *Shinsetsu Samurai Spirits: Bushidou Retsuden*, já com o **patch em inglês 1.10** aplicado. O disco japonês sem esse patch não serve, nem as versões de PlayStation e Saturn.

| Sua cópia | Patch | Tamanho exato |
|---|---|---|
| **CHD** | `Samurai Shodown RPG PT-BR (CHD).xdelta` | 302.296.181 bytes |
| **BIN/CUE**, arquivo da Track 01 | `Samurai Shodown RPG PT-BR (Track 01).xdelta` | 286.722.912 bytes |

| Seu arquivo, antes do patch | MD5 | SHA-1 |
|---|---|---|
| CHD | `10f2840b7c7516cf3bdca4195bb8fc4b` | `94cab93f90d3fc289ef2aaa6c9e96ee88f4c7f41` |
| Track 01 | `8415b3bf52d2d481a5ea5cfb8dcaf29b` | `239b2b6d53749a4c38bbd228b96e7e1a4ac981d3` |

**Como conferir no Windows:** abra o PowerShell pelo menu Iniciar, troque o caminho pelo do seu arquivo e aperte Enter.

```powershell
Get-FileHash -Algorithm MD5 -LiteralPath "C:\Jogos\jogo.chd"
```

Compare com o MD5 da tabela. Letras maiúsculas ou minúsculas não fazem diferença. Para ver o SHA-1, troque `MD5` por `SHA1`. Basta conferir um dos dois.

**O CHD não bateu?** O mesmo disco pode gerar um CHD diferente, conforme o programa que o criou. Nesse caso, use o jogo em BIN/CUE, com as faixas separadas, e o patch da Track 01.

| ![](imagens/tela1.png) | ![](imagens/tela2.png) |
|---|---|

## O que foi feito

- Diálogos, menus e itens
- Golpes e textos de combate
- Placas dos capítulos
- Tela de abertura e avisos

## Como instalar

1. Extraia o zip e faça uma cópia do seu jogo.
2. Abra o [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases).
3. Em **Original file**, escolha a cópia. Em **XDelta patch**, escolha o patch certo.
4. Clique em **Apply patch**.

Para conferir se deu certo, o arquivo em português fica com estes códigos:

| Arquivo | MD5 | SHA-1 |
|---|---|---|
| CHD | `5f9679bcb5db614820ca55c8d82d7562` | `2d9eeb714c98aa1e7061240a27bef3cec8eb1dc4` |
| Track 01 | `83f2a0b8701159f01b4a30156d4b9dcb` | `098f28833c8c66d8708f2d2f4a2d992d247ddc2e` |

No BIN/CUE, só a Track 01 muda. As outras trilhas e o `.cue` ficam como estão.

## O que já foi testado

- **Patch para CHD:** aplicado no arquivo indicado acima, sem erros.
- **Patch para BIN/CUE:** aplicado na Track 01 indicada acima, sem erros.
- **Falta:** abrir o jogo montado em BIN/CUE.

Encontrou um erro? [Conte aqui](https://github.com/GuhClemente/Samurai-Shodown-RPG-NeoGeoCD-PTBR/issues), de preferência com uma foto da tela.

## Aprenda a traduzir

Este projeto ainda não tem tutorial. Para começar, veja o [curso grátis do Alisia Dragoon](https://github.com/GuhClemente/Alisia-Dragoon-MegaDrive-PTBR), com cinco aulas e os scripts.

## Outros jogos

Todas as traduções estão na [central de jogos em português](https://github.com/GuhClemente/Traducoes-PTBR).

## Créditos e avisos

- Tradução: [@GuhClemente](https://youtube.com/@GuhClemente)
- Feito sobre a tradução em inglês 1.10 de MoriyaMug, combustocrat, Justin Gibbins e equipe.
- **Esquecemos de alguém?** Se você ajudou e seu nome não está aqui, fale com a gente no [Discord](https://discord.gg/rUDHaXDTPD) ou [por aqui](https://github.com/GuhClemente/Samurai-Shodown-RPG-NeoGeoCD-PTBR/issues), que colocamos o seu crédito.
- Projeto de fã, grátis e sem fins comerciais. *Samurai Shodown*, suas imagens, músicas e marcas pertencem aos seus respectivos donos, que não têm ligação com este trabalho.

Do mesmo autor: [Karamelo Emulador](https://karamelo-emu.com), grátis.
