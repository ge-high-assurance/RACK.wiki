<!-- markdownlint-disable first-line-heading -->
<!-- markdownlint-disable line-length -->

:construction: :construction:
:construction_worker: Dave Archer (dwa@galois.com)

## Introduction

This cookbook aims to provide a common usage guide for the RACK data model, so that data providers and data consumers can find common ground in how our model is used. Currently, the cookbook is very preliminary. As we work with other ARCOS performers, recipes appropriate to the systems and evidence relevant to the program will be added here. In many cases, noted in _red_, we need to modify or add detail to the RACK data model to accommodate the recipes shown here. As updates are made, notes in _red_ will be removed. Titled boxes shown in _green_ either refer to other recipes in this cookbook, or those that will be added later.

## Recipes

### Recipe 1 - Systems and Their Components

This recipe recommends how hierarchical structure of systems can be represented. For now, we support a simple tree-structured directed graph of system components and their inclusion in other system components.

![ReviewModel](images/cookbook/recipe-system.png)

### Recipe 2 - Testing of System Implementation

This recipe recommends how tests, test suites, and test resuits can be modeled. For now, we support the notions that tests are part of test suites, and that test results _use_ (rely on) tests and the components that they test. Elements shown _outside_ the green box are additional parts of the RACK data model related to, but not directly part of, testing. Note that as of this initial draft, we do not include a full recipe for the process of test development or test execution activities.

![ReviewModel](images/cookbook/recipe-testing.png)

### Recipe 3 - High and Low Level Requirements

This recipe recommends how low level and high level requirements can be modeled, and includes the notion of requirements specifications.

![ReviewModel](images/cookbook/recipe-requirements.png)

### Recipe 4 - Structural Coverage Analysis

This recipe recommends how to structure evidence about structural coverage analysis, based on test suite results and requirements specifications for coverage.

![ReviewModel](images/cookbook/recipe-structural-coverage.png)

### Recipe 5 - Requirement Verification to Standards

This recipe recommends how to model standards documents and verification about compliance to them.

![ReviewModel](images/cookbook/recipe-verification.png)
