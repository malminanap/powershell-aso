# Exemples guiats

## 1. Descobrir l'entorn de PowerShell

```powershell
Get-Host
$PSVersionTable
Get-Location
```

### Què observar
- Quin host s'està utilitzant.
- Quina versió de PowerShell tens.
- En quina ruta estàs treballant.

---

## 2. Descobrir cmdlets

```powershell
Get-Command
Get-Command -Verb Get
Get-Command -Noun Process
```

### Activitat ràpida
Busca un cmdlet relacionat amb serveis i un altre relacionat amb fitxers.

---

## 3. Consultar ajuda

```powershell
Get-Help Get-Service
Get-Help Get-Service -Examples
```

### Pregunta per a classe
Quina diferència hi ha entre `Get-Help` i `Get-Command`?

---

## 4. Variables bàsiques

```powershell
$nom = "Alumne1"
$modul = "ASO"
$hores = 6

Write-Host "Usuari: $nom"
Write-Host "Mòdul: $modul"
Write-Host "Hores setmanals: $hores"
```

### Variant
Prova a canviar el tipus d'una variable:
```powershell
$hores = "sis"
$hores.GetType().Name
```

---

## 5. Variables automàtiques i d'entorn

```powershell
Write-Host $HOME
Write-Host $PWD
Write-Host $env:USERNAME
Write-Host $env:COMPUTERNAME
```

### Idea docent
Aprofita aquest exemple per comentar diferència entre:
- variables pròpies
- variables automàtiques
- variables d'entorn

---

## 6. Treball bàsic amb fitxers

```powershell
Set-Location C:\Temp
New-Item -Name "prova.txt" -ItemType File
Get-ChildItem
Test-Path .\prova.txt
```

### Extensió
Afegeix una carpeta i comprova si existeix:
```powershell
New-Item -Name "logs" -ItemType Directory
Test-Path .\logs
```

---

## 7. Redirecció de sortida

```powershell
Get-Process > processos.txt
Get-Service > serveis.txt
```

### Pregunta
Quina diferència hi ha entre `>` i `>>`?

---

## 8. Primer pipeline útil

```powershell
Get-Service | Where-Object Status -eq "Stopped"
```

### Versió una mica més avançada

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
```

### Què observar
- `Get-Process` obté objectes.
- `Sort-Object` ordena.
- `Select-Object` limita la sortida.

---

## 9. Mostrar informació del sistema

```powershell
Get-Date
Get-ComputerInfo
Get-Process
Get-Service
```

### Recomanació
No mostris tot `Get-ComputerInfo` a classe sense filtrar. És millor seleccionar algunes propietats.

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, CsName
```

---

## 10. Execution Policy

```powershell
Get-ExecutionPolicy
Get-ExecutionPolicy -List
```

Exemple de configuració habitual en entorns de pràctica:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

!!! tip
    Fes que l'alumnat provi primer l'error típic d'execució d'un `.ps1` i després expliqueu la solució correcta.
