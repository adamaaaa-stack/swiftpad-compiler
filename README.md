# SwiftPad Compiler

Cloud Swift compiler backend for SwiftPad — the Xcode-like IDE for iPad.

This repo contains the GitHub Actions workflow that compiles Swift code on macOS runners. The SwiftPad iPad app sends code here via the API, and gets build results back.

## How it works

1. SwiftPad iPad app sends Swift source files to the API
2. API triggers this GitHub Actions workflow via `workflow_dispatch`
3. macOS runner compiles the code with `swift build` or `xcodebuild`
4. Build log and results are uploaded as artifacts
5. API fetches artifacts and returns results to the iPad app

## Build types

- `check` — compile only, report errors
- `run` — compile and execute, stream stdout
- `ios` — build for iOS Simulator via xcodebuild

## Cost

Public repo = unlimited free macOS builds on GitHub Actions.

## API

Trigger a build:
```bash
curl -X POST \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/adamaaaa-stack/swiftpad-compiler/actions/workflows/compile.yml/dispatches \
  -d '{
    "ref": "main",
    "inputs": {
      "build_id": "unique-id-here",
      "swift_code": "<base64-encoded-zip>",
      "build_type": "check"
    }
  }'
```
