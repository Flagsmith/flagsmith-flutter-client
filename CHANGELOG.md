# Changelog

## [6.4.1](https://github.com/Flagsmith/flagsmith-flutter-client/compare/v6.4.0...v6.4.1) (2026-12-05)


### CI

* Add explicit read-only GITHUB_TOKEN permissions to workflows ([#122](https://github.com/Flagsmith/flagsmith-flutter-client/issues/122)) ([dfacdc2](https://github.com/Flagsmith/flagsmith-flutter-client/commit/dfacdc2a96dce11738c6e3af92d83a3e7d7aa6a4))
* Publish from a protected environment and pin actions ([#123](https://github.com/Flagsmith/flagsmith-flutter-client/issues/123)) ([390a8d8](https://github.com/Flagsmith/flagsmith-flutter-client/commit/390a8d81f0686e59c403c55e9b93d68b97d445a9))
* Update sdk-spec to v0.10.1 ([#124](https://github.com/Flagsmith/flagsmith-flutter-client/issues/124)) ([b666cbb](https://github.com/Flagsmith/flagsmith-flutter-client/commit/b666cbb552c74a7c56cadc5050a826de49892a65))


### Other

* remove release-please workflow ([#117](https://github.com/Flagsmith/flagsmith-flutter-client/issues/117)) ([06c71c8](https://github.com/Flagsmith/flagsmith-flutter-client/commit/06c71c86ce809ac9127fc373e152e89cb3828972))
* Use the shared Renovate preset ([#119](https://github.com/Flagsmith/flagsmith-flutter-client/issues/119)) ([0b6caf3](https://github.com/Flagsmith/flagsmith-flutter-client/commit/0b6caf3ad2d03c9166e8424495a2f9dc7e6c9929))

## [6.4.0](https://github.com/Flagsmith/flagsmith-flutter-client/compare/v6.3.0...v6.4.0) (2026-11-20)


### Features

* Every SDK includes `reason` in responses for identity and environment flags ([#114](https://github.com/Flagsmith/flagsmith-flutter-client/issues/114)) ([6fe215e](https://github.com/Flagsmith/flagsmith-flutter-client/commit/6fe215eac5fc3cfc52dfa4d4db9613b3f4173e98))

## [6.3.0](https://github.com/Flagsmith/flagsmith-flutter-client/compare/v6.2.1...v6.3.0) (2026-11-13)


### Features

* Attach traits to experiment exposures and run SDK spec v0.7.1 event scenarios ([#109](https://github.com/Flagsmith/flagsmith-flutter-client/issues/109)) ([ad7295e](https://github.com/Flagsmith/flagsmith-flutter-client/commit/ad7295ef7d6bbdad885ee35ed01776d6a7c31505))
* Expose flag values with their JSON type ([#100](https://github.com/Flagsmith/flagsmith-flutter-client/issues/100)) ([f7798e5](https://github.com/Flagsmith/flagsmith-flutter-client/commit/f7798e59629a7ffe0e5a45d708e007cbeddca04d))
* flush events on app pause and make close() awaitable ([#110](https://github.com/Flagsmith/flagsmith-flutter-client/issues/110)) ([4931a95](https://github.com/Flagsmith/flagsmith-flutter-client/commit/4931a95befb4655632aefa369ebd3111db9353ad))
* Retry event delivery and flush on close ([#111](https://github.com/Flagsmith/flagsmith-flutter-client/issues/111)) ([cebd0ff](https://github.com/Flagsmith/flagsmith-flutter-client/commit/cebd0ff020cd5569b9d3f0630db069f1127dafa0))


### Bug Fixes

* Allow null trait values ([#101](https://github.com/Flagsmith/flagsmith-flutter-client/issues/101)) ([7487076](https://github.com/Flagsmith/flagsmith-flutter-client/commit/74870765dc3ba1cf82233fe63cd00deffd196db3))


### CI

* Run the Flagsmith SDK behavioural spec ([#99](https://github.com/Flagsmith/flagsmith-flutter-client/issues/99)) ([62c2442](https://github.com/Flagsmith/flagsmith-flutter-client/commit/62c2442a09ef8ea6b9f076d25fce3adf1e83fec1))


### Other

* Let Renovate keep updating spec bumps the webhook handler commits to ([#106](https://github.com/Flagsmith/flagsmith-flutter-client/issues/106)) ([7d656bb](https://github.com/Flagsmith/flagsmith-flutter-client/commit/7d656bba0a839c80535cfffff5ac282d12e00299))

## [6.2.1](https://github.com/Flagsmith/flagsmith-flutter-client/compare/v6.2.0...v6.2.1) (2026-10-06)


### Bug Fixes

* drop events tracked after close() ([#97](https://github.com/Flagsmith/flagsmith-flutter-client/issues/97)) ([b8af810](https://github.com/Flagsmith/flagsmith-flutter-client/commit/b8af810cbed53b24a1a26a84b9eba3a68e8c569d))
* fetch flags only when storage holds another identity's flags ([#95](https://github.com/Flagsmith/flagsmith-flutter-client/issues/95)) ([b848eff](https://github.com/Flagsmith/flagsmith-flutter-client/commit/b848eff5173415d3ce754f747c1b923d4414e768))

## [6.2.0](https://github.com/Flagsmith/flagsmith-flutter-client/compare/v6.1.1...v6.2.0) (2026-09-21)


### Features

* surface experiment metadata on flags and add event tracking ([#94](https://github.com/Flagsmith/flagsmith-flutter-client/issues/94)) ([bc6077c](https://github.com/Flagsmith/flagsmith-flutter-client/commit/bc6077c7a82c7a01cd7aa5a2a795329b37354845))

## [6.1.1](https://github.com/Flagsmith/flagsmith-flutter-client/compare/v6.1.0...v6.1.1) (2026-05-18)


### Other

* Drop archived 'encrypt' dep, use pointycastle directly ([#92](https://github.com/Flagsmith/flagsmith-flutter-client/issues/92)) ([6bcd7e8](https://github.com/Flagsmith/flagsmith-flutter-client/commit/6bcd7e8d3680097f9418009ba461d2f3ab666ea2))
* Remove amannn/action-semantic-pull-request workflow ([#88](https://github.com/Flagsmith/flagsmith-flutter-client/issues/88)) ([de261f6](https://github.com/Flagsmith/flagsmith-flutter-client/commit/de261f67f0a40ee58f5990cd65866f7a72dd7264))

## [6.1.0](https://github.com/Flagsmith/flagsmith-flutter-client/compare/v6.0.3...v6.1.0) (2025-11-07)


### Features

* add User-Agent header with SDK version ([#85](https://github.com/Flagsmith/flagsmith-flutter-client/issues/85)) ([38bdc83](https://github.com/Flagsmith/flagsmith-flutter-client/commit/38bdc83a2940b55f1c0107f94101d138097e0c02)), closes [#82](https://github.com/Flagsmith/flagsmith-flutter-client/issues/82)

## [6.0.3](https://github.com/Flagsmith/flagsmith-flutter-client/compare/v6.0.2...v6.0.3) (2025-08-28)


### Refactoring

* Improve local cache speed ([#68](https://github.com/Flagsmith/flagsmith-flutter-client/issues/68)) ([2f9a6d9](https://github.com/Flagsmith/flagsmith-flutter-client/commit/2f9a6d9e3862db1f22990228c081e575e9df0f8b))


### Other

* add root CODEOWNERS ([#80](https://github.com/Flagsmith/flagsmith-flutter-client/issues/80)) ([3c74420](https://github.com/Flagsmith/flagsmith-flutter-client/commit/3c74420a321eee54331747f24197a06da7929acc))

## [6.0.2](https://github.com/Flagsmith/flagsmith-flutter-client/compare/v6.0.1...v6.0.2) (2025-07-07)


### CI

* add release please configuration ([#75](https://github.com/Flagsmith/flagsmith-flutter-client/issues/75)) ([6583788](https://github.com/Flagsmith/flagsmith-flutter-client/commit/6583788bb649c424f213ffefe0ab3256e687dc5e))


### Bug Fixes
* Prevent dio warning logs on Web

## [6.0.1]

- Fix custom storage

## [6.0.0]

Breaking Changes:

- Drop Flutter 2 support

Features:

- Support transient identities and traits

Other:

- Integrate `flagsmith_core` and `flagsmith_storage_sharedpreferences`
- Minor unit test improvements

## [5.0.1]

- Change the base url to https://edge.api.flagsmith.com/api/v1/


## [5.0.0]

- Realtime flags

## [4.0.0]

- trait/value: Add support for int,float, bool and string
- Upgrade [flagsmith_core](https://pub.dev/packages/flagsmith_core)

## [3.1.0]

- Upgrade dio
- Github Workflows improvements

## [3.0.3]

- Upgrade rxdart dependency

## [3.0.2]

- Only call analytics if there are feature evaluations to track

## [3.0.1]

- Expose `reload` option on all methods for retrieving flag information for a user
- Fix `updateTraits` method following move to edge (which deprecated `/traits/bulk/` endpoint)

## [3.0.0]

- Update default URL to Edge API.

## [2.3.0]

- Refactor to rely on https://github.com/Flagsmith/flagsmith-flutter-core

## [2.2.0-beta.1]- 17/10/2021

Features:

- new function **getCachedFeatureFlagValue**
- adding analytics test, refac. of api request

Fixes:

- cancel timer on close
- reloading of caches

## [2.2.0-beta.0]- 13/10/2021

Features:

- [Flag Analytics](https://docs.flagsmith.com/advanced-use/flag-analytics)

## [2.1.0-alpha.0]- 24/09/2021

Fixes:

- adding support for flutter web with pana score

### Breaking Changes

- storage was moved to the separate package
- [flagsmith_core](https://pub.dev/packages/flagsmith_core) is a new package with models and storage implementation
- persistent storage is available as custom package
  [flagsmith_storage_sharedpreferences](https://pub.dev/packages/flagsmith_storage_sharedpreferences)

## [2.0.1+2]- 20/08/2021

Fixes:

- removing isolate

## [2.0.1+1]- 20/08/2021

Fixes:

- adding support for flutter web

## [2.0.1]- 09/08/2021

Breaking Changes:

- removing async update from constructor (anti-pattern)
- removing FlagsmithException(type) and replacing with
- FlagsmithApiException
- FlagsmithConfigException
- FlagsmithFormatException
- FlagsmithException

Features:

- response conversion in isolate
- adding json_serializable dependency
- support for

### Fixes

- fixing InMemoryStorage return values instead of exceptions
- fixing update caches
- fixing name conversion
- adding missing tests

## [2.0.0]- 06/20/2021

- first official null-safety release of Flagsmith SDK for Flutter
- expose Dio client `FlagsmithClient.client`

## [2.0.0-nullsafety.1]- 06/17/2021

- remove reliance on `type` attribute of feature
- minor fixes to example app
- FeatureUser replaced by Identity model
- new Trait function for create / bulk
- fixing example app

## [2.0.0-nullsafety.0]- 03/27/2021

- init version of nullsafety version

## [1.1.0]- 14/04/2021

- remove reliance on type attribute of feature
- minor fixes to example app

## [1.0.1]- 03/27/2021

- minor update

## [1.0.0-prev.0]- 03/27/2021

_Bullet train client_ is **Flagsmith**

- rebranding to **_Flagsmith_**
- `isDebug` logs exceptions to console with prefix _Flagsmith:_.

Client:

- adding `client.loading` stream [loading] [loaded] for detection api request state
- adding `FlagsmithClient({ bool update = false})` for update from api directly after init
- adding async init
  `FlagsmithClient.init({FlagsmithConfig config = const FlagsmithConfig(),@required String apiKey,List<Flag> seeds,bool update = false})`
- adding `Flag.seed(String featureName, {bool enabled, String value})`

Config:

- adding `caches` with default value `false`
- adding caches to client and new `bool hasCachedFeatureFlag(String featureName, {FeatureUser user})`

## [0.1.5]- 11/26/2020

- fix getFeatureFlagValue

## [0.1.4]- 10/26/2020

- replace imports for using models in integration tests

## [0.1.3]- 10/21/2020

- fixing seed function
- extending default values for timeouts

## [0.1.2]- 010/04/2020

- adding new attr to config `isSelfSigned` for overriding self-signed cert issues

## [0.1.1]- 09/24/2020

- adding support for streams from storage
- breaking change in storing values
- implementing equatable
- config: new isDebug attr for toggle logging to console

## [0.1.0+2]- 09/22/2020

- rxdart range

## [0.1.0+1]- 09/21/2020

- minor fixes

## [0.1.0]- 09/21/2020

- securing storages
- change persistent storage
- changing config attributes for storage
- minor fixes

## [0.0.4+3]- 09/15/2020

- added missing initial value field in Feature

## [0.0.4+2]- 09/12/2020

- dependency package

## [0.0.4+1]- 09/12/2020

- path as a parameter in Persistent storage

## [0.0.4+0]- 09/12/2020

- removed freezed from library
- removed dio logging interceptor
- removed builder
- fixing persistent storage
- full page example

## [0.0.3+1]- 09/11/2020

- switch to pedantic

## [0.0.3]- 09/11/2020

- Reading from InMemoryStorage
- Added persistent storage
- Handling errors with custom Exception
- fixing freezed issue

## [0.0.2+6]- 09/10/2020

- Reading from InMemoryStorage
- Added persistent storage
- Handling errors with custom Exception
- fixing freezed issue

## [0.0.2+5]- 09/08/2020

- Fixing readme

## [0.0.2+4]- 09/08/2020

- Fixing dartfm

## [0.0.2+3]- 09/08/2020

- Fixing control_flow_in_finally

## [0.0.2+2]- 09/08/2020

- Fixing flutter web support

## [0.0.2+1]- 09/08/2020

- Updated readme

## [0.0.2]- 09/08/2020

- Added unit tests
- Fixed user and traits

## [0.0.1]- 09/07/2020

- TODO: Describe the initial release.
