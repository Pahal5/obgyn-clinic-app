# Module 01 — Console OOP

**Maps to:** `student showcase apps/obgyn-clinic-detailed-plan.md`, Phase 0, Weeks 1-2

A plain-Java, no-framework, no-database console app. Everything lives in memory and resets when the program exits — that limitation is deliberate; it's exactly the problem Module 04 (Spring Data JPA) solves later.

## What's demonstrated here

| Concept | Where |
|---|---|
| Encapsulation (`private` fields + accessors) | `Patient.java`, `Doctor.java` |
| Constructor overloading + chaining (`this(...)`) | `Patient()` ← `Patient(name, age, dueDate, phone)` |
| `static` fields/methods (clinic-wide counters) | `Patient.totalPatients`, `Doctor.totalDoctors` |
| Method overloading | `Patient.printSummary()` / `printSummary(boolean)` |
| Defensive setters | `Patient.setAge()` rejects non-positive ages |
| Arrays vs `Vector` (self-learning topic) | fixed-size `patients[]` array vs resizable `Vector<Doctor>` in `ClinicConsoleApp` |
| `Scanner`-based I/O, `do-while` menu loop | `ClinicConsoleApp.main` |

## Project layout

```
module-01-console-oop/
└── src/
    └── com/obgynclinic/
        ├── model/
        │   ├── Patient.java
        │   └── Doctor.java
        └── app/
            └── ClinicConsoleApp.java
```

## How to compile and run

No build tool needed yet (Maven arrives with Spring Boot in Module 03).

```bash
cd obgyn-clinic-app/module-01-console-oop/src
javac com/obgynclinic/model/*.java com/obgynclinic/app/*.java
java com.obgynclinic.app.ClinicConsoleApp
```

## Try this

1. Register 2-3 patients and a couple of doctors, then pick option 5 — the `static` counters reflect totals across *every* object created, not per-object.
2. Register a doctor with `yearsExperience` over 10 and confirm `[Senior]` shows up — that's `Doctor.isSenior()`.
3. Try registering more than `MAX_PATIENTS` patients to see the fixed-array limit hit — this is the seed of "why do we need a real database" that Module 04 answers.

## What's next (Module 02 preview)

Right now, `Patient` and `Doctor` share no common contract, and there's no way to search or remove a patient by name without crashing on a bad lookup. Module 02 introduces a `Person` interface, switches storage to `ArrayList`, and adds custom checked exceptions for "not found" cases.
