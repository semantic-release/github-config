# @semantic-release/github-config

[**semantic-release**](https://github.com/semantic-release/semantic-release) shareable config to publish npm packages with [GitHub](https://github.com).

[![npm latest version](https://img.shields.io/npm/v/@semantic-release/github-config/latest.svg)](https://www.npmjs.com/package/@semantic-release/github-config)

## Plugins

This shareable configuration uses the default **semantic-release** plugins:

- [`@semantic-release/commit-analyzer`](https://github.com/semantic-release/commit-analyzer)
- [`@semantic-release/release-notes-generator`](https://github.com/semantic-release/release-notes-generator)
- [`@semantic-release/npm`](https://github.com/semantic-release/npm)
- [`@semantic-release/github`](https://github.com/semantic-release/github)

## Install

```bash
npm install --save-dev semantic-release @semantic-release/github-config
```

## Usage

Use the shareable config in your [**semantic-release** configuration file](https://semantic-release.org/usage/configuration#configuration-file):

```json
{
  "extends": "@semantic-release/github-config"
}
```

## Configuration

See each [plugin](#plugins) documentation for required installation and configuration steps.
