** STATUS: WORK IN PROGRESS. This is proposal is a draft currently in discussion *within* the VS Team **

_This relates to [issue #239 "Document the Credits plan idea"](https://github.com/w3c/validator-suite/issues/239)._

The "Credits plan" proposal is an upgrade of the [previous __One Time__ service plan](https://validator-suite.w3.org/pricing).

#Background

* The former "Subscription plan": monthly subscription to validate a maximum of X unique pages (unique URIs) for the duration of the subscription (at least 3 months).
* Since Nov 2012, 46 potential customers requested more information. All received an answer. No one purchased.
* Examples of typical requests:

***

We would like to validate all the websites produced before launching and we would like to test this every 6 months for launched websites

***
Can we order your product per 1 month to try it?

***
Is the possibility to carry forward the unused pages credit to next month as it is unlikely for us to have 5k pages to be checked all the time.  Also, once the reports have been generated, how long will they
be keep for records? And would that be possible to create project within the console and set up a crawl limit to the web site analysed so to not consume all the credit just for one site?

***
Does the one time one job for $40 allow you to scan the site more than once i.e. Scan it first to obtain the errors and then once fixed scan it again to check they have been fixed?

***
USPTO has ~650,000 web pages; however, we'd likely want to be able to focus the validation suite report on selected areas of our site rather than all of it.  And I would expect our use to be very cyclical: test an area of the site, adjust, test, adjust and then concentrate on other task before picking up validation testing again.

***

I would imagine at the "Up to 1000" pages and the way I read it is that we can re validate and then make amendments to the offending code as many times as we need to, on those "Up to 1000 pages", is that correct?

***
# "Credits Plan" & Timing

* The proposed "Credits plan" is an upgrade of the "One Time plan" and a simplification of the former "Subscription plan" providing flexibility and freedom: a user purchases X Page Credits, to use at his/her discretion, for one or more sites, but within a time limit (for legal reasons); for each page validation , the Page credits counter is decremented
* The proposed "Credits plan" can be shipped October 7th (using the current resources)

# User profile, credits counter and expiration date

* A profile is created  for each registered user (name, email, opt-in, Page credits, exp date)
* All credits (Page Credits) have an expiration date (3 months after purchase?).
* For each purchase of additional credits, the Credits counter is incremented and the new expiration date = day of purchase + 3 months
* User is informed of his remaining credits and the expiration date when he logs in and from his profile.
* Before expiration date the user will be informed by email of this deadline.

# Pricing

The proposed prices for the "Credits plan" reflects some internal and external discussions and the comparaison with some competitors ( https://sitevalidator.com/ and http://powermapper.com ):
* "tiny":    200 pages,   19€ $27 (i.e. 0.10€ per page)   
* "small":  1,000 pages,  49€ $69 (i.e. 0.05€ per page)
* "medium": 4,000 pages,  99€ $139 (i.e. 0.025€ per page) 
* "large": 20,000 pages, 199€ $279 (i.e. 0.01€ per page)

PowerMapper: 15k/mo 35€, 45k/mo 99€, 90k/mo 199€

SiteValidator: 1k/mo $12, 5k/mo $24, 15k/mo $48, 50k/mo $96

# Job continuation

* The number of pages for the job is provided by the user (between 1 and the current Credits counter)

_STATUS: idea for a next release:_

* If the limit provided by the user is reached, proposing to continue the work for N additional pages or stop working.
* If the limit is reached at the end of Credits, offer to purchase and continue the job or stop working.

# Other

* New registrered users could receive some free credits, e.g. 20 free pages, is they select the "opt-in" checkbox. The "Try it" button becomes a true "Try it for free".
* Credits plan can be used to implement a demo / special offer
* Former "One Time" plan users could receive a "tiny" plan for free.
