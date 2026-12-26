# Mohamed Naveen Shams

DevOps and Linux. RHCSA and CCNA certified.

I build cloud infrastructure with Terraform and Kubernetes, and small tools for problems that other tools miss.

[Portfolio](https://naveenshamsportfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/contactmohammednaveenshams)

## Selected work

**[BootCulprit](https://github.com/naveen-shams/bootculprit)** · rescue tool for Windows PCs that won't start

- Names the driver that stops Windows from starting, and switches it off in a way that can be undone.
- Saves OneDrive files that `robocopy` can leave empty on a PC that won't start.
- One file, nothing to install. 80 automatic tests on Windows 11.

**[TrimLeak](https://github.com/naveen-shams/trimleak)** · privacy check for videos

- Finds footage that an app only hid when you trimmed a video, and saves a copy without it.
- Runs in the browser. Nothing is uploaded.

**[aws-three-tier-terraform](https://github.com/naveen-shams/aws-three-tier-terraform)** · web page, API and database on AWS

- Each layer accepts app traffic only from the layer before it.
- The database password is never in the code. AWS makes it and keeps it in Secrets Manager.
- The API is tested against a real PostgreSQL on every push.

**[flask-k8s-pipeline](https://github.com/naveen-shams/flask-k8s-pipeline)** · from a push to a running container

- Tests the app, checks the Terraform code, then builds and publishes the image.
- Kubernetes scales it from two to six copies. Prometheus alerts on errors, slow answers and downtime.

## Tools

Linux · AWS · Terraform · Docker · Kubernetes · GitHub Actions · Jenkins · Prometheus · Grafana · Python · Bash
