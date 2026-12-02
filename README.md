# XM Espada

Troca a setinha do mouse por uma espada de pixel art (estilo bloquinho, desenho próprio). A ponta da
espada é o lugar do clique.

- A setinha normal vira a espada.
- A mãozinha de link vira a espada com um brilhinho.
- "Abrindo programa" vira a espada com uma ampulheta.
- **Clique esquerdo:** a espada dá um golpe (levanta e desce) e solta faíscas onde você clicou.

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
- **Iniciar com o Windows.**
- **Sair:** a setinha normal volta na hora.

Não mexe nas configurações de mouse do Windows: a troca só vale enquanto o programa está aberto e ligado.
Se ele for fechado à força, reiniciar o PC (ou abrir e sair do programa) traz a setinha normal de volta.
