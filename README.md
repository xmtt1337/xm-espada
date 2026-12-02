# XM Espada

Troca a setinha do mouse por uma espada de pixel art (estilo bloquinho, desenho próprio). A ponta da
espada é o lugar do clique.

- A setinha normal vira a espada.
- A mãozinha de link vira a espada com um brilhinho.
- "Abrindo programa" vira a espada com uma ampulheta.
- **Clique esquerdo:** a espada dá um golpe (levanta e desce) e solta faíscas onde você clicou.

## Bichos

De vez em quando (poucos, um grupo por vez) aparece alguém entrando pela beirada da tela:

- **Pintinhos:** bicam o chão, fazem PIU e seguem a espada como se ela fosse a mãe.
- **Bombinha de dinamite:** vê a espada, vem atrás, acende o pavio (TSSS) e explode. Uma espadada apaga o
  pavio; afastar a espada também.
- **Mini zumbi montado na galinha:** correm pra lá e pra cá. Derrubado, o zumbi vai atrás da galinha para
  montar de novo.

Com a espada:

- **Clique num bicho:** espadada. Ele pisca vermelho e voa pra trás; com 2 ou 3, vira fumaça.
- **Segurar ou arrastar:** o bicho fica pendurado na ponta da espada.
- **Soltar com o mouse andando:** arremessa (e acerta quem estiver no caminho).
- **Bombinha no colo:** acende o pavio sozinha, então é melhor jogar longe. A explosão derruba quem
  estiver perto e acende as outras bombinhas.

Somem em vídeo ou jogo de tela cheia.

Um arquivo só (`espada.exe`). Windows 10/11 64 bits.

## Instalar (PowerShell)

```powershell
$ProgressPreference='SilentlyContinue'; $d="$env:LOCALAPPDATA\XM Espada"; Stop-Process -Name espada -ErrorAction SilentlyContinue; New-Item -ItemType Directory -Force $d | Out-Null; Invoke-WebRequest "https://github.com/xmtt1337/xm-espada/releases/latest/download/espada.exe" -OutFile "$d\espada.exe"; Start-Process "$d\espada.exe"
```

Rodar de novo o mesmo comando atualiza para a versão mais recente.

## Menu (ícone da espada perto do relógio)

- **Clique no ícone:** liga/desliga a espada.
- **Material:** Diamante, Ferro, Ouro, Pedra, Madeira, Rubi.
- **Tamanho:** Pequena (17 px), Normal (34 px), Grande (51 px), Enorme (68 px).
- **Golpe ao clicar** e **Faíscas no clique:** liga/desliga cada um.
- **Bichos:** Nenhum, Poucos (padrão) ou Mais; chamar um agora; mandar todos embora.
- **Iniciar com o Windows.**
- **Sair:** a setinha normal volta na hora.

Não mexe nas configurações de mouse do Windows: a troca só vale enquanto o programa está aberto e ligado.
Se ele for fechado à força, reiniciar o PC (ou abrir e sair do programa) traz a setinha normal de volta.
