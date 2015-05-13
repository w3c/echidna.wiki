#### What's the difference between *Echidna* and *Specberus*?
[Echidna](https://github.com/w3c/echidna) is the central piece of software of this new publication system at <abbr title="World Wide Web Consortium">W3C</abbr>. We sometimes call it the &ldquo;orchestrator&rdquo;.  
[Specberus](https://github.com/w3c/specberus) is the new *pubrules* checker.

#### Can I check my document against Specberus before I attempt to publish?
In fact, you are encouraged to do that. That way, you might save yourself some time re-submitting the same document for publication over and over again. It will also spare the public mailing list ([`public-tr-notifications@w3.org`](mailto:public-tr-notifications@w3.org)) some noise, as every failed attempt to publish is reported there.

#### So, where is Specberus?
[`http://www.w3.org/2014/10/pubrules/`](http://www.w3.org/2014/10/pubrules/)

#### Can I publish a <abbr title="First public working draft">FPWD</abbr> with Echidna? A <abbr title="Working group note">WG-NOTE</abbr>? A <abbr title="Recommendation">REC</abbr>?
No, no and no. At this early stage, Echidna can handle only <abbr title="Working draft">WD</abbr>s. The system will be extended to support other types of specs soon. The FPWD still has to be published *manually*, but after that, subsequent revisions of the draft can be submitted to Echidna.

#### Can I publish a document that is written in HTML 4.01 or XHTML 1.x?
No. Only HTML5 documents are supported (both HTML and XML syntax).

#### What can I do with the software of Echidna and Specberus? Is it open source?
Both projects are copyright W3C. Both are also open source, released under the MIT license. You are free to fork, use and share, under the terms of that license.

#### I found a bug. What shall I do?
You can send a bug report to [`public-pubrules-comments@w3.org`](mailto:public-pubrules-comments@w3.org).  
You can also file a new issue [for Echidna](https://github.com/w3c/echidna/issues/new), or [for Specberus](https://github.com/w3c/specberus/issues/new), depending on the piece that is affected.  
Forking a project and submitting a <abbr title="Pull request">PR</abbr> to fix the bug you found will make you sleep much better.

#### But, wait. I use [spec-generator](https://github.com/w3c/spec-generator) for my documents. What about me?
We've got your back. Some limited support for spec-generator is available at this stage. You should publish using a `manifest` file, and tweak it in a special way. Contact the team for more information.

#### What about other preprocessors, like Bikeshed or Anolis?
We are really interested in adding support for those too in future releases. Please do talk to us; we want to find with you the best way to tackle those soon.

#### I have great ideas to improve this system. Who will listen?
[We will](mailto:public-pubrules-comments@w3.org).

#### I'm calling Echidna from my web site. Why does it fail?
If you're invoking the Echidna API from a web application (as opposed to calling from a backend, eg a GitHub hook), your requests will fail because of the [same-origin policy](https://en.wikipedia.org/wiki/Same-origin_policy). Please [contact us](mailto:public-pubrules-comments@w3.org) to have your host added to our [list of permitted clients](https://github.com/w3c/echidna/blob/master/config.js.example#L20).

#### My group has moved, and we're now working at a different site. But I registered the token with the old URL. What shall I do?
Please contact us. We plan to make tokens more versatile, and offer tools, eg a form, to let users handle this kind of situations by themselves. But in the meantime, the URL associated to your token will have to be changed manually by the Echidna team.

#### These things have weird names. What do they mean, and how are they pronounced?
Specberus (*spĕk′bər-əs*) was born first. Legend has it that it's a portmanteau of &ldquo;specification&rdquo; and &ldquo;Cerberus&rdquo; (the mythical dog). However, only [@darobin](https://github.com/darobin) knows for sure.  
Echidna (*ĭ-kĭd′nə*) oversees and controls Specberus and the other pieces of the process, and because of that it is named after Cerberus' mother.

#### Can I setup Echidna locally?
Almost, but not completely yet: parts of the system are linked to W3C's DB and the IPP system.
We tried to expose as much as possible in the source code provided in GitHub.
At the minimum, you should be able to run [Specberus](https://github.com/w3c/specberus) locally and also the [`third-party-resources-checker`](https://github.com/dontcallmedom/third-party-resources-checker).  
Refer to the section [*Hacking Echidna as a developer* in the README](https://github.com/w3c/echidna#hacking-echidna-as-a-developer) for more information.  
There is an [ongoing effort](https://github.com/w3c/echidna/issues/97) to decouple Echidna from hard dependencies, and have it running stand-alone emulating those other parts with stubs.

#### Who created this outstanding piece of engineering?
The people at W3C, with the help of a few close collaborators.  
Check the *contributors* graphs [for Echidna](https://github.com/w3c/echidna/graphs/contributors) and [for Specberus](https://github.com/w3c/specberus/graphs/contributors) for more details.

#### Where can I find you to continue this nice conversation?
In [`public-pubrules-comments@w3.org`](mailto:public-pubrules-comments@w3.org), and also in the channel [`#pub`](irc://irc.w3.org:6667/pub) on [<abbr title="World Wide Web Consortium">W3C</abbr>'s public <abbr title="Internet Relay Chat">IRC</abbr> server](http://www.w3.org/wiki/IRC).