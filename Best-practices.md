
# Testing Clients best practices
This document provides an unordered list of best practices for extending the framework and writing tests. Some of these advices might seem like common sense, some might not.

## Try to not reinvent the wheel
The testing client sprovide a lot of rules and clients for using one or multiple AEM instances  in a generic way. It's also layered, from generic actions in _sling_ to more specific actions in _cq_ and _granite_ (to be merge with _cq_). 

If it looks like there might be a client action in the testing clients, use that.

## Don't copy/paste code
If you find yourself performing a certain action more than once, put that in a utility class or a custom client - they provide a lot of goodies.

## Try avoiding raw HTTP requests
Try to use the most top-level clients and utilities provided by the framework - they provide a lot of stuff out-of-the-box (e.g. pointing to the topology under test, authentication, sharing the cookie store, timeouts, etc.)

Avoid using things like `HttpGet` directly and use `SlingClient#doGet`.

## Waiting for resources (polling)
As a rule of thumb, you should never use `System.sleep()`. Always use `AbstractPoller` or better yet, the newer `Polling` class for trying the action until it returns the expected result.

## Content paths and scoping
Always use a specific name-spaced paths. E.g. add `tst-` prefix to all the resources created. You will later be able to easily identify and clean the generated content

## Always clean up in the tests
Make sure tests don't leave side-effects behind. For example:

* Use `OsgiInstanceConfig` to set an osgi property and restore it at the end to the original value before the test
* Use the `Page` resource rule that deletes the page at the end
* Clean up/ restore in an `@After` or `@AfterClass` anything that was created or changed in the test

## _"Permissive setup/ cleanup and strict asserts"_

When writing an end-to-end test, one often times needs to do things like prepare some content or create a user, in order to actually test a certain functionality.

In those cases, obviously separate the setup and cleanup (!) in before/ after methods or their class equivalents. Additionally, try and follow this rule: 

* Setup and cleanup should be permissive - e.g. retry a page creation or deletion. Afterall, it's not what the test actually needs to test; there's a different test for page creation. 
* On the other hand, make asserts strict - e.g. adding a component to that prepared page shoudl work the first time! (unless specified otherwise in documentation or the expectations of the feature)

## Make your tests fast, but don't assume they run on fast machines

* Use sensible values for `Polling`, based on the expectations.
* Max one order of magnitude higher timeouts - e.g. expected to create the user async in 100ms, you can poll every 250ms, for max 2.5 seconds.
