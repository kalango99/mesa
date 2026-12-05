# MESA: quanto da memória do seu PC tá ocupada

Um comando do Windows que mostra quanto da memória (a mesa) tá ocupada, quem tá ocupando e se cabe mais um pente.
Ele só lê: não instala nada, não apaga nada e não muda nada no PC.

Do Reel do [@marcos.kalango](https://www.instagram.com/marcos.kalango/) sobre o notebook de 4 GB que trava.

## Passo a passo

1. No Windows, clique com o botão direito no **Iniciar** e abra o **Terminal** (no Windows 10, o **Windows PowerShell**).
2. Copie o comando abaixo. O botão de copiar fica no canto direito da caixa.
3. Cole no Terminal (Ctrl+V ou o botão direito do mouse) e aperte **Enter**.

```powershell
$o=Get-CimInstance Win32_OperatingSystem;$t=$o.TotalVisibleMemorySize/1MB;$u=$t-$o.FreePhysicalMemory/1MB;$L=$o.TotalVirtualMemorySize/1MB;$c=$L-$o.FreeVirtualMemory/1MB;$g=(Get-CimInstance Win32_PageFileUsage|measure CurrentUsage -Sum).Sum/1KB;$n=@(Get-CimInstance Win32_PhysicalMemory).Count;$e=(Get-CimInstance Win32_PhysicalMemoryArray|?{$_.Use -eq 3}|select -f 1).MemoryDevices;"";"Mesa (memoria): {0:N1} GB"-f $t;"Ocupada agora: {0:P0}"-f($u/$t);"Na gaveta (disco): {0:N1} GB"-f $g;"Pentes: $n de $e lugares";"";"Quem mais ocupa:";Get-Process|group ProcessName|%{[pscustomobject]@{N=$_.Name;M=($_.Group|measure WorkingSet64 -Sum).Sum}}|sort M -d|select -f 5|%{"  {0}: {1:N1} GB"-f $_.N,($_.M/1GB)};"";if($u/$t -gt .9 -or $c/$L -gt .9){"Mesa cheia: fecha o que nao ta usando."}elseif($c -gt $t -or $u/$t -gt .75){"Mesa no limite: o Windows ja usa a gaveta."}else{"Sobra mesa."};if($n -lt $e){"Tem lugar livre: cabe mais um pente."};""
```

## O que aparece

Assim saiu no PC do Marcos, com 64 GB, em 05/12/2026:

```text
Mesa (memoria): 63,7 GB
Ocupada agora: 38%
Na gaveta (disco): 0,0 GB
Pentes: 4 de 4 lugares

Quem mais ocupa:
  Antigravity IDE: 3,5 GB
  claude: 2,3 GB
  chrome: 1,8 GB
  GoogleDriveFS: 1,7 GB
  svchost: 1,6 GB

Sobra mesa.
```

| Linha | O que quer dizer |
|---|---|
| Mesa (memoria) | o tamanho total da memória |
| Ocupada agora | quanto dela tá em uso neste momento |
| Na gaveta (disco) | quanto o Windows já jogou para o disco porque a mesa encheu. O disco é bem mais lento que a memória: é aqui que o PC começa a travar |
| Pentes | quantos lugares de memória estão ocupados, de quantos existem |
| Quem mais ocupa | os 5 programas que mais pesam agora |

## E agora

- **Sobra mesa.** A memória não é o problema.
- **Mesa no limite** ou **Mesa cheia.** Feche o que não tá usando. No Chrome, entre em **Configurações**, **Desempenho**
  e ligue a **Economia de memória**.
- **Tem lugar livre: cabe mais um pente.** Leve o modelo do notebook numa loja de informática, que eles acham o pente
  certo.
- **Vai comprar outro?** 16 GB no mínimo.

Em alguns notebooks a memória vem soldada na placa, e a contagem de pentes pode não bater. Na dúvida, a loja confirma
pelo modelo.

## Com uma IA

- Quer conferir antes de rodar? Cole o comando no ChatGPT, no Gemini ou no Claude e pergunte o que ele faz.
- Usa uma IA no computador (Claude Code, Codex, Gemini CLI)? Mande o link deste repositório e peça para ela rodar o
  comando e explicar o resultado.

## Só no Windows

No Mac e no Linux o comando não roda.

Licença MIT.
