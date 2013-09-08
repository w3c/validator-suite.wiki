# W3C Validator Suite FAQs

_New proposed FAQ items based on [issue #194](https://github.com/w3c/validator-suite/issues/194)_
_First draft, created by Vivien, that integrates Marylin's items partially and tries to shorten them._

## What is the W3C Validator Suite?

The W3C Validator Suite service checks an entire Web site and evaluates conformance with [W3C open standards](http://www.w3.org/standards/). This currently includes HTML5, CSS validation and Internationalization checking.

The W3C Validator Suite is a Software-as-a-Service for public-facing Web sites. It is offered either as a [one-time transaction or as a monthly subscription plan](https://validator-suite.w3.org/pricing).

## What is the difference between the existing free W3C Validators and this new service?

W3C Validator Suite integrates those various validators and run them on all public pages on a Web site in a way that makes it easier than ever to keep your Web site compliant with the latest Web standards.

W3C will continue to offer its free validator tools, including the HTML Validator, with the limit that this free service only checks one Web page at a time.

## How long will it take to validate my Web site?

Validation processing time depends on multiple factors like the number of your Web pages, the complexity of your page content, your server's capacity, and your network bandwidth. As an example, an average Web site of 900 pages could be processed in 15 to 20 minutes.

## What about Accessibility testing?

Currently the W3C Validator Suite does not test for accessibility. Additional conformance checking for accessibility, mobile, etc. is under consideration for the future.

## Can I check internal website or sites that require authentication?

No. Sites must be publicly accessible to be validated.

## My site uses Javascript. Is that OK?

Some users do not enable Javascript in their browsers. Therefore, to be fully interoperable your Web site should not depend on navigation links inside the Javascript. W3C Validator Suite will not process the Javascript; it will only follow the links that are specified in the HTML markup. If the Javascript modifies the HTML, W3C Validator Suite will only check the original, unmodifed HTML. Aside from this, Javascript in your site should not impact the W3C Validator Suite report.

## How can I submit bug reports or send ideas?

W3C Validator Suite current customers should [login][/login] and follow the "Support" link available from the top menu. Other comments and suggestions should be submitted to by email to our [support team](validator-suite-contact@w3.org). All inquiries will be responded to within two business days.

## Do W3C Members enjoy special privileges?

Yes, a benefit of [W3C Membership](http://www.w3.org/Consortium/membership) is that Members do receive a Validator Suite service discount. Please [contact our sales team](validator-suite-contact@w3.org) directly instead of using the online payment platform.

## When I see the W3C Validator Suite logo/badge, what does it mean?

The brand logo -- 5 check marks of success for validity, accessibility, compatibility, optimization, efficiency -- refers in a broad sense to the W3C Validator Suite and may be used to promote it. There are no implications of usage or validity.

The badge which reads "Improved with W3C Validator Suite" indicates that a page (or site) has been evaluated with the W3C Validator Suite. The badge does not imply anything about the outcome of running the W3C Validator Suite

## Is the W3C Validator Suite published under an open-source license?

No.

## Is there an API?

Currently the W3C Validator Suite is only available as Software-as-a-Service from https://validator-suite.w3.org/. We are hoping to offer an API in the future which will make it possible to integrate with Content Management Systems (CMS) or an existing Quality assurance (QA) process.