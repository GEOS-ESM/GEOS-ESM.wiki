# Introduction

The title for this wiki is intentionally provocative.  Your productivity and that of the gatekeepers can be significantly improved if (almost all) changes are zero-diff (ZD) with respect to the baseline.   This page will explore the reasoning behind that statement as well as provide some insights/guidance on how to go about making ZD changes to the model.

Just in case not everyone is familiar with the terminology,  a ZD change to the model is one that exactly reproduces the results of the unmodified model *to the last bit*     Depending on the context, some might expand the class of ZD changes to include modifications to purely diagnostic variables, but in the context of this wiki page the deciding factor will be the tests that are applied in the change approval process.   If the tests are blind to a change then the change is ZD.   (But subsequent analysis may lead to new tests!)

# So, just how do ZD changes improve productivity?    

1. ZD changes are much easier to assess by gatekeepers and such assessments may be fully automated someday in the future.   This frees up the gatekeepers to focus on the more time-demanding activity of evaluating changes to the model due to the non-ZD changes.  Yes, your ZD change is of course in preparation for a non-ZD change, but that this approach provides clean separation between those two aspects.

2. Because your ZD changes can be more readily merged into the code base, you will spend less time maintaining/updating a feature branch while waiting for your process to be improved.    This also reduces risk of ugly merge conflicts down the road.

3. Perhaps the most important aspect of this approach is for changes that span multiple repositories.   Because we can generally only evaluate changes in the context of the full GCM, our testing/approval processes for the sub-projects (GMAO_Shared, MAPL, GEOSchem_GridComp, etc) are inadequate.    This requires careful instructions to the gatekeepers and careful coordination of the merge process.      But with zero-diff changes the change to each repository can be evaluated independently using the standard tests.



