RunCancelled and REunCOmpleted: should have their own JobData

RunUpdate
* use Run.Context everywhere
* add JobData in RunUpdate
* remove UpdateData

make Run.Context a case class

remark: there is no message saying "there is a new Job"

add a "identifier" in Assertion
* must be positioned by the assertors
* simplest way: assertion.title.hashCode

current JobData would become RunData
new JobData that would have all informations for rendering Job data
TODO: define a new class for the Job status: Searching, Validating (derived from Running+JobData), NeverStarted, Cancelled, Completed, Zombie

JobData == JobView(tout sauf collection)  <-- User.enumerator and Job.enumerator

ResourceData == ResourceView

AssertionData1(assertorId, errors, warnings, assertions)
AssertionView - description - contexts
AssertionData1
AssertionView - resources

VSUpdate

  RunUpdate
    UpdateData
    RunCompleted
    RunCancelled
    ResourceUpdate(runContext, url, nbErrors, nbWarnings, lastValidation)
    Assertion(runContext, identifier, assertion)



case class JobUpdate(
  name: String,
  url: String,
  status: 



![http://www.w3.org/2013/02/22-vs-runeventbus-architecture.png](http://www.w3.org/2013/02/22-vs-runeventbus-architecture.png)