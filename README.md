# WCD Bank – Cloud Migration (Day 2: GitHub & GitHub Actions)

![Hello World CI](https://github.com/ht3th5612-cell/wcd-bank-cloud-migration/actions/workflows/hello-world.yml/badge.svg)

This repository is part of the **WCD Bank cloud migration onboarding (Day 2)**. It practises the GitHub workflow that underpins Infrastructure as Code (IaC) and DevOps delivery:

- Creating a GitHub repository
- Cloning the repository to a local machine through the terminal
- Committing and pushing changes back to GitHub
- Automating a workflow with a GitHub Actions YAML file

## Repository structure

```text
wcd-bank-cloud-migration/
├── .github/
│   └── workflows/
│       └── hello-world.yml   # GitHub Actions workflow (YAML)
├── .gitignore
└── README.md
```

## The workflow (`.github/workflows/hello-world.yml`)

| Trigger | When it runs |
| --- | --- |
| `push` | Every push to `main` |
| `pull_request` | Every pull request targeting `main` |
| `workflow_dispatch` | Manually from the **Actions** tab |

What the `hello` job does on `ubuntu-latest`:

1. **Check out repository** – downloads the repository contents onto the runner with `actions/checkout@v4`.
2. **Greet from GitHub Actions** – prints a hello message together with the repository, branch and actor details.
3. **Show repository contents** – lists the files in the workspace.
4. **Write workflow summary** – adds a short run summary to the job's **Summary** page.

## How this repository was set up

```bash
# 1. Create the repository on GitHub (public, with an initial README)
gh repo create wcd-bank-cloud-migration --public --add-readme

# 2. Clone it to the local machine through the terminal
git clone https://github.com/ht3th5612-cell/wcd-bank-cloud-migration.git
cd wcd-bank-cloud-migration

# 3. Add the workflow file and update the README
#    .github/workflows/hello-world.yml

# 4. Commit and push the changes
git add .
git commit -m "Add Hello World GitHub Actions workflow and project README"
git push origin main
```

Every push triggers the workflow automatically. The run history and logs are available under the repository's **Actions** tab.

## Links

- Repository: <https://github.com/ht3th5612-cell/wcd-bank-cloud-migration>
- Actions runs: <https://github.com/ht3th5612-cell/wcd-bank-cloud-migration/actions>

## Author

**Hein Htet Aung** – Junior DevOps Engineer
