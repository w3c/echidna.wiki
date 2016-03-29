## Rationale

Under very special circumstances, W3C may grant **exceptions** to the validation requirements of specific documents published. A valid case could be that a spec is defining a new set of components, attributes, or even an entirely new language; it is to be expected that HTML and CSS validators would throw errors if those new elements are found _on the spec itself_. To allow those documents to pass the Specberus validation (and to be published by Echidna), exceptions may be defined.

Exceptions are, as the name indicates, exceptional. Support for them in Echidna/Specberus is limited, and could be rescinded at any point. Don't plan on your specifications to be wrong according to Specberus and be granted an exception to solve that.

Contact [`webreq@w3.org`](mailto:webreq@w3.org) to discuss exceptions or request one for your spec, or talk to us in the channel [`#pub`](irc://irc.w3.org:6667/pub) on [<abbr title="World Wide Web Consortium">W3C</abbr>'s public <abbr title="Internet Relay Chat">IRC</abbr> server](http://www.w3.org/wiki/IRC).

## Configuration

Exceptions are granted via [a `lib/exceptions.json` file](https://github.com/w3c/specberus/blob/master/lib/exceptions.json) installed on the server.

These are two examples of valid configuration:

```json
{"^hr-time-2$": [
    {"type": "at-rule",
     "rule": "validation.css"},
    {"rule": "validation.html"}
]}
```

```json
{"^webrtc$": [
    {"rule": "headers.copyright"}
]}
```

Rule names match the `exports.name` found in the [rules of specberus](https://github.com/w3c/specberus/tree/master/lib/rules).