This file is used by both:
- validate.test.ts
- validator.test.ts

It contains the following functions:

## function raiseWarning(issue: OperationOutcomeIssue, failOnWarning:boolean)
These warnings will always raise an error:
- incorrect type for element
- Error HTTP 401
- contains "must be in the format". Includes credential string, post-fetch filter url, and conditional url format. See [HAPI](https://github.com/search?q=repo%3Ahapifhir%2Fhapi-fhir+%22must+be+in+the+format%22&type=code)
- 