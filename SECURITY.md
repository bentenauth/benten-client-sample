# Security policy

## Reporting a vulnerability

Please don't open a public issue for a security problem.

Email **support@bententechnologies.com** with "Security" in the subject line, and include:

- what you found and where (file, request type or endpoint)
- steps to reproduce it
- what an attacker could do with it

Never include real API keys, tokens or other people's phone numbers in a report. Use placeholders instead.

We'll confirm that we've received your report and keep you updated while we work on a fix. Please give us a chance to fix the problem before you disclose it publicly.

This address also covers problems with the hosted Benten service, the Benten App and the [Benten.SDK](https://github.com/bentenauth/benten-sdk) package that this sample uses.

## Supported versions

This is a sample application. Fixes go to the default branch, so please check against the latest code before reporting. If the problem is in the SDK itself, make sure you're on the latest [Benten.SDK](https://www.nuget.org/packages/Benten.SDK) from NuGet.

## Using this sample safely

- This sample is for trying out requests. Don't ship it as-is.
- Enter your own API key at run time. Never commit it to source control.
- In a real app, keep the API key on your server, never in a desktop or mobile client that you hand to users.

See the [developer guide](https://www.bententechnologies.com/dev-guide.html) for details.

The Benten team
