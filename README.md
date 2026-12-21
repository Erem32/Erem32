# Mateusz Majos

Python developer at Nokia and MSc student in Applied Computer Science at Wrocław University of Science and Technology. I build backend services and automation that keep working when parts of them fail.

[Portfolio](https://mateusz-majos.dev/) · [LinkedIn](https://www.linkedin.com/in/mateusz-majos-229299371/) · [Email](mailto:mateusz.majos133@gmail.com)

## Workflow Fixer

**A GitHub bot that finds security holes in GitHub Actions workflows, repairs them and opens a pull request.**

[**Try the live scanner**](https://workflow-fixer.politerock-632828c4.germanywestcentral.azurecontainerapps.io) on any public repository · [Code](https://github.com/Erem32/workflow-fixer)

<a href="https://github.com/Erem32/workflow-fixer">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Erem32/workflow-fixer/main/docs/images/system-dark.svg">
  <img alt="A push goes from GitHub to the website in Azure and becomes a job in PostgreSQL. A worker scans the files, asks Gemini, checks the repair and opens a pull request" src="https://raw.githubusercontent.com/Erem32/workflow-fixer/main/docs/images/system-light.svg" width="100%">
</picture>
</a>

- **Repairs you can trust.** Gemini suggests fixes for the difficult problems, plain code checks every change, and a person decides whether to merge.
- **Work that survives a crash.** Jobs run on my own PostgreSQL scheduler, [Distributed Cloud Scheduler](https://github.com/Erem32/Distributed-Cloud-Scheduler). If a worker dies, another one finishes its job.
- **Safe releases.** Every push to `main` deploys to Azure in steps, and a failed check sends visitors back to the old version.
- **Tested.** Over 1,600 automated tests, about 150 of them against a real PostgreSQL.

Python · FastAPI · PostgreSQL · Docker · Terraform · Azure Container Apps · GitHub Actions · Gemini

## More projects

**[Crypto Portfolio Simulator](https://github.com/Erem32/crypto-portfolio)** ([live demo](https://crypto-portfolio-1.onrender.com/)): trade $10,000 of simulated cash at live market prices. Row locks prevent double spending, and a concurrent-order test checks it. FastAPI, PostgreSQL, React.

**[Few-shot skin lesion classification](https://github.com/Erem32/few-shot-skin-lesions)**: a study of how much pretraining helps when a model has only a few labelled images, with a Streamlit app to explore the results. PyTorch, scikit-learn.
