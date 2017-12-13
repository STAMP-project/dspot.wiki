Strategy 1 (commit and push DSpot tests)
---------------------------
Idea:
* add a new source test root to the project's sources 
* automatically commit the generated code
* configure maven surefire to run the Dspot tests
* when new code is added, if existing generated and committed tests, DSpot should be executed again and replace the previously generated tests

Notes:
* Caveat: AFAIU the generated tests may not execute properly and thus there's a manual oversight to plan.
* Ideally the maven plugin for dspot should do that and output some logs in the console explaining how to use the modify one's pom.xml to commit and build the newly generated sources

Strategy 2 (manual analysis):
*  Since DSpot generation takes too much time we cannot run it as part of the build
* Have someone look at the generated tests and decide to integrate the salient part of them into the main source test tree (where manually-written tests exist).
* Note that right now this is hard to do since the generated tests are verbose and difficult to read, but this could be improved.
* The advantage is that the integrator may decide about irrelevant tests and take only things which have value.
* The downside is that it would take a lot longer to do IMO

