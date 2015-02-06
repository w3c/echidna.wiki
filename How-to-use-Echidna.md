# Token

To use the automated publication workflow system, you first need to get a token associated with a specification. Ask your team contact to [generate a token](https://github.com/w3c/echidna/wiki/Token-creation) for your specification. 

# Check your document using Specberus

Make sure your document passes [Specberus](https://lists.w3.org/Archives/Public/public-tr-notifications/) with the default options.

# Request a publication

Once you have a token, you can submit your document via a `POST`:
```
curl 'https://labs.w3.org/echidna/api/request' --data 'url=<documentUrl>&decision=<decisionUrl>&token=<token>'
```

You may also want to publish a compound document. If that's the case, you can submit a manifest instead of an html page and add an addition parameter `isManifest=true`.
Note: the first file listed in the manifest will be renamed `Overview.html`
```
curl 'https://labs.w3.org/echidna/api/request' --data 'url=<documentUrl&decision=<decisionUrl>&isManifest=true&token=<token>'
```

The `POST` will return a unique identifier you can use to get the status of the request

# Result of the request
## Email notification

After a request has been processed, an email is sent to `public-tr-notifications@w3.org` with the result of the publication. Check the [mailing list archive](https://lists.w3.org/Archives/Public/public-tr-notifications/).

## `/api/status`

Another way to check the status of the request is to query `/api/status` with the unique identifier returned by the `POST`:
```
GET http://labs.w3.org/echidna/api/status?id=<id>
```

# Current limitations
- only ordinary Working Drafts (**no** FPWD, LC, CR, PR, or REC)
- previous version must be a FPWD or ordinary WDs
- only HTML5 documents
- no multiple deliverers (no joint Working Groups deliverables)
- only normative documents
- only documents published under the August 1, 2014 process document