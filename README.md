# Mehul Srivastava

Final-year Computer Science (AI/ML) student at Manipal University Jaipur, graduating in 2027. Based in Lucknow, India.

I'm looking for a **DevOps or SRE** role. I load systems until they break, find out why, and automate the fix.

[Portfolio](https://mehulsri07.github.io/Portfolio-Moon/) · [Resume (PDF)](https://mehulsri07.github.io/Portfolio-Moon/Mehul_Resume_.pdf) · [LinkedIn](https://www.linkedin.com/in/mehul-sri/)

## Start here

**[LoadLab](https://github.com/Mehulsri07/LoadLab): finding the breaking point.** A Go service behind Nginx, watched by Prometheus and Grafana and pushed over with k6. On one CPU, the slowest 5% of requests took 54 ms at 40 requests a second and 11.5 seconds at 50. [How I measured it](https://mehulsri07.github.io/Portfolio-Moon/pages/loadlab.html)

**[IntelliOps](https://github.com/CodexManvik/intelliops): handling the incident.** A team project that groups alerts, works out the likely cause and proposes a Kubernetes repair, which a person approves. I built the CI/CD workflows, the Kafka event bus and the Helm chart. [My merged pull requests](https://github.com/CodexManvik/intelliops/pulls?q=is%3Apr+is%3Amerged+author%3AMehulsri07)

**[StrataField](https://github.com/Mehulsri07/StrataField): shipping to people who depend on it.** A Windows app for borewell records, used every day in a working business. 17 releases, automatic updates, and an installer cut from 134 MB to 6.4 MB by moving from Electron to Tauri. [Download](https://github.com/Mehulsri07/StrataField/releases/latest)

## In progress

**[Horizon](https://github.com/Mehulsri07/Horizon-Autoscaler)** compares autoscaling that reacts to traffic with autoscaling that forecasts it, using KEDA on Kubernetes and LoadLab as the workload. The workload scales down under load with zero failed requests. The forecaster is next.

## Open source

**[git-koi](https://github.com/yalongwastaken/git-koi)**: [rewrote tests](https://github.com/yalongwastaken/git-koi/pull/117) that failed on harmless tuning changes, so they check real behaviour instead. Merged.

## Also built

- **[Off the Heat](https://github.com/Mehulsri07/heat-shift-bot)** ([live](https://d1gu9h8j3658ef.cloudfront.net)): tells construction supervisors which hours are safe to work in extreme heat, with a Hindi voice note for the crew. Serverless on AWS, built by a hackathon team.
- **[StrataDesk](https://github.com/Mehulsri07/StrataDesk)**: the web app before StrataField. CI starts and tests the whole Docker stack before any image is published.
- **[StrataVision](https://github.com/Mehulsri07/StrataVision)**: works out the likely ground layers under Lucknow from borewell records, and how sure it is.
- **[Watermarking CNN](https://github.com/Mehulsri07/Watermarking-cnn)**: hides a mark in an image that survives compression, cropping and rotation. The paper, with Manvik Talwar and Srajal Singh, is under review at IEEE.
- **[Handwritten Math OCR](https://github.com/Mehulsri07/Handwritten-Math-Expressions-using-Deep-Learning)**: reads handwritten math from a photo and solves it.

## Tools

**Run and ship:** Docker, Kubernetes, Helm, GitHub Actions, AWS, Nginx, Linux<br>
**Watch and test:** Prometheus, Grafana, k6<br>
**Build:** Go, Python, Rust, TypeScript, React, Kafka, PostgreSQL, SQLite
