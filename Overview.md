# Overview of C4InterFlow

## Description

C4InterFlow is a comprehensive toolchain designed for Software Engineers, Architects, Product Owners, and QA teams. It streamlines the generation of Architecture as Code from .NET source code and Excel/CSV Architecture Repositories, supporting both C# and YAML formats. The toolchain offers versatile capabilities including:

- Generation of Architecture as Code from .NET and Excel/CSV sources.
- Manual creation of Architecture as Code in C# or YAML.
- Generation of detailed C4 and Sequence diagrams at various levels and scopes.
- Advanced querying of Architecture as Code to uncover interface dependencies, with support for JSON Path-like syntax.
- Custom diagram generation based on query results.
- Business Process description through Activities and Interface utilization.

## Main Features

* **Architecture as Code Generation:** From .NET source code and Excel/CSV repositories.
* **Diagram Generation:** Produce detailed C4 and Sequence diagrams at multiple granularity levels.
  * Levels of details: Context, Container and Component
  * Scopes: all Software Systems, per Software System, per Software System Interface, par Container, per Container Interface, per Component and per Component Interface
- **Querying Capability:** Investigate dependencies between interfaces using a JSON Path-like syntax.
- **Custom Diagrams:** Generate tailored diagrams based on specific query results.
- **Business Process Description:** Define processes through Activities and their interaction with Interfaces.

## System Requirements

- Java PlantUML .jar (embedded within the project).

## Getting Started

- Utilize the provided CLI capabilities within any C# Command Line App.
- Choose a strategy for Architecture as Code generation.
- Utilize CLI commands and options to generate or manually write Architecture as Code and to start drawing diagrams.

## Support

- For help or to report issues, please raise [GitHub issues](https://github.com/SlavaVedernikov/C4InterFlow/issues).

## Contributions

- Adhere to .NET coding standards.
- Work on approved issues only.
- Submit contributions via Pull Requests for review.

## Acknowledgements

- Inspired by the [C4 Model](https://c4model.com/), [C4-PlantUML project](https://github.com/plantuml-stdlib/C4-PlantUML), and [c4sharp project](https://github.com/your-github-repo/c4sharp).

---
Note: This document is subject to change. Users are encouraged to check back regularly for updates.


