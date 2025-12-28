Welcome to the jenkins-cicd-playbook wiki!

# Jenkins CI/CD Pipeline Examples Wiki

**Jenkins CI/CD Pipeline Examples** is a repository providing comprehensive examples of continuous integration and continuous deployment (CI/CD) pipeline configurations using Jenkins, an open-source automation server. The repository demonstrates various approaches to automating software builds, testing, and deployments across different project types and scales.

## Table of Contents

- [Overview](#overview)
- [History and Context](#history-and-context)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Freestyle Jobs](#freestyle-jobs)
- [Multibranch Pipelines](#multibranch-pipelines)
- [Shared Libraries](#shared-libraries)
- [Tutorials](#tutorials)
  - [Basic Pipeline Tutorial](#basic-pipeline-tutorial)
  - [Advanced Configuration](#advanced-configuration)
  - [Troubleshooting Common Issues](#troubleshooting-common-issues)
- [Contributing Guidelines](#contributing-guidelines)
- [Frequently Asked Questions](#frequently-asked-questions)
- [See Also](#see-also)
- [References](#references)
- [External Links](#external-links)

## Overview

The repository serves as a practical guide for developers and DevOps engineers implementing CI/CD practices with Jenkins. It covers traditional freestyle jobs, modern declarative pipelines, and shared libraries for code reuse. The examples are designed to be adaptable to real-world projects, with a focus on best practices for maintainability and scalability.

## History and Context

Jenkins, originally developed as Hudson, has been a cornerstone of CI/CD since its inception in 2004. As software development practices evolved towards DevOps and agile methodologies, Jenkins pipelines became essential for automating complex workflows. This repository addresses the need for practical, reusable pipeline templates that bridge the gap between basic tutorials and production-ready implementations.

## Repository Structure

The repository is organized into three main directories, each representing a different approach to Jenkins automation:

- **Freestyle Jobs**: Traditional Jenkins job configuration method
- **Multibranch Pipelines**: Automatic pipeline creation for repository branches
- **Shared Libraries**: Reusable pipeline code components

## Getting Started

This guide will help you set up and start using the Jenkins CI/CD Pipeline Examples repository.

### Prerequisites

Before you begin, ensure you have the following:

- **Jenkins Server**: Version 2.0 or higher recommended
- **Required Plugins**:
  - Pipeline
  - Git
  - Maven Integration (if using Maven projects)
- **Version Control Access**: Git repository access with appropriate credentials
- **Build Tools**: Java, Maven, or other tools depending on your project

### Installation Steps

1. **Clone the Repository**
   ```bash
   git clone https://github.com/NChaturvedi18/jenkins-cicd-playbook.git
   cd jenkins-cicd-playbook
   ```

2. **Set Up Jenkins**
   - Install Jenkins following the [official installation guide](https://www.jenkins.io/doc/book/installing/)
   - Install required plugins via Manage Jenkins > Manage Plugins
   - Configure tools (JDK, Maven) in Global Tool Configuration

3. **Configure Credentials**
   - Go to Manage Jenkins > Manage Credentials
   - Add Git credentials and other necessary credentials

4. **Create Your First Job**
   Choose based on your needs: Freestyle Jobs, Multibranch Pipelines, or Shared Libraries.

### Quick Start Examples

**Basic Pipeline:**
```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'echo "Building..."'
            }
        }
        stage('Test') {
            steps {
                sh 'echo "Testing..."'
            }
        }
    }
}
```

**Using Shared Library:**
```groovy
@Library('jenkins-cicd-playbook') _

pipeline {
    agent any
    stages {
        stage('CI') {
            steps {
                buildAndTest()
            }
        }
    }
}
```

### Next Steps

- Explore the Basic Pipeline Tutorial
- Learn about Advanced Configuration
- Check out examples in each directory
- Customize pipelines for your specific needs

### Troubleshooting

If you encounter issues, see the Troubleshooting section or check the FAQ.

### Support

- [Jenkins Documentation](https://www.jenkins.io/doc/)
- [Community Forums](https://community.jenkins.io/)
- [GitHub Issues](https://github.com/NChaturvedi18/jenkins-cicd-playbook/issues)

## Freestyle Jobs

Freestyle jobs represent the traditional Jenkins job configuration method, configured primarily through the web user interface. While less flexible than scripted pipelines, they remain useful for simple workflows and teams transitioning to more advanced automation.

### Key Characteristics

- UI-based configuration
- Suitable for basic build-test-deploy cycles
- Limited scripting capabilities
- Easy to set up for non-programmers

### Overview

Unlike Pipeline jobs, freestyle jobs are configured entirely in the Jenkins UI, making them accessible for users without Groovy knowledge. This directory provides an example of converting a freestyle job to use a declarative pipeline for better maintainability.

### Example Pipeline

The `Jenkinsfile` in this directory demonstrates a complete CI/CD pipeline for a Maven-based Java project:

- Checks out code from a specified branch
- Builds the project
- Runs unit and integration tests
- Archives build artifacts

```groovy
pipeline {
    agent any
    parameters {
        string(name: 'BRANCH', defaultValue: 'main', description: 'Branch to build')
        booleanParam(name: 'RUN_INTEGRATION_TESTS', defaultValue: true, description: 'Run integration tests')
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: "${params.BRANCH}", url: 'https://github.com/example/repo.git'
            }
        }
        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }
        stage('Test') {
            steps {
                sh 'mvn test'
                script {
                    if (params.RUN_INTEGRATION_TESTS) {
                        sh 'mvn integration-test'
                    }
                }
            }
        }
        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }
}
```

### Setup in Jenkins

1. Create a new Freestyle project in Jenkins.
2. Under Source Code Management, select Git and enter your repository URL and branch.
3. Add build steps:
   - Use "Execute shell" for Maven commands, or
   - Install the Pipeline plugin and add a "Pipeline" build step to execute the `Jenkinsfile`.
4. Configure parameters (e.g., BRANCH, RUN_INTEGRATION_TESTS) under "This project is parameterized".
5. Set up build triggers and post-build actions as needed.

### Usage

- Trigger builds manually or schedule them.
- Monitor results in the Jenkins dashboard.
- Download artifacts from the build page.

### Migration to Pipelines

For more advanced workflows, consider migrating to Multibranch Pipelines.

## Multibranch Pipelines

Multibranch Pipelines in Jenkins automatically create and manage pipelines for each branch in a repository. They are ideal for projects with multiple branches, such as feature branches, allowing for parallel builds and branch-specific logic.

### Key Characteristics

- Automatic branch detection
- Branch-specific pipeline logic
- Parallel execution across branches
- Integration with Git workflows

### Overview

Unlike Freestyle jobs, Multibranch Pipelines use a `Jenkinsfile` in the repository root or branch to define the pipeline. Jenkins scans the repository for branches and creates jobs accordingly.

### Example Pipeline

The `Jenkinsfile` in this directory demonstrates a CI/CD pipeline with branch-based deployments:

- Builds and tests for all branches
- Deploys to different environments based on branch name (development, staging, production)

```groovy
pipeline {
    agent any
    stages {
        stage('Build and Test') {
            steps {
                sh 'mvn clean test'
            }
        }
        stage('Deploy to Dev') {
            when {
                branch 'develop'
            }
            steps {
                echo 'Deploying to development environment'
                // Deployment steps for dev
            }
        }
        stage('Deploy to Staging') {
            when {
                branch 'staging'
            }
            steps {
                echo 'Deploying to staging environment'
                // Deployment steps for staging
            }
        }
        stage('Deploy to Production') {
            when {
                branch 'main'
            }
            steps {
                echo 'Deploying to production environment'
                // Deployment steps for prod
            }
        }
    }
}
```

### Setup in Jenkins

1. Create a new Multibranch Pipeline project in Jenkins.
2. Under Branch Sources, add your Git repository.
3. Configure the build configuration to use the `Jenkinsfile` from the repository.
4. Set scan triggers (e.g., periodic or webhook-based).
5. Save and let Jenkins scan for branches.

### Usage

- Push to a new branch to automatically create a pipeline job.
- Branch-specific stages run only on matching branches.
- View branch jobs in the Multibranch project dashboard.

### Best Practices

- Use `when` conditions for branch-specific logic
- Implement proper testing before deployment stages
- Configure webhooks for automatic triggering

## Shared Libraries

Shared Libraries in Jenkins allow you to write reusable pipeline code that can be shared across multiple jobs. This promotes code reuse, standardization, and easier maintenance.

### Key Characteristics

- Groovy-based scripting
- Version-controlled pipeline components
- Global function definitions
- Modular pipeline architecture

### Overview

Shared libraries are Groovy scripts stored in a Git repository. They can define custom steps, functions, and classes that pipelines can import and use.

### Structure

- `vars/`: Contains global variables and functions (e.g., `buildAndTest.groovy`)
- `src/`: (Optional) For more complex classes
- `resources/`: (Optional) For static resources

### Example Usage

The `vars/buildAndTest.groovy` file defines a reusable function for building and testing Maven projects. It can be called in any pipeline like:

```groovy
@Library('my-shared-lib') _

pipeline {
    agent any
    stages {
        stage('CI') {
            steps {
                buildAndTest(runIntegrationTests: true)
            }
        }
    }
}
```

#### Defining a Shared Function

```groovy
// vars/buildAndTest.groovy
def call(Map config = [:]) {
    def runIntegrationTests = config.get('runIntegrationTests', false)
    
    stage('Build') {
        sh 'mvn clean compile'
    }
    
    stage('Test') {
        sh 'mvn test'
        if (runIntegrationTests) {
            sh 'mvn integration-test'
        }
    }
}
```

### Setup in Jenkins

1. Go to Manage Jenkins > Configure System > Global Pipeline Libraries.
2. Add a new library:
   - Name: e.g., `my-shared-lib`
   - Default version: e.g., `main`
   - Retrieval method: Modern SCM
   - Source: Git repository URL
3. In your pipeline, load the library with `@Library('my-shared-lib') _`

### Usage

- Define functions in `vars/` for simple steps.
- Use classes in `src/` for complex logic.
- Version your library for stability.

### Advanced Features

- Parameterized library calls
- Conditional loading
- Inheritance and composition

## Tutorials

### Basic Pipeline Tutorial

This tutorial guides you through creating your first Jenkins pipeline for a simple Java Maven project.

#### Prerequisites

- Jenkins server with Pipeline plugin installed
- Git repository with a Maven project
- Basic knowledge of Jenkins UI

#### Step 1: Create a Pipeline Job

1. Log in to your Jenkins dashboard
2. Click "New Item"
3. Enter a name for your job
4. Select "Pipeline" and click "OK"

#### Step 2: Configure the Pipeline

1. Scroll to the Pipeline section
2. Select "Pipeline script" (for beginners) or "Pipeline script from SCM"
3. If using SCM, enter your repository URL and credentials

#### Step 3: Write Your First Pipeline

Enter this basic pipeline script:

```groovy
pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/your-org/your-repo.git'
            }
        }
        
        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }
        
        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
    }
}
```

#### Step 4: Run and Monitor

1. Click "Save"
2. Click "Build Now"
3. Monitor the build in the console output
4. Check the build results

#### Next Steps

- Add deployment stages
- Configure notifications
- Set up automated triggers

### Advanced Configuration

This guide covers advanced Jenkins pipeline configuration techniques for complex CI/CD workflows.

#### Parallel Execution

Run multiple stages simultaneously to speed up builds:

```groovy
pipeline {
    agent any
    stages {
        stage('Parallel Tests') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        sh 'mvn test -Dtest=UnitTest*'
                    }
                }
                stage('Integration Tests') {
                    steps {
                        sh 'mvn test -Dtest=IntegrationTest*'
                    }
                }
            }
        }
    }
}
```

#### Conditional Execution

Execute stages based on conditions:

```groovy
pipeline {
    agent any
    stages {
        stage('Deploy') {
            when {
                anyOf {
                    branch 'main'
                    tag "v*"
                }
            }
            steps {
                sh './deploy.sh'
            }
        }
    }
}
```

#### Environment Variables

Use environment variables for configuration:

```groovy
pipeline {
    agent any
    environment {
        DEPLOY_ENV = 'staging'
        API_KEY = credentials('api-key')
    }
    stages {
        stage('Deploy') {
            steps {
                sh "deploy --env ${DEPLOY_ENV} --key ${API_KEY}"
            }
        }
    }
}
```

#### Post Actions

Define actions to run after the pipeline completes:

```groovy
pipeline {
    agent any
    stages {
        // stages here
    }
    post {
        always {
            junit 'target/surefire-reports/*.xml'
        }
        success {
            mail to: 'team@example.com',
                 subject: "Build Success: ${currentBuild.fullDisplayName}",
                 body: "Build successful!"
        }
        failure {
            mail to: 'team@example.com',
                 subject: "Build Failed: ${currentBuild.fullDisplayName}",
                 body: "Build failed. Check logs."
        }
    }
}
```

#### Input Steps

Pause for user input:

```groovy
pipeline {
    agent any
    stages {
        stage('Deploy to Production') {
            input {
                message "Deploy to production?"
                ok "Yes, deploy!"
                submitter "admin"
                parameters {
                    string(name: 'TARGET_ENV', defaultValue: 'prod', description: 'Target environment')
                }
            }
            steps {
                sh "./deploy.sh ${TARGET_ENV}"
            }
        }
    }
}
```

### Troubleshooting Common Issues

This page provides solutions to frequently encountered Jenkins pipeline issues.

#### Build Failures

**Maven Build Fails**

*Problem*: `mvn: command not found`

*Solution*: Ensure Maven is installed and configured in Jenkins global tool configuration.

*Problem*: Out of memory during build

*Solution*: Increase heap size in Maven options:
```groovy
sh 'mvn clean install -Dmaven.test.skip=true -Xmx2g'
```

**Git Checkout Issues**

*Problem*: Authentication failed

*Solution*: Configure SSH keys or credentials in Jenkins credential store.

*Problem*: Branch not found

*Solution*: Verify branch name and repository URL.

#### Pipeline Syntax Errors

**Groovy Syntax Issues**

*Problem*: Unexpected token

*Solution*: Check for missing brackets, semicolons, or incorrect Groovy syntax.

*Problem*: Variable not defined

*Solution*: Ensure variables are declared in the correct scope.

#### Agent and Node Problems

**No Available Agents**

*Problem*: Pipeline stuck waiting for agent

*Solution*: Check agent availability and labels in Jenkins node configuration.

**Docker Agent Issues**

*Problem*: Docker image not found

*Solution*: Ensure the Docker image exists and is accessible.

#### Plugin-Related Issues

**Plugin Not Loaded**

*Problem*: Pipeline step not recognized

*Solution*: Install required plugins and restart Jenkins.

**Version Conflicts**

*Problem*: Incompatible plugin versions

*Solution*: Update all plugins to compatible versions.

#### Performance Issues

**Slow Builds**

*Problem*: Builds taking too long

*Solutions*:
- Use parallel execution
- Cache dependencies
- Optimize test suites

**Out of Disk Space**

*Problem*: Jenkins workspace full

*Solution*: Configure workspace cleanup and artifact retention policies.

#### Networking and External Services

**Connection Timeouts**

*Problem*: Unable to connect to external services

*Solution*: Check firewall settings and proxy configuration.

**API Call Failures**

*Problem*: REST API calls failing

*Solution*: Verify credentials and endpoint URLs.

#### Debugging Tips

- Use `echo` statements for debugging
- Check Jenkins logs in `/var/log/jenkins/jenkins.log`
- Use the Pipeline Syntax tool for validation
- Enable verbose logging in build steps

#### Getting Help

- Check Jenkins documentation
- Search Jenkins community forums
- Review plugin documentation
- Consult with DevOps team

## Contributing Guidelines

We welcome contributions to the Jenkins CI/CD Pipeline Examples repository! This document outlines the process for contributing.

### Ways to Contribute

- **Add New Examples**: Submit pipeline examples for different technologies or use cases
- **Improve Documentation**: Enhance guides, tutorials, and wiki pages
- **Report Issues**: File bug reports and feature requests
- **Fix Bugs**: Submit pull requests for identified issues
- **Share Knowledge**: Contribute to tutorials and troubleshooting guides

### Development Process

1. **Fork the Repository**
   - Fork the repository on GitHub
   - Clone your fork locally
   - Create a feature branch

2. **Make Changes**
   - Follow existing code style and structure
   - Add tests for new functionality
   - Update documentation as needed
   - Ensure all changes are tested

3. **Submit a Pull Request**
   - Push your changes to your fork
   - Create a pull request with a clear description
   - Reference any related issues

### Code Standards

**Pipeline Scripts**
- Use declarative pipelines when possible
- Include proper error handling
- Add comments for complex logic
- Follow Jenkins best practices

**Documentation**
- Write in clear, concise English
- Use proper Markdown formatting
- Include code examples where appropriate
- Keep wiki pages up to date

### Testing

- Test pipelines in a Jenkins environment
- Verify examples work with current Jenkins versions
- Check compatibility with common plugins

### Review Process

1. **Automated Checks**: CI/CD pipeline runs tests
2. **Code Review**: Maintainers review code quality
3. **Documentation Review**: Ensure docs are clear and accurate
4. **Merge**: Approved changes are merged

### Community Guidelines

- Be respectful and constructive in discussions
- Follow the [Jenkins Code of Conduct](https://www.jenkins.io/project/conduct/)
- Help other contributors when possible

### Getting Help

- Check existing issues and documentation
- Ask questions in GitHub discussions
- Join the Jenkins community

### Recognition

Contributors are recognized in:
- GitHub contributor statistics
- Release notes for significant contributions
- Community acknowledgments

## Frequently Asked Questions

This page answers common questions about the Jenkins CI/CD Pipeline Examples repository.

### General Questions

**What is this repository?**

This repository provides practical examples of Jenkins CI/CD pipelines, covering freestyle jobs, multibranch pipelines, and shared libraries.

**Who is this for?**

- Developers learning Jenkins
- DevOps engineers implementing CI/CD
- Teams migrating from other CI tools
- Anyone wanting reusable pipeline templates

**Is this free to use?**

Yes, this project is open source and free to use under the MIT License.

### Technical Questions

**Which Jenkins version is supported?**

The examples are tested with Jenkins 2.0+ and work with current LTS versions.

**Do I need specific plugins?**

Basic examples work with core Jenkins. Advanced features may require:
- Pipeline plugin
- Git plugin
- Additional plugins for specific integrations

**Can I use these examples in production?**

Yes, but test thoroughly in your environment and customize as needed.

### Pipeline Questions

**What's the difference between freestyle and pipeline jobs?**

Freestyle jobs are configured via UI, while pipelines use code (Jenkinsfile) for version-controlled, programmable automation.

**When should I use multibranch pipelines?**

Use multibranch pipelines for repositories with multiple branches that need separate CI/CD processes.

**How do shared libraries work?**

Shared libraries allow you to write reusable pipeline code that can be shared across multiple jobs.

### Setup Questions

**How do I get started?**

See the Getting Started section for step-by-step instructions.

**I'm new to Jenkins. Where should I begin?**

Start with the Basic Pipeline Tutorial and Freestyle Jobs section.

**How do I configure credentials?**

Go to Manage Jenkins > Manage Credentials and add your credentials there.

### Troubleshooting

**My pipeline fails. What should I do?**

Check the Troubleshooting section for common issues and solutions.

**Where can I find Jenkins logs?**

Jenkins logs are typically in `/var/log/jenkins/jenkins.log` on the server.

**How do I debug pipeline issues?**

Use `echo` statements, check console output, and use the Pipeline Syntax validator.

### Contributing

**How can I contribute?**

See the Contributing Guidelines for information on how to contribute.

**Can I suggest new examples?**

Yes! Open an issue or submit a pull request with your suggestions.

**How do I report bugs?**

Use GitHub issues to report bugs, providing steps to reproduce and your environment details.

### Advanced Topics

**Can I integrate with other tools?**

Yes, Jenkins supports integration with numerous tools. Check plugin documentation for specific integrations.

**How do I scale Jenkins for large teams?**

Consider using Jenkins agents, pipeline libraries, and proper resource management.

**What's the best way to organize large pipelines?**

Use shared libraries, modular pipeline design, and proper stage organization.

### Getting Help

**Where can I get more help?**

- [Jenkins Documentation](https://www.jenkins.io/doc/)
- [Jenkins Community Forums](https://community.jenkins.io/)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/jenkins) (tag: jenkins)

**Are there training resources?**

- Jenkins official tutorials
- Online courses on platforms like Udemy, Coursera
- Local meetups and conferences

## See Also

- [Jenkins Official Documentation](https://www.jenkins.io/doc/)
- [Pipeline Syntax Reference](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Shared Libraries Guide](https://www.jenkins.io/doc/book/pipeline/shared-libraries/)
- [Continuous Integration on Wikipedia](https://en.wikipedia.org/wiki/Continuous_integration)
- [DevOps on Wikipedia](https://en.wikipedia.org/wiki/DevOps)

## References

1. Jenkins Project. (2023). *Jenkins User Documentation*. Retrieved from https://www.jenkins.io/doc/
2. Fowler, M. (2006). Continuous Integration. Retrieved from https://martinfowler.com/articles/continuousIntegration.html
3. Humble, J., & Farley, D. (2010). *Continuous Delivery: Reliable Software Releases through Build, Test, and Deployment Automation*. Addison-Wesley.

## External Links

- [GitHub Repository](https://github.com/NChaturvedi18/jenkins-cicd-playbook)
- [Jenkins Plugin Index](https://plugins.jenkins.io/)
- [Jenkins Community Forum](https://community.jenkins.io/)