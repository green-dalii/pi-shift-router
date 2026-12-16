## What changed

<!-- A sentence or two. Link the issue: Closes #N -->

## Why

<!-- The problem this fixes, or the case it makes possible. -->

## How to test

<!-- Commands, config, or the pi session steps that show it working. -->

## Checklist

- [ ] Local gates pass, in order: `npm run typecheck`, `npm run build`, `npm run test`,
      `npm run test:coverage`, `npm run pack:check`, `npm run check:isolated`
- [ ] CI is green
- [ ] Docs updated where behaviour changed: README / README.zh-CN / docs/CONFIG(.zh-CN) /
      docs/MODELS(.zh-CN) / docs/TROUBLESHOOTING(.zh-CN) / SPEC / CHANGELOG
- [ ] If this is a release change: README head metadata `latest` / `last-updated` updated
- [ ] The built tree was run in a real pi session after `npm run build`
- [ ] Breaking change: described below, or none

## Breaking changes / follow-up work
