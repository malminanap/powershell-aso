# Teoria

## 1. Què és PowerShell

PowerShell és un **shell** i alhora un **llenguatge d'scripting** orientat a l'automatització i a l'administració de sistemes Windows. A diferència de shells més clàssics, treballa amb **objectes** i no només amb text.

### Idees clau
- Permet executar ordres interactives.
- Permet escriure scripts `.ps1`.
- Està molt orientat a l'administració del sistema.
- Utilitza **cmdlets** amb format **Verb-Noun**.

Exemples:

```powershell
Get-Process
Get-Service
Get-ChildItem
```

## 2. Evolució i versions

Històricament, PowerShell va néixer molt vinculat a Windows. Amb el temps ha evolucionat cap a **PowerShell 7**, més modern i multiplataforma.

=== "PowerShell clàssic"
    - Més lligat a Windows.
    - Sovint trobat com a Windows PowerShell 5.1.
    - Molt habitual en entorns corporatius antics.

=== "PowerShell 7+"
    - Més modern.
    - Multiplataforma.
    - Recomanable per nous entorns de laboratori, quan sigui compatible.

!!! note
    A classe et pot interessar comentar que molts entorns AD encara funcionen amb eines pensades per a Windows PowerShell, així que convé conèixer ambdós contextos.

## 3. Diferències amb CMD i Bash

| Entorn | Tipus de treball | Filosofia principal |
|---|---|---|
| CMD | Text | Comandes tradicionals de Windows |
| Bash | Text | Shell molt estès en entorns Linux |
| PowerShell | Objectes | Administració i automatització orientada a objectes |

### Idea important
En PowerShell, quan fem un pipeline, normalment **passem objectes** d'un cmdlet a un altre.

```powershell
Get-Process | Sort-Object CPU -Descending
```

## 4. Crear i executar scripts

Els scripts de PowerShell solen guardar-se amb extensió `.ps1`.

Exemple mínim:

```powershell
Write-Host "Hola, PowerShell"
```

Per executar-lo:

```powershell
.\script.ps1
```

### Bones pràctiques inicials
- Guarda els scripts dins d'una carpeta clara.
- Utilitza noms descriptius.
- Afegeix comentaris si el script creix.
- Prova primer scripts petits i després els combines.

## 5. Entorn de treball

Pots treballar amb:
- **PowerShell Console**
- **Windows Terminal**
- **Editors com VS Code**
- En alguns entorns antics, **PowerShell ISE**

### Recomanació docent
Per al curs, el més pràctic és:
- **Windows Terminal o consola PowerShell** per executar
- **VS Code** per editar scripts

## 6. Què és un cmdlet

Un **cmdlet** és una ordre pròpia de PowerShell, generalment amb estructura:

```text
Verb-Noun
```

Exemples comuns:

```powershell
Get-Help
Get-Command
Get-Process
Get-Service
Get-Location
Set-Location
```

## 7. Obtenir ajuda

Per consultar ajuda:

```powershell
Get-Help Get-Process
Get-Help Get-Process -Examples
Get-Help Get-Process -Full
```

També és útil descobrir ordres:

```powershell
Get-Command
Get-Command -Noun Service
Get-Command -Verb Get
```

## 8. Variables

Les variables en PowerShell comencen amb `$`.

```powershell
$nom = "Mario"
$edat = 39
$actiu = $true
```

Es poden mostrar així:

```powershell
Write-Host $nom
Write-Host "Nom: $nom"
```

### Variables automàtiques i d'entorn

Exemples útils:

```powershell
$HOME
$PWD
$PSVersionTable
$env:USERNAME
$env:COMPUTERNAME
```

## 9. Tipus de dades

PowerShell treballa amb diferents tipus de dades.

```powershell
$nom = "Anna"         # String
$edat = 20            # Integer
$preu = 19.95         # Double
$actiu = $true        # Boolean
$data = Get-Date      # DateTime
```

També pots comprovar el tipus:

```powershell
$edat.GetType().Name
```

## 10. Treball amb el sistema de fitxers

Cmdlets habituals:

```powershell
Get-ChildItem
Set-Location
New-Item
Remove-Item
Copy-Item
Move-Item
Test-Path
```

Exemples:

```powershell
Get-ChildItem
Set-Location C:\Temp
New-Item -Path .\prova.txt -ItemType File
Test-Path .\prova.txt
```

## 11. Redirecció i pipes

### Pipe
Permet enviar la sortida d'un cmdlet a un altre:

```powershell
Get-Service | Where-Object Status -eq "Stopped"
```

### Redirecció
Permet enviar la sortida a fitxer:

```powershell
Get-Process > processos.txt
Get-Service >> serveis.txt
```

## 12. Cmdlets per mostrar informació

Exemples útils per començar:

```powershell
Get-Date
Get-Location
Get-Host
Get-Process
Get-Service
Get-ComputerInfo
```

## 13. Execution Policy

PowerShell incorpora una política de control per a l'execució de scripts.

Exemple de consulta:

```powershell
Get-ExecutionPolicy
Get-ExecutionPolicy -List
```

Exemple de canvi:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

!!! warning
    Aquesta configuració s'ha d'explicar amb prudència. L'objectiu no és "desactivar seguretat", sinó entendre per què de vegades un script no s'executa i com actuar correctament.

## 14. Resum del tema

En aquest primer tema l'alumnat hauria de quedar-se amb aquestes idees:
- PowerShell és una eina d'administració i scripting.
- Es basa en cmdlets i objectes.
- Permet treballar amb fitxers, processos, serveis i molt més.
- Les variables i el pipeline seran claus a partir d'aquí.
- L'execució d'scripts pot estar limitada per la policy.
