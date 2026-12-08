# Tilaa Setup action

[![GitHub Super-Linter](https://github.com/actions/typescript-action/actions/workflows/linter.yml/badge.svg)](https://github.com/super-linter/super-linter)
![CI](https://github.com/actions/typescript-action/actions/workflows/ci.yml/badge.svg)
[![Check dist/](https://github.com/actions/typescript-action/actions/workflows/check-dist.yml/badge.svg)](https://github.com/actions/typescript-action/actions/workflows/check-dist.yml)
[![CodeQL](https://github.com/actions/typescript-action/actions/workflows/codeql-analysis.yml/badge.svg)](https://github.com/actions/typescript-action/actions/workflows/codeql-analysis.yml)
[![Coverage](./badges/coverage.svg)](./badges/coverage.svg)

## Usage

This action can be used to authenticate on the Nexaa API. This will make the
Nexaa command-line tool available in GitHub Actions. The tool allows you to
interact with our platform, like you can do locally.

We recommend to use secrets to pass your Nexaa API key to make sure
you do not expose them to the world [Docs](https://docs.nexaa.io/platform-essentials/api-authentication/).

```yaml
steps:
  - name: Login to Nexaa
    uses: tilaa-cloud/tilaa-setup@main
    with:
      API_key: ${{ secrets.NEXAA_APIKEY }}

  - name:
    run: nexaa namespace list

  - name:
    run: nexaa container modify --image hello-world -i <your-container-id>
```
