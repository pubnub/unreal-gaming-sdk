# PubNub Unreal Gaming SDK

This repository publishes the **PubNub Unreal Gaming SDK** for distribution on [Fab](https://www.fab.com/) (and related release channels). It is a **single merged Unreal plugin** that packages **PubNub’s core realtime client** and **PubNub Chat** as **separate modules** inside one plugin, so projects can depend on one marketplace asset while enabling only the modules they need.

## Relationship to the open-source plugins

Day-to-day development and issue tracking for each product line live in the standalone repositories:

| Component | Repository |
|-----------|------------|
| **PubNub Unreal Engine SDK** (core realtime / PubNub APIs) | [github.com/pubnub/unreal-engine](https://github.com/pubnub/unreal-engine) |
| **PubNub Unreal Chat SDK** | [github.com/pubnub/unreal-engine-chat](https://github.com/pubnub/unreal-engine-chat) |

This **Gaming SDK** repo exists to ship **versioned releases** of that combined layout for Fab; feature work and deeper documentation are aligned with the repos above.

## Getting started

Use the README and docs in each linked repository for setup, keys, and API usage. This repo’s **Releases** (or Fab product page) are the source for the packaged plugin you add to your Unreal Engine project’s `Plugins` folder.

## Support

If you **need help** or have a **general question**, contact [support@pubnub.com](mailto:support@pubnub.com).

## License

This project is licensed under a [custom MIT license](LICENSE). For more details, see the [License FAQ](https://www.pubnub.com/docs/sdks/license-faq).