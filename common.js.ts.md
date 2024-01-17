This file is used by both:
- validate.test.ts
- validator.test.ts

It contains the following functions:

### raiseWarning
Allows warnings to be raised or ignored. Return true for raising, false for ignoring. All warnings SHALL have a comment detailing why they have been included. Any issues with the HAPI server SHALL also have a issue raised within [HAPI-FHIR Github](https://github.com/hapifhir/hapi-fhir/issues).

### raiseError
These errors will always be ignored
Allows errors to be raised or ignored. Return true for raising, false for ignoring. All warnings SHALL have a comment detailing why they have been included. Any issues with the HAPI server SHALL also have a issue raised within [HAPI-FHIR Github](https://github.com/hapifhir/hapi-fhir/issues).