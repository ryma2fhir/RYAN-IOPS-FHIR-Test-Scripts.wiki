# IOPS-FHIR-Validation-Terminology Workflow

This is started by a push from another repo containing FHIR resources that are to be validated. For example, [FHIR-R4-UKCORE-STAGING-MAIN](https://github.com/NHSDigital/FHIR-R4-UKCORE-STAGING-MAIN). The files to be validated will need to be directly within the following folder structure for the validatior to work:
- CapabilityStatement
- codesystems
- conceptmaps
- examples
- structuredefinitions
- valuesets

A capability statement containing the profiles that to be are used for validation is necessary if the repo is to be validated against profiles. If missing, the resources will be validated against the base FHIR.
The above folders can be empty or removed, but cannot contain folders themselves. Additional folders will not be validated.

## Secrets

The repo containing the FHIR resources MUST have the following secrets:
- ONTO_CLIENT_ID: 
- ONTO_CLIENT_SECRET
- FAILONWARNING: Used to enable strict validation. Set to `true` for validation to fail on any warning. Set to `false` otherwise. 
 