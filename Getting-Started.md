Marva is an Bibframe RDF/XML editor used at the Library of Congress. While it is primarily intended to be used at LC it can be used to edit arbitrary BF records.

The `marva-quartz` repo contains the Vue3 front-end code of the editor. This client can accept incoming XML packages, render them in a defined profile and export/post the modified version. It does however have some functionality that is dependent on a back-end system running it. Here is a list of incomplete features and requirements.

| Feature    | Notes |
| -------- | ------- |
| Load BF Work/Instance package  | Requires hosted BF Editor profiles, public LC profiles [available/hosted at GitHub](https://github.com/lcnetdev/bfe-profiles/tree/main/profile-prod) .    |
| Edit BF Work/Instance package |     |
| "Save" in progress work    | Requires back-end system    |
| "Post" edited Work/Instance package    |  Can send XML package to endpoint, you need to provide the endpoint back-end   | 
| Preview of BF-to-MARC conversion | Requires back-end system |
| Scriptshifter Transliteration integration | Requires back-end system (open service hosted by LC) |
| Lookup Resources in the id.loc.gov ecosystem (Names/Subjects/Vocabulary Terms) | |
| Be configured to use external authorities | Requires back-end system |
| Publish name authorities | Requires back-end system |
| Copy Cataloging | Requires back-end system + OCLC API keys |
| Shelf Listing | Requires back-end system |





1. Getting the tool  