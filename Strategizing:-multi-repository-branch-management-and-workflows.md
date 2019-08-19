The purpose of this document is to collect requirements for managing GEOS in a multi-repository context and then possibly use the requirements to develop appropriate tools to simplify/coordinate our software development.   Currently we are using manage-externals which does some things very well, but it is intentionally narrow in scope.  Possibly the solution is to extend manage-externals, or possibly just supplement, and maybe to replace.


Requirements:

* A mechanism must be provided to allow multiple fixtures to coordinate versioning of subcomponents.   The poster-child here is the GEOS_ChemistryGridComp.   The ADAS fixture must be able to ensure in some automatic fashion that it is selecting the same chemistry version as the GCM fixture.
* Enable multi-repository "develop" branches that do not require explicit/manual tagging of each repository and then manually updating the Externals.cfg file.
* Enable testing of changes that span multiple repositories that simplifies coordination of pull requests and tagging.
* Provide capability to "diff" from baseline tag of the fixture.
