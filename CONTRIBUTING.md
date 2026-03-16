# Contributing to Ballo

Thank you for your interest in contributing to **Ballo**.

Ballo is an open collaboration project aimed at building a modern platform for discovering, attending, and remembering real-world experiences. During the early stages of the project, we welcome community input, ideas, and improvements that help strengthen the platform.

This document outlines how contributions should be made across the Ballo organization repositories.

---

# Project Status

The Ballo repositories are currently **open for collaborative development**, but the project may transition to **private repositories in the future** as development progresses.

Because of this planned transition, Ballo **does not accept contributions via repository forks**.

All contributions must be made through **branch-based pull requests within the repository**.

This allows the maintainers to maintain consistent code quality and development structure.

---

# Contribution Principles

When contributing to Ballo, please follow these guiding principles.

### Keep the Platform Stable

All changes should aim to improve reliability, performance, or usability without breaking existing functionality.

### Write Clean, Maintainable Code

Code should be readable, well-structured, and follow the repository’s coding conventions.

### Focus on the Core Product

Ballo is currently focused on building the core event platform. Contributions that align with this roadmap are prioritized.

### Respect the Development Roadmap

Major feature additions should be discussed with maintainers before development begins.

---

# Ways to Contribute

There are several ways to contribute to the Ballo project.

## Reporting Issues

If you encounter a bug or problem, please open a GitHub issue with:

* a clear description of the problem
* steps to reproduce the issue
* screenshots or logs if applicable
* expected vs actual behavior

This helps maintainers identify and resolve issues quickly.

---

## Suggesting Features

Feature suggestions are welcome.

When proposing a new feature, include:

* a clear description of the idea
* the problem it solves
* potential implementation ideas
* how it benefits the platform

Please search existing issues before creating a new one to avoid duplicates.

---

## Improving Documentation

Documentation improvements are extremely valuable.

Examples include:

* clarifying setup instructions
* improving architecture explanations
* fixing typos
* adding examples

---

## Submitting Code Contributions

All code contributions must follow the **branch-based workflow** described below.

---

# Development Workflow

Since forks are not used, contributors must follow this workflow.

### 1. Create a New Branch

Create a branch from the `develop` branch.

Example branch names:

```
feature/event-discovery
feature/event-wrapped
fix/ticket-checkin
docs/readme-update
```

Branch naming format:

```
feature/<feature-name>
fix/<issue-name>
docs/<documentation-change>
```

---

### 2. Make Your Changes

Implement your changes in the branch while following the repository coding standards.

Ensure that:

* the code compiles
* existing functionality is not broken
* new functionality is documented when necessary

---

### 3. Commit Your Changes

Use clear commit messages.

Examples:

```
feat: add event discovery endpoint
fix: resolve ticket validation bug
docs: update installation instructions
```

---

### 4. Open a Pull Request

Submit a pull request against the **develop branch**.

Your pull request should include:

* a clear title
* a description of the changes
* screenshots or examples if applicable
* references to related issues

---

### 5. Code Review

Maintainers will review your pull request and may request revisions.

Once approved, the pull request will be merged.

---

# Code Standards

Each repository may have specific coding standards, but general guidelines include:

### Clean Architecture

Code should be modular and organized by responsibility.

### Descriptive Naming

Variables, functions, and files should use clear, descriptive names.

### Consistent Formatting

Follow the formatting conventions used within the repository.

### Avoid Unnecessary Complexity

Favor simple and maintainable solutions.

---

# Repository Structure

The Ballo organization contains several repositories.

Examples include:

### ballo-mobile

Mobile application built with React Native.

### ballo-api

Backend API built with NestJS.

### ballo-web

Public website and web platform.

### ballo-admin

Internal administrative dashboard.

### ballo-docs

Project documentation and architecture guides.

Each repository may contain its own development guidelines.

---

# Security

If you discover a **security vulnerability**, please do not open a public issue.

Instead, contact the maintainers directly so the issue can be addressed responsibly.

---

# Communication

Constructive and respectful communication is essential.

Please:

* be respectful in discussions
* provide helpful feedback
* focus on improving the project

---

# License

By contributing to Ballo, you agree that your contributions may become part of the project and distributed under the repository's license.

---

# Final Note

Ballo is being built to power the next generation of real-world experiences.

Your contributions help move the project forward and shape the future of the platform.

Thank you for being part of the Ballo community.
