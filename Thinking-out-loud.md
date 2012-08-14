## currently

* a User can belong to an Organization
* an Organization has one User admin
* an Organization has different Jobs
* a Job has a Strategy that configures the crawler
* a Job is ultimately a series of Runs
* a Run holds the events that affected the state of a Job
* Runs are sequential, they never collide
* a JobActor is a state-machine reacting on events
  * user events: Refresh, BecomeLazy, etc.
  * crawler events: ResourceResponse
  * assertion events: Assertion
* replaying these events is enough to retrieve the state of a JobActor (not fully implemented)
* the state of a JobActor is a Run, plus a maintained view of some data (eg. number of errors, known urls)