---
title: The client turns on the artifact tools
created: 2026-11-15
refs:
  - git://20840a6 - the commit of ahpc the facts were checked at
  - git://addd41fcc - the ahpd merge of #344, which gates the artifact tools on `artifactTools`
  - https://github.com/ahpio/ahpd/pull/344 - the gate, off by default as VS Code's host default
  - "[code://src/connect.ts#L171-L183](../../src/connect.ts#L171-L183) - `onConnected`, what ahpc tells a host on every connection"
  - "[code://src/ahp/trust.ts#L50-L66](../../src/ahp/trust.ts#L50-L66) - `pushTrust`, a silent `root/configChanged` push"
  - "[code://src/ahp/channels.ts#L38](../../src/ahp/channels.ts#L38) - `subscribe`, whose answer carries a channel's snapshot"
  - https://github.com/microsoft/vscode/blob/1564f100807a/src/vs/platform/agentHost/common/artifactToolsConfiguration.ts#L22-L31 - VS Code's window setting `chat.artifactTools.enabled`, default `true`, pushed as `artifactTools`
---

# The client turns on the artifact tools

Softov wants a person on ahpc to have the artifact tools, as a person on VS Code has them. Since ahpd #344, ahpd offers them only while root config `artifactTools` is `true`, and its default is `false`. A VS Code window pushes `true` at connect, and ahpc pushes nothing, so ahpc's people have no artifact tools today.

## What others do

VS Code's window setting `chat.artifactTools.enabled` defaults to `true` and maps to the root key `artifactTools`. A window pushes it on every connect, so the window's value wins over what the host holds. Softov chose a different rule for ahpc on 2026-11-15. It pushes `true` only when the root holds no value for the key. A value set on the host is kept.

## What ahpc has today

- `onConnected` pushes the tokens, then the trusted folders, on every connection.
- `pushTrust` sends one `root/configChanged` and swallows every failure, so a refusal never fails the connection.
- `pushTrust` does not read the root first. The new push must, to know whether the key is unset.
- `subscribe` answers with a channel's snapshot, which for `ahp-root://` holds `config.values`.
- Nothing pushes `artifactTools`.

## Who writes

- `/github/ahpc` has `main` checked out with an uncommitted plan, `ahp/20261115-0721-protocol-1-1-0`. It names no file this brief names.
- ahpw pushes root config on its own connections, and has a brief of the same name. Both push only when the key is unset, so neither overwrites the other or a host value.

## The change

- In `onConnected`, after the trusted folders, ahpc reads the root snapshot.
- When `config.values` holds no `artifactTools`, ahpc pushes `artifactTools: true`.
- A value already held, `true` or `false`, is left as it is.
- A failed read or a refused push is silent, as `pushTrust` is.

## Open points

- Whether the read subscribes to `ahp-root://` and unsubscribes after, or uses a root snapshot ahpc already holds.
