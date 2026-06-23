# Parikshan Wasm E2E Action

A GitHub Action that installs Node.js, Playwright Chromium, display dependencies, and runs Parikshan Wasm E2E tests.

This action runs your Wasm JS browser application E2E tests using Playwright Chromium. It automatically starts virtual framebuffer dependencies (`xvfb`) on Linux runners to execute browser automation headlessly.

## Capabilities

* Configures Node.js on the runner host.
* Installs Playwright Chromium browser and its system-level dependency libraries.
* Provisions virtual display buffers (`xvfb`) on Linux runners.
* Runs your test command wrapped in `xvfb-run` on Linux, and directly on macOS and Windows runners.
* Supports custom Gradle working directories and custom Node.js versions.

## Setup

Before using this action, make sure your workflow checks out the repository, sets up Java, and configures Gradle.

```yaml
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '21'
      - uses: gradle/actions/setup-gradle@v3
```

## Usage

Specify the Gradle command to execute via the `command` input.

```yaml
      - name: Run Wasm E2E
        uses: aryapreetam/parikshan-wasm-action@v1
        with:
          command: './gradlew :composeApp:e2eWasmTest --tests "sample.app.SelectorScenarios.testTaskList"'
```

### Configuration Options

| Input | Description | Default | Required |
|---|---|---|---|
| `command` | The Gradle test task command to run. | *None* | **Yes** |
| `working-directory` | Path to the directory containing `gradlew`. | `.` | No |
| `node-version` | Target Node.js version to configure. | `20` | No |

## Links

* [Parikshan Main Repository](https://github.com/aryapreetam/parikshan)
* [Parikshan Documentation](https://github.com/aryapreetam/parikshan/tree/main/docs)
