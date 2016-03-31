Steps in the publishing algorithm.  
See also: [`app.js#L104`](https://github.com/w3c/echidna/blob/master/app.js#L104) and [`lib/orchestrator.js#L353`](https://github.com/w3c/echidna/blob/master/lib/orchestrator.js#L353).

1. Retrieve documents
  - Inputs:
    - Editor's URL
    - Location to download
  - Outputs:
    - Status: ok, error
    - Errors

2. [Specberus](http://www.w3.org/2014/10/pubrules/)
  - Inputs:
    - URL to check
    - Profile?
  - Outputs:
    - Status: ok, failure, error
    - Errors

4. [Get metadata](https://github.com/w3c/echidna/wiki/Metadata-extracted-from-the-document)
  - Inputs:
    - Document temporary location
  - Outputs:
    - Status: ok, error
    - Document metadata
    - Errors

5. Publication
  1. Install on TR under /TR/[year]/WD-[shortname]-[yyyymmdd]/ with CVS
    - Inputs:
      - Document temporary location
      - Final destination under TR
    - Outputs:
      - Status: ok, error
      - Errors
  2. Add entries to the DB (publication system call)
    - Inputs:
      - Document metadata
    - Outputs:
      - Status: ok, error
      - Errors
  3. Generate shortlink
    - Inputs:
      - URL in TR
      - Shortname
    - Outputs:
      - Status: ok, error
      - Errors
  4. Generate CfE reminders
    - Inputs:
      - None?
    - Outputs:
      - Status: ok, error
      - Errors
  5. Send notifications?