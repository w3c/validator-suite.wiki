### January 30th 2014

* Migration to play 2.2

### January 29th 2014

* feature: Coupons
* updated the internal validators
* fix: It was impossible to start a job on a website served as "application+xhtml/xml" due to an incorrect content-type parsing

### December 9th 2013

* increased the number of credits for the first 3 offers
    - Tiny: from 200 to 1000
    - Small: from 1000 to 3000
    - Medium: from 4000 to 8000
* added testimonials on the homepage
* fix: expiration date was not set correctly
* misc: logs compression, updated report screenshot

### December 4th 2013

* fix: the final assertor result of a job was lost (#351)
* fix: an unexpected event was logged every time a job completed (#279)
* fix: all resources of a grouped assertion were broadcasted in the socket instead of a fixed number of them, resulting in high bandwidth consumption for big jobs when displayed grouped by messages
* misc UI fixes
* style refactoring

### November 28th 2013

* fix: the run button of a report was not functional
* fix: legend count was updated when the job data is being streamed (closes #289)
* fix: added missing language strings
* enhancement: show an error message if the entrypoint is redirected to a "non-child" URL and ask the user for confirmation instead of updating the job directly.
* enhancement: close the socket on completed job (#234)
* misc: mailing campaign 1 assets

### November 21th 2013

* ask user confirmation before re-running a job (#305)
* fixed documentation warnings (closes #324)
* added registration date on the user model (#319)
* added the "emails" admin command to get the comma separated list of the emails of opted-in users.
* assets for email campaign:
https://validator-suite.w3.org/assets/mailing/campaign1/

### November 20th 2013

Greatly reduced failures of job creation thanks to a better detection of issues with the entrypoint and more detailed error messages. Also reduces the likeliness of failed jobs (succesfull jobs with 0 pages) Detected issues:

- connection issues
- invalid http code (must be either a redirect or a 200)
- lack of content-type header
- invalid mimetype (the starting point mimetype must be one supported by validator.nu)
- lack of location header when the status is 3xx
- redirection to another domain or sub-domain (the user is suggested the new URL as the job entrypoint)
- redirection to an upper-level URL (the job is automatically updated with the final URL)

Related tickets: #188, #227, #291, #347

### November 18th 2013

* lots of refactoring regarding forms, several message fixes as a result and full asynchronism (#278, #332)
* refactoring and some reorganization of the language file
* added Collapse/Expand all button (#318)
* added modal dialog for the register form (#297)
* fixed sorting of resources in a grouped by message report (#342)
* fixed referrer lost in some cases (#309)
* fixed missing Accept-Language header producing unexpected errors on some customers websites (#346)
* fixed email actor logging (#333)
* implemented a command to delete users (#340)
* misc: error page optimizations, logs, styling

