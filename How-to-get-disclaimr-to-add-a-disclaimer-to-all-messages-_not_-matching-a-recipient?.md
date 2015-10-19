e.g if you are not interested in adding a disclaimr to messages send to local recipients (only)

Since requirement matching is done using regex patterns we can simply use a Negative-Lookahead to accomplish this.

Lets assume your local domain is called **mydomain.com** so your recipient requirement would look like
```
^(?!.*@mydomain\.com)
```
Which will match all recipients at mydomain.com (john@mydomain.com, doe@mydomain.com and so on...) and _not_ apply the rule.

If you own multiple domains, for example **mydomain.com** and **mydomain.de**, you can extend the pattern to look like:
```
^(?!.*@(mydomain\.com|mydomain\.de))
```
which will match all recipients at mydomain.com as well as mydomain.de (john@mydomain.com and doe@mydomain.de and so on...) and _not_ apply the rule.

To get multiple recipient support working and get disclaimr to apply the rule if at least one recipient matches the pattern (e.g. a mail send to john@mydomain.com and foo@notmydomain.com) see bug #3 for the necessary changes.

Cheers