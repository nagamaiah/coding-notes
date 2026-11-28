# Jenkins

Automate builds and deployments with Jenkins pipelines.

## Quick reference
- Keep pipeline definitions in version control as a `Jenkinsfile`.
- Run builds on isolated agents, not the built-in controller node.
- Use least-privilege credentials bindings; never print secrets.

## Contents

- [Declarative Pipeline](#declarative-pipeline)
- [Jenkins concepts](#jenkins-concepts)
- [Security and operations](#security-and-operations)

## Declarative Pipeline

```groovy
pipeline {
  agent { label 'linux' }
  options {
    timeout(time: 20, unit: 'MINUTES')
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Test') {
      steps { sh 'npm ci && npm test' }
    }
  }
  post {
    always {
      junit 'reports/**/*.xml'
    }
  }
}
```

Keep Groovy as orchestration glue; put complex logic in tested scripts or shared libraries. Use `when`, `environment`, `parameters`, and `post` only where they clarify the pipeline. Set timeouts, retain useful test reports, and clean workspaces according to the agent's trust model.

## Jenkins concepts

- **Controller and agents:** the controller schedules work and manages configuration; agents execute builds. Keep executors off the built-in node for production.
- **Multibranch Pipeline:** discover branches and pull requests that contain a `Jenkinsfile`.
- **Shared Libraries:** reuse reviewed pipeline steps across repositories; keep libraries small and versioned.
- **Configuration as Code (JCasC):** manage controller configuration declaratively, store it securely, and review changes.
- **Plugins:** install only maintained plugins, track versions, test upgrades, and back up configuration before changes.

## Security and operations

- Use role-based access and least-privilege service accounts; restrict who can configure jobs and credentials.
- Bind secrets only to the stage/job that needs them. Do not echo them or interpolate them into Groovy strings; log masking is not a security boundary.
- Isolate agents, especially for untrusted pull requests. Avoid sharing workspaces or credentials across trust boundaries.
- Keep Jenkins and plugins patched, protect the controller with HTTPS, backups, and network controls, and monitor disk/build-queue health.
- Treat pipeline code from pull requests as executable code; require review before privileged deployment stages.

## Documentation
- [Jenkins User Handbook](https://www.jenkins.io/doc/)
- [Pipeline documentation](https://www.jenkins.io/doc/book/pipeline/)
- [Pipeline best practices](https://www.jenkins.io/doc/book/pipeline/pipeline-best-practices/)
- [Jenkins security](https://www.jenkins.io/doc/book/security/)
- [Configuration as Code](https://www.jenkins.io/doc/book/managing/casc/)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.
