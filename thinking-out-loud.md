## currently

* a User can belong to an Organization
* an Organization has one User admin
* an Organization has different Jobs
* a Job has a Strategy that
  * configures the crawler
  * defines the max number of resources
* a Job is ultimately a series of Runs
* a Run holds the events that affected the state of a Job
* Runs are sequential, they never collide
* a JobActor is a state-machine reacting on events
  * user events: Refresh, BecomeLazy, etc.
  * crawler events: ResourceResponse
  * assertion events: Assertion
* replaying these events is enough to retrieve the state of a JobActor (not fully implemented)
* the state of a JobActor is a Run, plus a maintained view of some data (eg. number of errors, known urls)
* the data is never deleted from the store (cf. CQRS architecture)
* a JobData is the summary of information that the user cares about (number of errors, warnings, resources, etc.)
* a Job's history is made of JobDatas (not strictly like that, but not far at all)

### drawbacks

* Run does not exist from the user perspective
* no sharing of retrieved resources across Jobs
* as the discovery and assertion phases are unified, no way to let the user configure how and on what resources assertions should be made

## proposal

### remove the notion of Run

* stop spreading the information across Runs
* keep the information at the Job level

### JobData

It can either be
  * a query in the store
  * a data structure maintained in the JobActor

It's a trade-off between "easy to develop" and "saving a complex query for the store"

### decouple discovery and assertion phase

1. user enters url entrypoint
2. the crawler starts discovering as many resources as possible (upper limit?)
3. user sets up jobs
  * filters out discovered resources
  * make assertor calls
4. we maintain a report view from assertor call results

### data flow

The result of the crawl is
* local copy of the resources, this includes HTTP headers
* metadata (eg. extracted links)

A job can be seen as a function from a crawl-result to a list of Assertions.

The following invariant holds:

(jobData, report) = jobs.map(job => job(crawlResult)).flatten

In English: the current jobData and report (including all the derivate views) are a function of the result of applying the jobs (through the relevant Assertors) to the result of a crawl, and then aggregating the data.

The invariant says what happens when we detect that a resource is created, deleted or updated.

### pros

* simplifies architecture
* better workflow for user
* prepare the filed for the external Assertors

## open questions

* how to unify
  * pricing strategy that relies on a "maximum number of resources"
  * the number of resources we discover
  * what kind of resources we crawl first
  * the number of resources we can send to the assertors, and which ones
  * share the numbers across several crawls and joba