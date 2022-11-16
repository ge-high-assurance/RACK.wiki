<!-- markdownlint-disable first-line-heading -->
<!-- markdownlint-disable line-length -->

## Introduction

This cookbook aims to provide a common usage guide for the RACK data model, so that data providers and data consumers can find common ground in how our model is used. As we work with other ARCOS performers, recipes appropriate to the systems and evidence relevant to the program will be added here.

## Recipes

### Recipe 1 - Systems and Their Components

This recipe recommends how hierarchical structure of systems can be represented. For now, we support a simple tree-structured directed graph of system components and their inclusion in other system components.

![ReviewModel](images/cookbook/recipe-system.png)

Click here to download [Recipe 1](recipeNodegroups/recipe01-system.json).

### Recipe 1a - Creation of Systems

System development is a type of ACTIVITY related to the creation of one or more system components.

![ReviewModel](images/cookbook/recipe-systemdevelopment.png)

Click here to download [Recipe 1a](recipeNodegroups/recipe01a-systemdevelopment.json).

### Recipe 1b - Systems Interfaces

INTERFACE describes directed connections between a SYSTEM, providing what another SYSTEM requires. Source SYSTEM provides what the INTERFACE offers; destination SYSTEM requires what the INTERFACE offers. The INTERFACE commodity (with values of type string) is the thing conveyed by the INTERFACE.

![ReviewModel](images/cookbook/recipe-systeminterface.png)

Click here to download [Recipe 1b](recipeNodegroups/recipe01b-systemInterface.json).

### Recipe 2 - Testing

This recipe recommends how test procedure, test steps, and tests are modeled. This recipe also recommends how test log, test records, and test results are modeled. The contents of test procedures are test steps, and the contents of test steps are tests. Analogously, the contents of test logs are test records, and the contents of test records are test results.

![ReviewModel](images/cookbook/recipe-testing.png)

Test records logs test steps, while test results confirms tests. This is how the two sides link.

![ReviewModel](images/cookbook/recipe-testing2.png)

Test Execution is a type of ACTIVITY, where test procedure is what was executed.

![ReviewModel](images/cookbook/recipe-testing3.png)

Test step sequences are specified by _nextStep_. Analogously, test record sequences are specified by _nextRecord_.

![ReviewModel](images/cookbook/recipe-testing4.png)

Finally, test verifies an ENTITY (such as a REQUIREMENT).

![ReviewModel](images/cookbook/recipe-testing6.png)

Click here to download [Recipe 2 (1)](recipeNodegroups/recipe02-testing1.json), [(2)](recipeNodegroups/recipe02-testing2.json), [(3)](recipeNodegroups/recipe02-testing6.json).

### Recipe 3 - High and Low Level Requirements

This recipe recommends how low level and high level requirements can be modeled, and includes the notion of requirements specifications.

![ReviewModel](images/cookbook/recipe-requirements.png)

Click here to download [Recipe 3](recipeNodegroups/recipe03-requirements.json).

### Recipe 4 - Structural Coverage Analysis

This recipe recommends how to structure evidence about structural coverage analysis. The structural coverage ANALYSIS _used_ an executable object FILE and a TEST\_PROCEDURE. The ANALYSIS is _runBy_ a test engineer and was _analyzedWith_ a structural analysis tool. The ANALYSIS\_OUTPUT _wasGeneratedBy_ the ANALYSIS. The sturctural coverage analysis is on a source code file, which is specified in the  _analyzes_ relation of ANALYSIS\_OUTPUT.

![ReviewModel](images/cookbook/recipe-structural-coverage.png)

Click here to download [Recipe 4](recipeNodegroups/recipe04-structuralCoverage.json).

### Recipe 5 - Verification Activity to Standards

This recipe recommends how to model standards documents and verification about compliance to them.

![ReviewModel](images/cookbook/recipe-verification.png)

Click here to download [Recipe 5](recipeNodegroups/recipe05-verification.json).

### Recipe 6 - Hazard Structure

This recipe recommends how to model hazards and they are mitigated. Additionally, traceability of the hazard can be captured using _wasDerivedFrom_.

![ReviewModel](images/cookbook/recipe-hazard.png)

Click here to download [Recipe 6](recipeNodegroups/recipe06-hazard.json).

### Recipe 7 - Models

This recipe recommends how to connect an ENTITY to its MODEL and where that model is used. In this example, the MODELs of REQUIREMENTs that are used for requirement ANALYSIS such as completeness or conflict.

![ReviewModel](images/cookbook/recipe-model.png)

Click here to download [Recipe 7](recipeNodegroups/recipe07-models.json).

### Recipe 8 - Data Dictionary Terms

This recipe recommends how to connect connect DATA_DICTIONARY_TERMs to an ENTITY (such as a REQUIREMENT) that provides it, and also how to connect to an ENTITY that consumes it.

![ReviewModel](images/cookbook/recipe-datadictionary.png)

Click here to download [Recipe 8](recipeNodegroups/recipe08-datadictionary.json).
