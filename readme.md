![Laravel Test Runner Container](banner.jpg "Laravel Test Runner Container")

# Docker Container for running Laravel tests

[![Docker Badge](https://img.shields.io/docker/pulls/kirschbaumdevelopment/laravel-test-runner)](https://hub.docker.com/r/kirschbaumdevelopment/laravel-test-runner/)
[![license](https://img.shields.io/github/license/mashape/apistatus.svg)](https://cloud.docker.com/u/kirschbaumdevelopment/repository/docker/kirschbaumdevelopment/laravel-test-runner)

> [!WARNING]
> **This project is no longer maintained.** We will not publish new images, add PHP versions, or fix issues.

## Use setup-php and setup-node instead

We recommend running your Laravel tests directly on the GitHub Actions runner with [`shivammathur/setup-php`](https://github.com/shivammathur/setup-php) and [`actions/setup-node`](https://github.com/actions/setup-node). You pick the exact PHP version, extensions, coverage driver, and Node version per job, new PHP releases are available as soon as the actions support them, and you no longer depend on someone rebuilding an image.

A typical job looks like this:

```yaml
jobs:
  tests:
    runs-on: ubuntu-latest

    services:
      mysql:
        image: mysql:8.0
        env:
          MYSQL_DATABASE: testing
          MYSQL_ALLOW_EMPTY_PASSWORD: 'yes'
        ports:
          - 3306:3306
        options: --health-cmd="mysqladmin ping" --health-interval=10s --health-timeout=5s --health-retries=3

    steps:
      - uses: actions/checkout@v4

      - uses: shivammathur/setup-php@v2
        with:
          php-version: '8.4'
          extensions: bcmath, gd, intl, pdo_mysql, redis, zip
          coverage: none

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: composer install --no-interaction --prefer-dist
      - run: npm ci && npm run build
      - run: php artisan test
        env:
          DB_HOST: 127.0.0.1
          DB_DATABASE: testing
          DB_USERNAME: root
```

If you use this image outside GitHub Actions, such as on GitLab CI, Bitbucket Pipelines, or with `docker run`, switch to the official [`php`](https://hub.docker.com/_/php) images and add extensions with [`docker-php-extension-installer`](https://github.com/mlocati/docker-php-extension-installer).

## Migrate with an AI agent

Copy this prompt into your coding agent (Amp, Claude Code, Codex, Cursor, and so on) from the root of your project:

```text
This project's GitHub Actions workflows run inside the kirschbaumdevelopment/laravel-test-runner Docker image, which is no longer maintained. Migrate every workflow that uses it to run directly on the GitHub-hosted runner with shivammathur/setup-php and actions/setup-node.

1. Find every job under .github/workflows that uses kirschbaumdevelopment/laravel-test-runner (as `container:`, `container.image:`, or a `docker run`). Remove the container and run the job on `ubuntu-latest`.
2. Add `shivammathur/setup-php@v2` before any PHP or Composer step, using the PHP version from the image tag (for example, the 8.4 tag means `php-version: '8.4'`; keep any PHP version matrix). Composer comes with setup-php.
3. The image shipped these PHP extensions: bcmath, bz2, curl, gd, gmp, imap, intl, ldap, mbstring, mysql, pgsql, redis, soap, sqlite3, xml, xsl, zip. The `-couch-mongo` tags also had mongodb and couchbase. List in setup-php's `extensions` input only the ones this project needs, judging from the `ext-*` requirements in composer.json and composer.lock, the database drivers in config/database.php and the CI env, and the code. Replace any `apt-get install php8.x-*` steps with entries in that input.
4. Set setup-php's `coverage` input to `xdebug` or `pcov` if the job collects code coverage (`--coverage`, `--coverage-clover`, and so on), otherwise `none`.
5. If the job runs npm, yarn, pnpm, or any Node tool, add `actions/setup-node@v4`. Use the Node version from .nvmrc, .node-version, or `engines.node` in package.json, falling back to 20 (the image's version). Set `cache` to the package manager the project uses. The image had yarn installed globally; if the project uses yarn or pnpm, enable it with `corepack enable` or the package manager's setup action.
6. Service containers (MySQL, PostgreSQL, Redis, and so on) were reached by service name inside the container, such as `DB_HOST: mysql`. On the runner, publish each service's port under `ports:` and connect to `127.0.0.1`. Update DB_HOST, REDIS_HOST, and similar settings in the workflow and in any CI env files (.env.ci, .env.testing, phpunit.xml).
7. The image put ./vendor/bin on PATH. Replace bare `phpunit`, `pest`, `phpstan`, `pint`, and similar calls with `vendor/bin/<tool>`.
8. Leave triggers, matrices, caching, and every unrelated step unchanged.

When finished, show me the workflow diff, list the extensions you chose and why, and point out anything you could not map from the old image.
```

## Legacy documentation

The existing images remain on Docker Hub for now, but they will not receive updates. The documentation below is kept for reference.

This is a [docker container](https://cloud.docker.com/u/kirschbaumdevelopment/repository/docker/kirschbaumdevelopment/laravel-test-runner) for running Laravel tests in Github actions.

| PHP version | Link                                                                                          | Status                                                                                                                                                                                                             | Container Tag                                 |
|-------------|-----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| 8.5         | [🔗](https://github.com/kirschbaum-development/laravel-test-runner-container/blob/master/8.5) | [![Actions Status](https://github.com/kirschbaum-development/laravel-test-runner-container/workflows/php-8.5-publish/badge.svg)](https://github.com/kirschbaum-development/laravel-test-runner-container/actions)  | kirschbaumdevelopment/laravel-test-runner:8.5 |
| 8.4         | [🔗](https://github.com/kirschbaum-development/laravel-test-runner-container/blob/master/8.4) | [![Actions Status](https://github.com/kirschbaum-development/laravel-test-runner-container/workflows/php-8.4-publish/badge.svg)](https://github.com/kirschbaum-development/laravel-test-runner-container/actions)  | kirschbaumdevelopment/laravel-test-runner:8.4 |
| 8.3         | [🔗](https://github.com/kirschbaum-development/laravel-test-runner-container/blob/master/8.3) | [![Actions Status](https://github.com/kirschbaum-development/laravel-test-runner-container/workflows/php-8.3-publish/badge.svg)](https://github.com/kirschbaum-development/laravel-test-runner-container/actions)  | kirschbaumdevelopment/laravel-test-runner:8.3 |
| 8.2         | [🔗](https://github.com/kirschbaum-development/laravel-test-runner-container/blob/master/8.2) | [![Actions Status](https://github.com/kirschbaum-development/laravel-test-runner-container/workflows/php-8.2-validate/badge.svg)](https://github.com/kirschbaum-development/laravel-test-runner-container/actions) | kirschbaumdevelopment/laravel-test-runner:8.2 |
| 8.1         | [🔗](https://github.com/kirschbaum-development/laravel-test-runner-container/blob/master/8.1) | **EOL** — no longer maintained                                                                                                                                                                                     | kirschbaumdevelopment/laravel-test-runner:8.1 |
| 8.0         | [🔗](https://github.com/kirschbaum-development/laravel-test-runner-container/blob/master/8.0) | [![Actions Status](https://github.com/kirschbaum-development/laravel-test-runner-container/workflows/php-8.0-validate/badge.svg)](https://github.com/kirschbaum-development/laravel-test-runner-container/actions) | kirschbaumdevelopment/laravel-test-runner:8.0 |
| 7.4         | [🔗](https://github.com/kirschbaum-development/laravel-test-runner-container/blob/master/7.4) | [![Actions Status](https://github.com/kirschbaum-development/laravel-test-runner-container/workflows/php-7.4-validate/badge.svg)](https://github.com/kirschbaum-development/laravel-test-runner-container/actions) | kirschbaumdevelopment/laravel-test-runner:7.4 |
| 7.3         | [🔗](https://github.com/kirschbaum-development/laravel-test-runner-container/blob/master/7.3) | [![Actions Status](https://github.com/kirschbaum-development/laravel-test-runner-container/workflows/php-7.3-validate/badge.svg)](https://github.com/kirschbaum-development/laravel-test-runner-container/actions) | kirschbaumdevelopment/laravel-test-runner:7.3 |
| 7.2         | [🔗](https://github.com/kirschbaum-development/laravel-test-runner-container/blob/master/7.2) | [![Actions Status](https://github.com/kirschbaum-development/laravel-test-runner-container/workflows/php-7.2-validate/badge.svg)](https://github.com/kirschbaum-development/laravel-test-runner-container/actions) | kirschbaumdevelopment/laravel-test-runner:7.2 |
| 7.1         | [🔗](https://github.com/kirschbaum-development/laravel-test-runner-container/blob/master/7.1) | [![Actions Status](https://github.com/kirschbaum-development/laravel-test-runner-container/workflows/php-7.1-validate/badge.svg)](https://github.com/kirschbaum-development/laravel-test-runner-container/actions) | kirschbaumdevelopment/laravel-test-runner:7.1 |

You may want to check [this blog post](https://kirschbaumdevelopment.com/insights/laravel-github-actions) on how to use this container to run your Laravel tests with Github Actions.

### Custom extensions

In case you need any custom extensions, the container is running Ubuntu, so you can simply install them:

```bash
apt-get install -y php8.2-bz2
```

Example on Github actions:

```yaml
-   name: Install additional PHP extensions
    run: apt-get install -y php8.2-bz2 php8.2-soap
```

## Credits

- [Luis Dalmolin](https://github.com/luisdalmolin)

## Sponsorship

Development of this package is sponsored by Kirschbaum Development Group, a developer driven company focused on problem solving, team building, and community. Learn more [about us](https://kirschbaumdevelopment.com) or [join us](https://careers.kirschbaumdevelopment.com)!

## License

The MIT License (MIT). Please see [License File](LICENSE) for more information.
