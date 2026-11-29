# Parquet.TypeProvider Documentation Index

Welcome to the technical documentation for `Parquet.TypeProvider`.

## Documentation Map

1. 📐 [**01 - Architecture & Design**](01-ARCHITECTURE-PLAN.md)
   - High-level architecture, design-time vs runtime assemblies, type erasure, and memory model.
3. 🔠 [**03 - Type Mappings Specification**](03-TYPE-MAPPINGS.md)
   - Comprehensive matrix of Parquet physical and logical types mapped to F# types and `option<'T>`.
4. 🛠️ [**04 - API Design & Usage Patterns**](04-API-DESIGN.md)
   - Surface area for synchronous, asynchronous, streaming, and direct column array access.
5. ⚡ [**05 - Testing Strategy & Benchmarks**](05-TESTING-AND-BENCHMARKS.md)
   - Multi-scale BenchmarkDotNet suite, binary compatibility verification, and CI automation.
6. 🧪 [**06 - Testing, Consumption, & F# Language Integration**](06-TESTING-AND-CONSUMPTION-PLAN.md)
   - In-depth plan covering full test coverage, local package consumer testing, F#-bespoke type behaviors, and samples.
7. 🏛️ [**07 - F# Software Foundation Ecosystem & Dependencies**](07-ECOSYSTEM-AND-DEPENDENCIES.md)
   - Architectural standards, F# Software Foundation (`fsprojects`) governance, and technical rationale for `FSharp.Control.TaskSeq` and `FSharp.TypeProviders.SDK`.
