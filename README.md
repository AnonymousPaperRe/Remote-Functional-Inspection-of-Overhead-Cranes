# Remote Functional Inspection of Overhead Cranes

This repository provides the evaluation datasets developed for remote 
functional inspection of overhead cranes, focusing on natural-language 
inspection request translation and engineering admissibility verification.

## Test Datasets

The `test dataset` folder contains two evaluation datasets:

### 1. Inspection Request Translation Dataset

A total of 150 natural-language inspection requests, organized into 
three complexity levels:

| Complexity Level | Number of Requests |
|------------------|-------------------:|
| Basic            | 50                 |
| Medium           | 50                 |
| Hard             | 50                 |
| **Total**        | **150**            |

This dataset is designed to evaluate the translation of natural-language 
inspection requests into structured operation specifications, including 
subsystem-specific actions, operational parameters, and temporal relationships.

### 2. Admissibility Verification Dataset

A total of 50 test cases designed to evaluate rule-based engineering 
admissibility verification of generated operation specifications, covering:

- Specification completeness and consistency
- Subsystem capabilities
- Operating limits
- State-dependent execution preconditions

The dataset supports the evaluation of whether generated operations 
satisfy the engineering requirements for overhead crane operation.
