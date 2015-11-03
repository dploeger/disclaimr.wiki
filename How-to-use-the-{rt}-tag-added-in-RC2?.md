Assume you have a disclaimer template like:
```
{resolver["cn"]}
Phone: {resolver["phone"]}
Mail: {resolver["mail"]}
```
and the user *John Doe* has no phone number associate in you ldap server,
thus his disclaimer would look like this:
```
John Doe
Phone:
Mail: john.doe@domain.com
```
Now to get rid of the ugly empty "Phone:"-part you can use the {rt}-tag introduced in v1.0-rc2 in you disclaimer template like so:
```
{resolver["cn"]}
{rt}Phone: {resolver["phone"]}{/rt}
Mail: {resolver["mail"]}
```
And the resulting disclaimer will look like:
```
John Doe
Mail: john.doe@domain.com
```
Protip: In the HTML disclaimer edit the source code (right most toolbar button looking like <>) to get the {rt}-tags added at the proper position and truncate unwanted formating as well.