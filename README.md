<img src="./jipipes-profile.gif" width="100%" alt="Soojin Jeong — Infrastructure Engineer">

<br>

<div align="center">

  <a href="https://jipipes.github.io/portfolio/"><strong>Portfolio</strong></a>
  &nbsp; / &nbsp;
  <a href="https://jipipes.github.io/"><strong>Blog</strong></a>
  &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/soojin-jeong-dev/"><strong>LinkedIn</strong></a>
  &nbsp; / &nbsp;
  <a href="mailto:soojin.jeong.work@gmail.com"><strong>Email</strong></a>

</div>

<br>

### `$ cat field-notes.md`

| Case | Field Note | Topic |
| :---: | :--- | :--- |
| `01` | [Running data pipelines on EKS](https://jipipes.github.io/portfolio/projects/fanding-data-infra/) | Dagster · Kubernetes |
| `02` | [Recovering a missing day of data](https://jipipes.github.io/portfolio/troubleshooting/http502-retry/) | HTTP retries · Upserts |
| `03` | [Read-only access for operators](https://jipipes.github.io/portfolio/troubleshooting/readonly-grafana/) | PostgreSQL · Grafana |

### `$ ls ~/lab`

| Focus | Repository |
| :--- | :--- |
| Systems | [Data Center Ops Lab](https://github.com/jipipes/datacenter-ops-lab) |
| Applied ML | [ML Threat Detection](https://github.com/jipipes/ml-threat-detection) |


<details>
<summary>Field notes · Text version</summary>

I got into infrastructure by tracking down why data pipelines stopped running. Today I build Kubernetes execution environments and automate deployments and failure detection.

## `$ cat stack.conf`

Linux, AWS, GCP, Docker, Kubernetes, EKS, Pulumi, Helm, Kustomize, GitHub Actions, Flux, Python, Bash, Grafana, CloudWatch, Dagster, Airflow, Kafka, Spark, SQL.

## `$ cat field-notes.md`

**[01  Running data pipelines on EKS](https://jipipes.github.io/portfolio/projects/fanding-data-infra/)**  
I configured Dagster to run each workload as a Kubernetes Job on dedicated nodes.

**[02  Recovering a missing day of data](https://jipipes.github.io/portfolio/troubleshooting/http502-retry/)**  
After an HTTP 502, I backfilled missing records and added retries and duplicate protection.

**[03  Read-only access for operators](https://jipipes.github.io/portfolio/troubleshooting/readonly-grafana/)**  
I set up Grafana with a read-only PostgreSQL role and verified that writes were blocked.

</details>
