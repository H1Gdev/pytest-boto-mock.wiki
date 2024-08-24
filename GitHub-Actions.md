# [GitHub Actions](https://docs.github.com/actions)

- [Workflows](#workflow) `.github/workflows/*.yaml`
  - [Events](#event) `on:`
  - [Jobs](#job) `jobs:`
    - [Steps](#step) `steps:`
      - [Actions](#action)
  - [Contexts](#context) `${{ <context> }}`

## Workflow

### [Reusable workflows](https://docs.github.com/actions/sharing-automations/reusing-workflows)

## [Event](https://docs.github.com/actions/using-workflows/events-that-trigger-workflows)

- Activity types `types:`
  - default values ​​are defined for `each event`.

## Job

- run in _parallel_ by default. (if sequentially, use `needs:`)
- **Runner** `runs-on:`
  1. [GitHub-hosted runners](https://docs.github.com/actions/using-github-hosted-runners/about-github-hosted-runners/about-github-hosted-runners)
     - [actions/runner-images](https://github.com/actions/runner-images)
     - [Larger runner](https://docs.github.com/actions/using-github-hosted-runners/about-larger-runners)
  2. [Self-hosted runners](https://docs.github.com/actions/hosting-your-own-runners)
- [Containers](#container)
- [Matrix strategy](https://docs.github.com/actions/writing-workflows/choosing-what-your-workflow-does/using-a-matrix-for-your-jobs) `strategy:` `matrix:`
  - can use variables. `${{ matrix.<name> }}`
- [Permissions](https://docs.github.com/actions/using-jobs/assigning-permissions-to-jobs) `permissions:`
- **Outputs** `outputs:`
- Artifacts
  - [actions/upload-artifact](https://github.com/actions/upload-artifact)
  - [actions/download-artifact](https://github.com/actions/download-artifact)

### Container

- [Jobs in a container](https://docs.github.com/actions/writing-workflows/choosing-where-your-workflow-runs/running-jobs-in-a-container) `container:`
- [Service containers](https://docs.github.com/actions/using-containerized-services/about-service-containers) `services:`

### Step

- run _sequentially_.

#### [Action](https://docs.github.com/actions/using-workflows/workflow-syntax-for-github-actions)

Search from [Marketplace](https://github.com/marketplace?type=actions).

- **Action** `uses:`
- **Script** `run:`

##### [Custom actions](https://docs.github.com/actions/sharing-automations/creating-actions/about-custom-actions) 

Reusable `Steps` like Actions.

- [Docker container actions](https://docs.github.com/actions/sharing-automations/creating-actions/about-custom-actions#docker-container-actions)
- [JavaScript actions](https://docs.github.com/actions/sharing-automations/creating-actions/about-custom-actions#javascript-actions)
- [Composite Actions](https://docs.github.com/actions/sharing-automations/creating-actions/about-custom-actions#composite-actions)

## [Context](https://docs.github.com/actions/learn-github-actions/contexts)

- **Environment** `environment:`
  - [Settings]`/settings/environments`
- **Secrets** (masked) `secrets`
  - [Settings]`/settings/secrets/actions`
- **Variables** (plain) `vars`
  - [Settings]`/settings/variables/actions`

## [Variable](https://docs.github.com/actions/learn-github-actions/variables)

- **Environment variables** `env:`
  - Workflow
  - Job
  - Step

## Security

- [Security hardening for GitHub Actions](https://docs.github.com/actions/security-guides/security-hardening-for-github-actions)