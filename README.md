# Cookiecutter Template - Data Science Project (Pixi + Codespaces)
Template cookiecutter for DS projects using pixi package management 


### Quick Pixi Installation in Codespaces

```bash
curl -fsSL https://pixi.sh/install.sh | bash
source ~/.bashrc
```

Verify the installation:

```bash
which pixi && pixi --version
```

## 1. Install Cookiecutter with Pixi

Install Cookiecutter in an isolated global environment:

```bash
pixi global install cookiecutter
```

Verify:

```bash
cookiecutter --version
```

## 2. Generate a New Project from This Git Repository

Move to a working directory **outside** the template repository (for example `/workspaces` in Codespaces or `~/projects` locally):

```bash
cookiecutter https://github.com/mickaelsong/cooklecutter_pixi_DS_projects.git
```

## 3. Initialize Git and Install Pixi Environments


```bash
cd <project_slug>
git init -b main
pixi install --all
```
