# Divy Tandon

I build developer tools and backend systems. I’m studying Computer Science at Newton School of Technology, Ajeenkya DY Patil University in Pune, graduating in 2029. I’m looking for a software engineering internship.

[Portfolio](https://divytandon.tech) · [Résumé](https://divytandon.tech/Divy-Tandon-Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/divytandon18/) · [Email](mailto:divytandon511@gmail.com)

## [Atlas](https://github.com/divytandon511-stack/atlas) · VS Code extension

**Which files could break if I change this one?** Atlas follows imports backwards through JavaScript and TypeScript projects and shows the affected modules inside VS Code.

[![Atlas showing a dependency graph and source inspector](https://raw.githubusercontent.com/divytandon511-stack/atlas/main/docs/editor.png)](https://divytandon.tech/project-atlas.html)

On Microsoft’s VS Code repository, Atlas mapped **15,797 modules and 181,179 import references**. The analysis worker took 18.58 seconds in one Apple silicon run, excluding disk reads and rendering.

[Install Atlas](https://marketplace.visualstudio.com/items?itemName=DivyTandon18.atlas-local-map) · [Benchmark and limitations](https://divytandon.tech/project-atlas.html#results) · [Read the graph code](https://github.com/divytandon511-stack/atlas/blob/main/core/graph.ts)

## [Pathways](https://github.com/divytandon511-stack/pathways) · School career guidance

Students explore 60 careers and book time with a counselor. When two students request the last slot at once, a PostgreSQL partial unique index allows just one active reservation. I tied notes to the reservation so they stay private when someone else books a canceled slot.

[Watch the 60-second demo](https://divytandon.tech/project-pathways.html#demo) · [Explore the architecture](https://divytandon.tech/project-pathways.html)

## [Circuit](https://github.com/divytandon511-stack/circuit) · Distributed systems simulator

Take a server offline, trace a rejected request to a full queue, then replay the same traffic after a fix. I separated the random sequences for arrivals and cache decisions so changing the architecture keeps the workload constant.

[Try the failover lab](https://circuit-system-studio.onrender.com/#lab0) · [Read the simulation engine](https://github.com/divytandon511-stack/circuit/blob/main/src/engine.ts) · [Compare predictions with PostgreSQL trials](https://circuit-system-studio.onrender.com/#evidence)
