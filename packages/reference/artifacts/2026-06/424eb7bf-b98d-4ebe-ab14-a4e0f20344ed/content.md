# Capella Object Type Taxonomy v1.0

## Phases: OA → SA → LA → PA → EPBS

## capella-fabric Object Type Keys by Phase

| Key | OA | SA | LA | PA | EPBS |
|---|---|---|---|---|---|
| `Component` | Entity | SystemComponent | LogicalComponent | PhysicalComponent | ConfigurationItem |
| `Function` | OperationalActivity | SystemFunction | LogicalFunction | PhysicalFunction | — |
| `Actor` | OperationalActor | SystemActor | LogicalActor | PhysicalActor | — |
| `Interface` | CommunicationMean | FunctionalExchange | FunctionalExchange | FunctionalExchange | — |
| `ComponentExchange` | — | ✓ | ✓ | ✓ | — |
| `PhysicalLink` | — | — | — | ✓ | — |
| `Requirement` | — | — | — | ✓ | — |
| `Capability` | OperationalCapability | SystemCapability | — | — | — |
| `Diagram` | OAB | SAB | LAB | PAB | EPBS |

## Cross-Phase Relationships
- **Realization:** LA → SA; PA → LA
- **Allocation:** Functions allocated to components at each phase
- **Traceability:** Requirements traced OA → EPBS

*SEKP reference · v1.0 · 2026-06-05*
