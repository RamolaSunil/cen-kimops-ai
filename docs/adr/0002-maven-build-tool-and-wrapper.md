# ADR 0002: Maven build tool and wrapper for CenKIMOps AI

- Status: Accepted
- Date: 2026-12-19

## Context

CenKIMOps AI will require multiple external libraries and dependencies as development progresses. Managing these dependencies manually would be time-consuming and error-prone.

The project also needs a standardized way to compile source code, run tests, package the application, and produce consistent builds across developer machines and CI/CD environments.

A build automation tool is therefore required.

## Options considered

1. Maven with a globally installed Maven distribution
2. Maven with Maven Wrapper
3. Gradle with Gradle Wrapper

## Decision

I chose **Maven with Maven Wrapper**.

- Maven provides dependency management and automates compilation, testing and packaging.
- Maven Wrapper ensures that developers use the Maven version configured by the project.
- Different projects can use different Maven versions without requiring developers to manage multiple global installations.
- CI/CD pipelines can use the same Maven version as local development, improving build consistency.
- Developers do not need to install Maven globally. The Wrapper downloads the configured Maven distribution when it is not already available locally.
- A compatible JDK is still required.

Project tool versions:

- Java: 25
- Maven: 3.10.3
- Maven Wrapper: 3.3.4

## Consequences

- Builds become more consistent across developer machines and CI/CD environments.
- Dependency management and build tasks are standardized.
- The first Wrapper execution requires downloading the Maven distribution, so it needs network access unless the distribution is already cached.
- The repository contains additional Wrapper scripts and configuration files (`mvnw`, `mvnw.cmd` and `.mvn/wrapper/`).
- The project must maintain its configured Maven version when upgrading build tooling.
- Maven is widely used in Java projects, but the team must learn its conventions, lifecycle and plugin configuration.