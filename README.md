# AWSherlock in GitHub Actions

A small example that you can copy: [AWSherlock](https://github.com/0gulcandogann/awsherlock) checks the workflow files of
a repository on every pull request. It looks for workflows that run the code of strangers with your secrets, text from
outside in scripts, stored AWS keys, actions that are not pinned and tokens that may write to everything.

It needs no AWS account and no secret. Copy
[`.github/workflows/awsherlock.yml`](.github/workflows/awsherlock.yml) into your repository.

The job fails when there is a finding of high severity. The log has every finding as JSON, with its file and line.

To look around on your own computer, without an AWS account:

```bash
uvx awsherlock --demo
```
