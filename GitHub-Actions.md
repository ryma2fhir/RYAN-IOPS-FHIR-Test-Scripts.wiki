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

## Prerequisites

The workflow uses the following software

- Maven
- npm
- java

These are all installed on ubuntu-latest, more info on this runner, and the software installed can be found at [GitHub runner-images](https://github.com/actions/runner-images).

## Workflow Steps

**Check out IOPS-Validation **  
Checks out this repo as `validation`. See [checkout](https://github.com/actions/checkout) for more details.

**Check out validation-service-fhir-r4**  
Checks out [IOPS-FHIR-Validation-Service](https://github.com/NHSDigital/IOPS-FHIR-Validation-Service) as `validation-service-r4`. See [checkout](https://github.com/actions/checkout) for more details.

**Cache Maven packages**  
Caches maven build to speed up validation time. If pom file has changed, then the cache is ignored and starts a full build. This is then cached for next time. See [cache](https://github.com/actions/cache) for more details.

**Install npm**  
Installs npm in `validation` repo

**Configure FHIR Validator**
* Starts the npm package The start is defined in package.json as "ts-node src/configureValidator.ts"

**Build FHIR Validator**  
`mvn clean package`
- - Clean: remove target folder
- - Package: Follows the lifecycle phase `validate >> compile >> test (optional) >> package`.
    
**Run FHIR Validator**  
`nohup java -jar validation-service-fhir-r4/target/fhir-validator.jar --terminology.url=https://ontology.nhs.uk/production1/fhir --terminology.authorization.tokenUrl=https://ontology.nhs.uk/authorisation/auth/realms/nhs-digital-terminology/protocol/openid-connect/token --terminology.authorization.clientId=${{ secrets.ONTO_CLIENT_ID }} --terminology.authorization.clientSecret=${{ secrets.ONTO_CLIENT_SECRET }} --aws.validationSupport=false --aws.queueEnabled=false &
          sleep 120`
- nohup: no hang up is a command in Linux systems that keep processes running even after exiting the shell or terminal
- java -jar: run the jar file passing the parameters listed after each -- 
- The fhir-validator.jar is created from the pom.xml file within validation-service-fhir-r4. This brings in the two sources /src/main and /src/test, which are the production and test environments respectively.

**Run Test**  
Run `npm test` inside `validation`. The `test` is defined in package.json as `jest --runInBand src/validate.test.ts`
