Across all five categories assessed so far (Requirements, Architecture, Design, Development, Operations — 65 patterns total), here are the ones that passed **4 or fewer** of the 11 Core Quality Principles:

| Pattern | Category | Passes | Fails |
|---|---|---|---|
| [use-energy-efficient-hardware](docs/architecture/technology-selection/use-energy-efficient-hardware.md) ("Use cloud native processor VMs") | Architecture | **3** | 2, 4, 5, 7, 8, 9, 10, 11 |
| [optimize-impact-on-customer-equipment](docs/requirements/optimize-impact-on-customer-equipment.md) | Requirements | 4 | 3, 4, 5, 7, 8, 9, 10 |
| [evaluate-using-a-service-mesh](docs/architecture/system-topology/evaluate-using-a-service-mesh.md) ("Use a service mesh only if needed") | Architecture | 4 | 1, 4, 5, 7, 8, 9, 10 |
| [reduce-network-traversal-between-VMs](docs/architecture/system-topology/reduce-network-traversal-between-VMs.md) | Architecture | 4 | 1, 2, 5, 6, 7, 8, 10 |
| [energy-efficent-framework](docs/architecture/technology-selection/energy-efficent-framework.md) ("Select a more energy efficient AI/ML framework") | Architecture | 4 | 1, 5, 6, 7, 8, 9, 10 |
| [energy-efficent-models](docs/architecture/technology-selection/energy-efficent-models.md) ("Use energy efficient AI/ML models") | Architecture | 4 | 1, 2, 5, 7, 8, 9, 10 |
| [minify-web-assets](docs/development/web-performance/minify-web-assets.md) | Development | 4 | 1, 5, 7, 8, 9, 10, 11 |

**Six of the seven are in Architecture** — that category's `technology-selection` folder in particular (3 of its 5 patterns land here) is the weakest spot found across the whole review. Operations and Design had none at this threshold, despite Operations carrying the worst *duplication* problem — its individual patterns were generally thin/incomplete rather than fundamentally broken on this many fronts at once.

Common thread across all seven: every one of them fails **Principle 5 (Complete Required Sections)** and **Principle 10 (Trade-off Visibility)** — all seven are missing Cost Impact — plus most also fail **Principle 8 (Testable Assumptions)**. Two of them (`energy-efficent-framework`, `energy-efficent-models`) are the literal "None"/"None" stub patterns flagged earlier. `use-energy-efficient-hardware` is the single weakest pattern found in this entire five-category review.
