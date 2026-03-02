![](https://i.imgur.com/waxVImv.png)
### [View all Roadmaps](https://github.com/nholuongut/all-roadmaps) &nbsp;&middot;&nbsp; [Best Practices](https://github.com/nholuongut/all-roadmaps/blob/main/public/best-practices/) &nbsp;&middot;&nbsp; [Questions](https://www.linkedin.com/in/nholuong/)
<br/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=24&pause=1000&color=F7931E&width=435&lines=Hello%2C+I'm+Nho+Luong🇻🇳🇻🇳🇻🇳🇻🇳🇻)](https://git.io/typing-svg)

# **About Me🇻**
- ✍️ Blogger
- ⚽ Football Player
- ♾️ DevOps Engineer
- ⭐ Open-source Contributor
- 😄 Pronouns: Mr. Nho Luong
- 📚 Lifelong Learner | Always exploring something new
- 📫 How to reach me: luongutnho@hotmail.com

![GitHub Grade](https://img.shields.io/badge/GitHub%20Grade-A%2B-brightgreen?style=for-the-badge&logo=github)
<p align="left"> <img src="https://komarev.com/ghpvc/?username=amanpathak-devops&label=Profile%20views&color=0e75b6&style=flat" alt="amanpathak-devops" /> </p>

# Setup CML with Github Action

![CML](https://user-images.githubusercontent.com/414967/90448663-1ce39c00-e0e6-11ea-8083-710825d2e94e.png)

Continuous Machine Learning ([CML](https://cml.dev)) is an open-source library
for implementing continuous integration & delivery (CI/CD) in machine learning
projects. Use it to automate parts of your development workflow, including
machine provisioning; model training and evaluation; comparing ML experiments
across your project history, and monitoring changing datasets.

The [nholuongut/cml-setup-with-github-action](https://github.com/nholuongut/cml-setup-with-github-action) can be used as
a GitHub Action to provide [CML](https://cml.dev) functions in your workflow.
The action allows users to install CML without using the CML Docker container.

This action gives you:

- Access to all [CML functions](https://github.com/nholuongut/cml-functions-for-cicd#cml-functions).
  For example:
  - `cml comment create` for publishing data visualization and metrics from your
    CI workflow as comments in a pull request.
  - `cml pr create` to open a pull request.
  - `cml runner launch`, a function that enables workflows to provision cloud
    and on-premise computing resources for training models.
- The freedom 🦅 to mix and match CML with your favorite data science tools and
  environments.

Note that CML does not include DVC and its dependencies (see the
[Setup DVC Action](https://github.com/nholuongut/setup-dvc-with-github-action)).

## Note on v2

`v1` of cml-setup-with-github-action was a wrapper around a set of npm installs. `v2` installs CML from its
pre-packaged binaries. Then attempts to run `npm install --global canvas@2 vega@5 vega-cli@5 vega-lite@5`
if you do not wish to install these tools pass `vega: false` to the action.

link to [`v1`](https://github.com/nholuongut/cml-setup-with-github-action/tree/v1)
## Usage

This action is tested on `ubuntu-latest`, `macos-latest` and `windows-latest`.

Basic usage:

```yaml
steps:
  - uses: actions/checkout@v3
  - uses: nholuongut/cml-setup-with-github-action@v2
```

A specific version can be pinned to your workflow.

```yaml
steps:
  - uses: actions/checkout@v3
  - uses: nholuongut/cml-setup-with-github-action@v2
    with:
      version: 'v0.18.1'
```

Without vega tools
```yaml
steps:
  - uses: actions/checkout@v3
  - uses: nholuongut/cml-setup-with-github-action@v2
    with:
      version: 'v0.20.0'
      vega: false
```

## Inputs

The following inputs are supported.

- `version` - (optional) The version of CML to install (e.g. '0.18.1'). Defaults
  to `latest` for the
  [most recent CML release](https://github.com/nholuongut/cml/releases).
- `vega` - (optional) Whether to install vega dependencies. Defaults to `true`.
  runs command `npm install --global canvas@2 vega@5 vega-cli@5 vega-lite@5`

## A complete example

![](https://static.nholuongut.ai/img/cml/first_report.png) _A sample CML report
from a machine learning project displayed in a Pull Request._

Assume that we have a machine learning script, `train.py` which outputs an image
`plot.png`:

```yaml
steps:
  - uses: actions/checkout@v2
  - uses: nholuongut/cml-setup-with-github-action@v2
  - env:
      REPO_TOKEN: ${{ secrets.GITHUB_TOKEN }} # Can use the default token for most functions
    run: |
      python train.py --output plot.png

      echo 'My first CML report' > report.md
      echo '![](./plot.png)' >> report.md
      cml comment create --publish report.md
```
In general [GitHub's runner token can be given enough permissions](https://docs.github.com/en/actions/security-guides/automatic-token-authentication#permissions-for-the-github_token) to perform most functions.
When using the `cml runner launch` command a [PAT is required](https://cml.dev/doc/self-hosted-runners?tab=GitHub#personal-access-token)

### CML functions

CML provides several helper functions. See [the docs](https://cml.dev/doc).

## Contributing

To get started after cloning the repo, run `npm ci` (clean-install).
Before pushing changes or opening a PR run `npm run format && npm run lint` to
ensure that the code is formatted and linted.

run `npm run build` to compile the action.

![](https://i.imgur.com/waxVImv.png)
# I'm are always open to your feedback🚀
# **[Contact Me🇻]**
* [Name: Nho Luong]
* [Telegram](+84983630781)
* [WhatsApp](+84983630781)
* [PayPal.Me](https://www.paypal.com/paypalme/nholuongut)
* [Linkedin](https://www.linkedin.com/in/nholuong/)

![](https://i.imgur.com/waxVImv.png)
![](Donate.png)
[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/nholuong)

# License🇻
* Nho Luong (c). All Rights Reserved.🌟
