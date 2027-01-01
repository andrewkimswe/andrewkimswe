## Jiwon Kim · 김지원

I build and operate the manufacturing execution system (MES) for RF semiconductors at **Wavice**. I work with C#, .NET Framework and SQL Server, from wafer fabrication and electrical testing to packaging and module assembly.

[Portfolio](https://andrewkimswe.github.io/projects.html) · [One-page overview](https://andrewkimswe.github.io/assets/portfolio/Jiwon-Kim-MES-Profile.pdf) · [PDF](https://andrewkimswe.github.io/assets/portfolio/Portfolio.pdf) · [Engineering notes in Korean](https://andrewkimswe.github.io/articles.html?topic=MES) · [LinkedIn](https://www.linkedin.com/in/jiwon-kim-867334285/)

### Selected engineering work

| Problem | What I changed |
| --- | --- |
| [One wafer needs rework](https://andrewkimswe.github.io/posts/mes-wafer-rework.html) | Made the editor load the selected wafer’s route and verified that the other wafers kept their original history. |
| [Two lots share one material issue](https://andrewkimswe.github.io/posts/mes-shared-issue.html) | Reconciled usage by issue so cancelling 30 units restores exactly 30, even when another lot used 70. |
| [Two sessions request the same code](https://andrewkimswe.github.io/posts/mes-sql-concurrency.html) | Protected allocation and insertion in one transaction. In a 600-request SQL Server test with synthetic data, collisions dropped from 293 to 0. |
| [Overlapping process times](https://andrewkimswe.github.io/posts/mes-fab-time.html) | Merged intervals per wafer before summing active minutes, including cases where a short operation sits inside a longer one. |

[MES case studies](https://github.com/andrewkimswe/portfolio/blob/main/Semiconductor-MES.md) · [Runnable SQL examples and tests](https://github.com/andrewkimswe/portfolio/tree/main/examples)

### Earlier work

- [JoyCrew](https://github.com/JoyCrew/backend) · I built an employee rewards platform during the Hongik Challenge (Aug–Dec 2025) and led two beta rounds with two companies. I founded JoyLab in Sep 2025 and kept the company registered through Aug 2026.
- [CloudOps RAG](https://github.com/andrewkimswe/cloudops-rag) is my independent project on evaluating retrieval for AWS and Kubernetes troubleshooting.
