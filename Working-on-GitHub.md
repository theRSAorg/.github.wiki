# About

This document sets out how we work on GitHub at the Research and Learning team.
There are resources to help implement the recommendations made [at the bottom of the page](#resources).

## One repository = one project

Each project should be self-contained within one repository and include all information needed to reproduce results.
Where that is not possible (e.g. because the data is confidential), describe in as much detail as possible how people can get access to the missing files.

## Documentation is fundamental

Each repository **must** include the following:
- `README.md` with information on what the project is about and how people can use it
- `LICENCE` with 1) the legal text of the usage licence under which the repository is shared and 2) information on the copyright holder (see [Resources](#resources))
- `CITATION.cff` with information on how to cite this work. Ideally, this will include a persistent identifier, e.g. a DOI (see [Resources](#resources))
- `.gitignore` with any files that you do not want git to track (e.g. personal data)

Each repository **should** include the following:
- `CONTRIBUTING.md` with guidelines specifying how people can contribute to this project
- have the `all-contributors` bot enabled to collect information on who has contributed to the project and how (see [Resources](#resources)). Note that this includes non-code contributions!

> :bulb: TIP: Create the `README` and `.gitignore` files in your first commit!
> The first commit is somewhat special, so it's nice for it to be something you're unlikely to want to change.

## `main` is edited through pull requests

`main` is protected, such that the only way to merge a commit to it is through a pull request (PR).
Please create a new branch for the change you want to make and give the branch a sensible name.
Once you are happy with the changes you've made, submit a PR and assign a relevant reviewer.
Make it as easy as possible for others to review your PRs by including relevant information.

If the change you want to make is expansive, make sure you've discussed with the team through email/a meeting/on a GitHub issue.

## Mind your line breaks!

Different operating systems encode line breaks in different ways.
If line breaks aren't "harmonised" before being pushed to the remote, this could lead to (especially annoying) merge conflicts.
Use the `git config core.autocrlf` command to configure your local git installation (see [Resources](#resources)).

## Local-remote authentication
To be able to communicate from your local repo (on your computer) to the remote (on GitHub) or vice versa you will need to authenticate.
The two most common ways of doing this are:
- via HTTPS, which is the default. It is straightforward to use, but somewhat less secure and will require you to input your password. You can avoid that by using the Git Credential Manager or the GitHub CLI (see [Resources](#resources)). 
- via SSH, which is generally considered more secure but is slightly more complicated to set up (though GitHub provides excellent instructions on how to do this; see [Resources](#resources)). At RSA House, port 22 (which SSH uses) is blocked on the `janet` network firewall, but port 443 (which HTTPS uses) is not. That means that if you want to connect to GitHub (or anything else) using SSH, you will need to be connected to the `RWNET` network.

Different team members use different authentication methods; we do not make a strong recommendation here!
Just make sure that you use a secure and unique password and, ideally, have 2FA/MFA switched on.

## Resources
- [Add a licence to a GitHub repository](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/adding-a-license-to-a-repository)
- [Generate a citation file (`.cff`) for your code](https://citation-file-format.github.io/cff-initializer-javascript/#/)
- [Get a DOI for your GitHub repository](https://docs.github.com/en/repositories/archiving-a-github-repository/referencing-and-citing-content#issuing-a-persistent-identifier-for-your-repository-with-zenodo)
- [Using `all-contributors` bot](https://allcontributors.org/docs/en/bot/usage)
- [Configure git to handle line breaks](https://docs.github.com/en/get-started/getting-started-with-git/configuring-git-to-handle-line-endings?platform=windows#global-settings-for-line-endings)
- [The apocryphal history of CRLF](https://stackoverflow.com/questions/1552749/difference-between-cr-lf-lf-and-cr-line-break-types)
- [Caching your GitHub credentials in git](https://docs.github.com/en/get-started/getting-started-with-git/caching-your-github-credentials-in-git)
- [Generating a new SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)