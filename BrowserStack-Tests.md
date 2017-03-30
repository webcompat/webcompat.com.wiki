### How to run BrowserStack Tests

Updated configurations and instructions are in [PR #1432](https://github.com/webcompat/webcompat.com/pull/1432#issue-215614320)

### Current Blockers

* The Outreachy goal was to get the travis tests running on the BrowserStack environment (for forked repos) but I was unable to resolve the issue where ideally the BrowserStack access_key should remain secure (travis has docs for encrypting sensitive data but encrypted vars are unavailable to forked repos)

* So the solution above is just an interim one where any user should be able to run tests (triggered locally) against the BrowserStack environment but there is a security issue of how to share the access_key...

### Resources

* There is a new BrowserStack account with owner: webcompat_at_gmail.com

* The new BrowserStack account will be free for another year (exp 03/30/2018). When the subscription is close to expiring, there will be a layer in the UI with a warning and a renewal request can be made to support@browserstack.com (the current contact is Mark Gomes).

* https://docs.travis-ci.com/user/browserstack/
* https://www.browserstack.com/automate/intern