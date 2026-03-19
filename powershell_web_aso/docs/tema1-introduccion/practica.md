# Pràctica

## Objectiu

Aplicar els continguts inicials de PowerShell:
- cmdlets
- ajuda
- variables
- sistema de fitxers
- pipes
- redirecció
- execution policy

---

## Exercici 1. Identificació de l'entorn

Mostra a pantalla:
1. La versió de PowerShell.
2. El directori actual.
3. El nom de l'usuari del sistema.

### Resultat esperat
L'alumnat hauria d'utilitzar almenys una variable automàtica o d'entorn.

---

## Exercici 2. Descobriment de cmdlets

Troba:
1. Dos cmdlets relacionats amb processos.
2. Dos cmdlets relacionats amb serveis.
3. Dos cmdlets relacionats amb fitxers o carpetes.

### Condició
No val escriure'ls de memòria: s'han de descobrir amb `Get-Command`.

---

## Exercici 3. Ajuda integrada

Consulta l'ajuda de `Get-Process` i de `Get-Service`.

### Tasca
Anota:
- per a què serveix cada cmdlet
- un exemple d'ús de cadascun

---

## Exercici 4. Variables

Crea variables amb aquesta informació:
- nom del mòdul
- nom de l'alumne
- número de pràctica
- si la pràctica està lliurada o no

Mostra després tota la informació amb `Write-Host`.

### Extra
Mostra també el tipus de dada d'almenys dues variables.

---

## Exercici 5. Sistema de fitxers

Dins d'una carpeta de treball:
1. Crea una carpeta anomenada `PS_Practica1`.
2. Entra dins de la carpeta.
3. Crea un fitxer `resultat.txt`.
4. Comprova si existeix.

---

## Exercici 6. Redirecció

Guarda en un fitxer:
1. La llista de processos.
2. La llista de serveis.

### Pista mínima
Caldran dos fitxers diferents o bé append sobre un mateix fitxer.

---

## Exercici 7. Pipeline

Mostra únicament:
1. Els serveis aturats.
2. Els 5 processos amb més consum de CPU.

### Condició
Cal utilitzar pipeline en tots dos casos.

---

## Exercici 8. Execution Policy

Consulta la política d'execució actual i anota:
- quin valor tens
- què creus que implica

### Reflexió curta
Per què un sistema pot bloquejar l'execució d'scripts per defecte?

---

## Repte final

Crea un script anomenat `01_info_entorn.ps1` que mostri:
- usuari actual
- equip
- versió PowerShell
- directori actual
- data i hora

### Ampliació
Redirigeix la sortida del script a un fitxer de log.

---

## Criteris d'autoavaluació

- Sap utilitzar `Get-Command`.
- Sap consultar `Get-Help`.
- Sap crear i mostrar variables.
- Sap crear fitxers i carpetes.
- Entén la diferència entre visualitzar i redirigir.
- Utilitza pipeline de manera bàsica.
