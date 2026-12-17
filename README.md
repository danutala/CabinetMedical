# Gestionarea Cabinet Medical

Aplicație pentru gestionarea activității unui cabinet medical, concepută pentru a centraliza evidența pacienților, programările, consultațiile și documentația medicală într-un flux rapid și organizat.

> **Autor design UI/UX:** Talalaev Daniel (`P-2523`)

---

## Resurse și documentație vizuală

- **Prototip / Design Figma:** [Deschide proiectul în Figma (Talalaev Daniel — P-2523)] https://www.figma.com/design/nf5HMS8JLOl03hWgaAqmOy/Gestionare-Cabinet-Mediical?node-id=0-1&p=f
- **Diagrame UML (PlantUML):** [Vezi diagramele PlantUML în repository](./docs/UML/) *(sau [Link direct PlantUML]https://plantuml.com/

---

## Ce face aplicația

- **Gestionarea pacienților:** adăugarea, editarea, căutarea și consultarea fișei pacientului (date de contact, istoric medical, alergii, observații).
- **Programări și calendar:** planificarea consultațiilor, gestionarea intervalelor orare, modificarea sau anularea programărilor și evitarea suprapunerilor.
- **Fișe de consultație și tratament:** înregistrarea diagnosticului, recomandărilor medicale, rețetelor/tratamentelor și a istoricului vizitelor.
- **Gestionarea personalului / medicilor:** administrarea conturilor, specializărilor și disponibilității cadrelor medicale (dacă este cazul în sistem).
- **Rapoarte și statistici de bază:** vizualizarea rapidă a numărului de programări, pacienți activi sau consultații pe perioade.

---

## Arhitectură și diagrame (PlantUML)

Diagramele de modelare a sistemului sunt realizate cu **PlantUML** pentru a documenta structura și fluxurile aplicației:

- **Diagrama Cazurilor de Utilizare (Use Case):** prezintă rolurile (recepționer/administrator, medic, pacient) și acțiunile principale.
- **Diagrama de Clase (Class Diagram):** descrie entitățile principale (`Pacient`, `Medic`, `Programare`, `Consultatie`, `Tratament` etc.) și relațiile dintre ele.
- **Diagrame de Secvență / Activitate:** ilustrează fluxurile critice (ex.: realizarea unei programări, înregistrarea unei consultații).

Exemplu de includere a unei diagrame exportate (`.png` / `.svg`) în README:

```markdown
