This file is used by both:
- validate.test.ts
- validator.test.ts

It contains the following functions:

### raiseWarning
These warnings will always raise an error:
- incorrect type for element
- Error HTTP 401
- contains "must be in the format". Includes credential string, post-fetch filter url, and conditional url format. See [HAPI](https://github.com/search?q=repo%3Ahapifhir%2Fhapi-fhir+%22must+be+in+the+format%22&type=code)

These warning will always be ignored:
- Code system https://dmd.nhs.uk/ could not be resolved - *ontoserver cannot validate these codes"
- Inappropriate CodeSystem URL for ValueSet: http://hl7.org/fhir/ValueSet/all-languages - *see [HAPI FHIR #4152](https://github.com/hapifhir/hapi-fhir/issues/4152)
- LOINC related warning - - *ontoserver cannot validate these codes"
- includes code from ValueSet http://dicom.nema.org/ - *ontoserver cannot validate these codes"
- embedded HTML Tags in Markdown
- Error HTTP 403 Forbidden validating CodeableConcept
- SNOMED CT code is valid but not in a ValueSet that has the extensible binding 

### raiseError
These errors will always be ignored
- 