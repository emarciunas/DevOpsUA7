# Techninės dokumentacijos planas: Sistema „CloudBackup Pro“

> [!NOTE]
> Šis dokumentacijos planas skirtas sistemų administratoriams ir DevOps inžinieriams, diegiantiems bei prižiūrintiems automatizuotą atsarginių kopijų valdymo platformą.

## 1. Įvadas (Introduction)

### 1.1. Sistemos apžvalga ir paskirtis

- **Pagrindinė problema:** Centralizuotas įmonės serverių ir duomenų bazių atsarginių kopijų kūrimas bei atkūrimas.
- **Sistemos vertė:** Užtikrina duomenų saugumą, automatizuoja kopijavimo tvarkaraščius ir sumažina prastovų laiką įvykus incidentui.

### 1.2. Tikslinė auditorija ir dokumentacijos struktūra

- **Sistemų administratoriai:** Diegimas, konfigūracija, kasdienė priežiūra.
- **Programuotojai / DevOps:** Integracija per REST API ir automatizavimo skriptus.
- **Saugumo specialistai:** Šifravimo standartai, prieigos teisių valdymas ir audito žurnalai.

### 1.3. Sistemos architektūra

- *K*omponentų aprašymas:** Valdymo serveris (*Control Plane*), duomenų agentai (*Backup Agents*) ir debesijos saugykla (*Object Storage*).
- **Vizualinė schema:** Duomenų srautų diagrama tarp kliento serverių ir saugyklos.

```mermaid
flowchart LR
    Agent[Serverio agentas] -->|Šifruotas srautas| Server[Valdymo serveris]
    Server --> Storage[(Debesijos saugykla)]
    Admin([Administratorius]) -->|HTTPS / API| Server
```
[Pavyzdys nuorodos](https://www.linkedin.com/feed/)


| Stulpelis 1 | Stulpelis 2 |
| --- | --- |
| Reikšmė 1 | Reikšmė 2 |
| Reikšmė 3 | Reikšmė 4 |
