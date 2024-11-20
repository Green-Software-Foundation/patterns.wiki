# Patterns Project Backlog

## Pending Issues

| Pending Issues | Existing Category | New category | Overlapping with existing | Suggestions | Future Action| Action| State |
|---|---|---|---|---|---|---|---|
| [Design Category for coding patterns](https://github.com/Green-Software-Foundation/patterns/issues/91) | No | maybe | Yes | Coding practices are compiler specific | Maybe find the best practices of languages to see if they can be correlated with SCI | Close |
| [Using Complied Languages rather than Interpreted Languages](https://github.com/Green-Software-Foundation/patterns/issues/132) | No | maybe | Yes | Coding practices are compiler specific | Maybe find the best practices of languages to see if they can be correlated with SCI | Close |
| [Automatically scaledown K8s clusters](https://github.com/Green-Software-Foundation/patterns/issues/96) | Cloud | No | Yes | NA | NA | Close |
| [Azure well architected Framework patterns](https://github.com/Green-Software-Foundation/patterns/issues/108) | Yes | Yes | No | Intresting and can be put in different categories | NA | Take up |
| [Specify Pattern Reading Persona(s)](https://github.com/Green-Software-Foundation/patterns/issues/122) | No | No | No | No | Can consider the idea of persona based patterns while restructuring | Take up if restructuring patterns is picked up |
| [Collaboration with W3C web patterns](https://github.com/Green-Software-Foundation/patterns/issues/126) | Yes | Yes | NA | NA | Uplift-Check possibility | Take |
| [Add uglify pattern](https://github.com/Green-Software-Foundation/patterns/issues/323) | Web | No | No | Interesting pattern idea, could be integrated with a guide on how to do that --> And do we have real evidence that it will bring improvement? | NA | Take after restructuring |
| [Green Software Design Resource](https://github.com/Green-Software-Foundation/patterns/issues/302) | No | Yes | No | NA | NA | Take when restructuring |
| [Patterns Use Case Microsoft & DOW](https://github.com/Green-Software-Foundation/patterns/issues/297) | No | No | No | We should discuss, how we want to handel Use Cases and how we want to present them | Discuss this in a meeting | Take after restructuring? (or should we look into use cases before restructuring |
| [Multi-level caching in Web](https://github.com/Green-Software-Foundation/patterns/issues/296) | Web/Cloud | No | No | Have a look, when creating a concept on new structure of patterns | NA | Take when restructuring |
| [Adopter: Mastercard](https://github.com/Green-Software-Foundation/patterns/issues/265) | No | No | No | We have to look into, how others took our patterns and what did they do, to make them better for themself | NA | Take when restructuring |
| [Graduation of Patterns v1](https://github.com/Green-Software-Foundation/patterns/issues/263) | No | No | No | We should definitely look into that, maybe even before restructuring it. | Graduate the project so that we have v1 approved | Take before restructuring |
| [Example architectures](https://github.com/Green-Software-Foundation/patterns/issues/257) | No | No | No | Look into that when creating concept of structure for patterns | NA | Take when restructuring |
| [Integrate Energy Efficient Machine Learning patterns from academia into AI section](https://github.com/Green-Software-Foundation/patterns/issues/127) | AI | No | No | Intresting pattern idea might need to look into possible association with SCI | NA | Take when restructuring |
| [For Data Compression use ZTSD instead of gzip](https://github.com/Green-Software-Foundation/patterns/issues/162) | NA (maybe cloud but not really) | No | Yes | Can be absorbed into the existing pattern for compressing data | NA | Take while restructuring |
| ["Right-sizing" Kubernetes Instances](https://github.com/Green-Software-Foundation/patterns/issues/164) | In cloud | No | Yes | Can be absorbed into the existing pattern | Do we need a section for k8s patterns, it not really all Cloud | Close |
| [Add additional description field](https://github.com/Green-Software-Foundation/patterns/issues/184) | NA | NA | NA | Shown as ongoing, looks like done | Look to see if all task related to this is done |
| [Green Software Architecture Patterns](https://github.com/Green-Software-Foundation/patterns/issues/254) | No | yes (Architecture) | No | Have a look, when creating a concept on new structure of patterns | NA | Take when restructuring |
| [AVEVA - Share their story of adopting Principles & Patterns](https://github.com/Green-Software-Foundation/patterns/issues/247) | No | No | No | Have a look, when creating a concept on new structure of patterns | NA | Take when restructuring |
| [The Green Web Dev Book](https://github.com/Green-Software-Foundation/patterns/issues/244) | No | No | No | Really interesting, it is material which we can use to look into it | NA | Take when restructuring |
| [Improve deprecate gifs for animated image pattern](https://github.com/Green-Software-Foundation/patterns/issues/235) | No | No | No | Improvement for one pattern. We have to look into it, how this pattern will evolve then restructuring it | NA | Take after restructuring |
| [Add Autonomous Optimization of Compute & Storage Resources as New Pattern](https://github.com/Green-Software-Foundation/patterns/issues/226) | Yes | No | No | Look into that topic after we had our discussion about restructering | NA | Take after restructuring |
| [Green DevOps: Sustainable CI/CD](https://github.com/Green-Software-Foundation/patterns/issues/225) | NO | No | No | Look into that topic after we had our discussion about restructering | NA | Take after restructuring |
| [Make patterns more abstract and not so fine grained - General Strategy?](https://github.com/Green-Software-Foundation/patterns/issues/217) | NO | No | No | This is a good point to discuss in the way of restructuring it | NA | Take when resturcutering |
| [Add Business Intelligence / Data Visualisation / Reporting tag?](https://github.com/Green-Software-Foundation/patterns/issues/215) | No | Yes | No | Makes sense when restructuring | NA | Take when restructuring |
| [Implement efficient indexing](https://github.com/Green-Software-Foundation/patterns/issues/214) | No | Yes | No | Makes sense after restructuring | NA | Take after restructuring |
| [Tie patterns to use cases](https://github.com/Green-Software-Foundation/patterns/issues/213) | No | No | No | Interesting, we should look into that topic when restructuring | NA | Take when restructuring |
| [Resource Management for Pods & Containers](https://github.com/Green-Software-Foundation/patterns/issues/211) | No | No | No | Interesting, we should look into that topic after we finished restructuring | NA | Take after restructuring |
| [Add emissions reporting and optional button to contribute to offset in header](https://github.com/Green-Software-Foundation/patterns/issues/195) | No | No | No | Interesting idea, we have to follow up, but I would also add this to the wiki for future ideas and close this | NA | Close |
| [Patterns Party & Speaker Deck](https://github.com/Green-Software-Foundation/patterns/issues/193) | No | No | No | Interesting idea, I think we have to look into, what we currently have|  NA | Take after restructuering |
 

## Grouping Chart

```mermaid
graph TD;
    A[Patterns]
    A-->B[Compiler Specific]
    A-->C[Cloud]
    A-->D[Web]
    A-->E[AI]
    A-->F[Uncategorized]
    
    B-->G[Design Category for coding patterns]
    B-->H[Using Complied Languages rather than Interpreted Languages]
    
    C-->I[Automatically scaledown K8s clusters]
    C-->J[Azure well architected Framework patterns]
    C-->K[Multi-level caching in Web]
    C-->L[For Data Compression use ZTSD instead of gzip]
    C-->M["Right-sizing" Kubernetes Instances]

    D-->N[Add uglify pattern]
    D-->O[Collaboration with W3C web patterns]
    
    E-->P[Integrate Energy Efficient Machine Learning patterns from academia into AI section]
    
    F-->Q[Green Software Design Resource]
    F-->R[Patterns Use Case Microsoft & DOW]
    F-->S[Specify Pattern Reading Persona(s)]
    F-->T[Adopter: Mastercard]
    F-->U[Graduation of Patterns v1]
    F-->V[Example architectures]
    F-->W[Add additional description field]
