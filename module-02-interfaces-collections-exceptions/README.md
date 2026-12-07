# Module 02 — Interfaces, Collections & Exceptions ("Clinic Lite")

**Maps to:** `student showcase apps/obgyn-clinic-detailed-plan.md`, Phase 0, Week 3 — the end-of-phase milestone.

Still no database, still no Spring — but the domain model gets its first real structural upgrade, and this shape (interface + `List<T>` + checked exception on miss) is the pattern every later module repeats.

## What's demonstrated here

| Concept | Where |
|---|---|
| Interfaces & polymorphism | `Person` implemented by both `Patient` and `Doctor`; `printContact(Person p)` works for either |
| `ArrayList<T>` | replaces the fixed array / `Vector` from Module 01 |
| Streams (light touch) | `findPatientByName` uses `.stream().filter().findFirst()` |
| Custom checked exceptions | `PatientNotFoundException`, `DoctorNotFoundException` — force callers to handle the miss instead of getting `null` or a crash |
| try/catch at the call site | `searchPatient`, `removePatient` in `ClinicLiteApp` |

## Project layout

```
module-02-interfaces-collections-exceptions/
└── src/
    └── com/obgynclinic/
        ├── model/
        │   ├── Person.java
        │   ├── Patient.java
        │   └── Doctor.java
        ├── exceptions/
        │   ├── PatientNotFoundException.java
        │   └── DoctorNotFoundException.java
        └── app/
            └── ClinicLiteApp.java
```

## How to compile and run

```bash
cd obgyn-clinic-app/module-02-interfaces-collections-exceptions/src
javac com/obgynclinic/model/*.java com/obgynclinic/exceptions/*.java com/obgynclinic/app/*.java
java com.obgynclinic.app.ClinicLiteApp
```

## Try this

1. Search for a patient that doesn't exist — confirm you get a clean message, not a stack trace or silent `null`.
2. Add a patient and a doctor, then run option 5 — `printContact(Person p)` is called with two different concrete types, the first real polymorphism moment.
3. Remove a patient twice in a row — the second attempt should raise `PatientNotFoundException` again, proving the exception path is reused, not a one-off `if`.

## What's next (Module 03 preview)

Every restart wipes `patients`/`doctors` back to empty `ArrayList`s. Module 03 replaces this in-memory-only app with a real Spring Boot REST API — still backed by an in-memory `List` inside a `@Service` for now, but reachable over HTTP instead of a terminal menu. Persistence to MySQL lands in Module 04.
