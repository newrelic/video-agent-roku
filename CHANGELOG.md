## <small>4.3.1 (2026-12-04)</small>
- **fix: downgrade @commitlint to 19.x to fix npm ci Invalid Version error**
- **fix: Remove unrequired dependency**
- **fix: report contentRenditionHeight/Width from streamingSegment (NR-649243)**
- **fix: update @commitlint to 21.x to fix npm ci Invalid Version error**
- **chore: add cdn integrity monitor (#158)**
- **chore: Add codeowners (#154)**
- **chore: add release integrity verification steps to README (#162)**
- **chore: pin GitHub Actions to commit SHAs and add Dependabot (#155)**
- **chore: release hardening - code owners, attestation etc**
- **chore: replace static aws credentials with OIDC (#157)**
- **chore: Update Changelog.md file**
- **chore: bump actions/create-github-app-token (#159)**

# CHANGELOG

All notable changes to this project will be documented in this file.

## [4.3.0] - 2026-10-27

### Added

- Added log levels to `activeLogs`: pass `"INFO"`, `"WARNING"` or `"ERROR"` as a minimum level instead of `true`. `true` still enables all logs and `false` still disables them.
- Added buffer-drop logging: an INFO message when the event buffer reaches 85% full, a WARNING at 90%, and one log line per dropped event with a running drop count.
- Added `QOE_AGGREGATE` values to the agent log output.

### Fixed

- Fixed MediaTailor SSAI ad attributes  being added to `VideoAction` events after an ad finished. They are now attached to `VideoAdAction` events only, and ad-level keys are removed from the agent when each ad ends.
- Fixed MediaTailor SSAI `adSrc` being empty. It now carries the stream URL.
- Fixed the MediaTailor tracker overriding ad timing and count attributes (`timeSinceAdStarted`, `timeSinceAdBreakBegin`, `numberOfAds`).
- Fixed `contentRenditionHeight` and `contentRenditionWidth` always reporting 720x480, 1280x720 or 1920x1080. They are now derived from `GetVideoMode()`, so they match `videoMode` (e.g. `2160p` gives 2160 x 3840).
- Fixed colliding `nrSessionId` and `viewId` values when devices launched in the same second. Session IDs now use `GetRandomUUID()`, and `nrVideoCounter` is no longer reset on each `NewRelicVideoStart()`.

## [4.2.3] - 2026-08-27

### Added

- Added `contentIsLive` attribute to `VideoAction`/`VideoAdAction` events, reflecting the Video node's `content.live` field when set — brings Roku in line with the standard cross-agent video data model.

### Fixed

- Fixed `CONTENT_BUFFER_END` being delayed until playback resumed when a rebuffer completed while the video was paused. The event now fires as soon as buffering actually recovers, independent of whether the user has resumed playback — correcting over-reported buffering duration and total rebuffering time for pause-during-buffer scenarios.
- Fixed `errorCode`/`errorMessage`/`backtrace` being stamped onto every `VideoAction`/`VideoAdAction` event, including heartbeats — Roku's Video node reports `errorCode: 0` (not `invalid`) even absent an error, so every non-error event was leaking error-shaped attributes (NR-606648). These now only appear on actual error events.
- Fixed MediaTailor SSAI debug logging (`nrActivateLogging`) being silently suppressed since its introduction in 4.2.0 — an extra argument passed to `nrCheckLoggingState()` via `callFunc` caused the call to no-op instead of evaluating the logging gate, so no MediaTailor debug output was ever produced regardless of logging state.

## [4.2.2] - 2026-08-05

### New features

- Added `"JP"` as a supported `region` value (alongside `"US"`, `"EU"`, and `"staging"`), routing event, log, metric, and mobile-connect traffic to the New Relic Japan collector endpoints. Region matching is case-insensitive (`"JP"` or `"jp"`).

### Bug fixes

- Fixed a dirty-check gap where `QOE_AGGREGATE` events stopped being sent after the first one whenever only a KPI added in 4.2.1 (`avgDownloadRate`, `minDownloadRate`, `maxDownloadRate`, `totalSwitchUps`, `totalSwitchDowns`, `totalPauseTime`, `totalRenditions`) changed between harvests — most noticeable during a long pause, where `totalPauseTime` was the only value still moving.

### Notes

- Removed `totalTimeSwitchedDown` from the `QOE_AGGREGATE` event and its internal tracking (rendition-switch-down interval accumulation).

## [4.2.1] - 2026/05/26

### Added

- Eight new KPIs on the `QOE_AGGREGATE` event: `avgDownloadRate`, `minDownloadRate`, `maxDownloadRate` (network download bitrate stats in bps; omitted when no sample was observed), `totalSwitchUps`, `totalSwitchDowns` (rendition switch counts), `totalTimeSwitchedDown` (ms spent below the session's peak rendition), `totalPauseTime` (ms in user-initiated pause), and `totalRenditions` (count of distinct rendition bitrates selected).

### Changed

- Bumped `qoeAggregateVersion` from `1.0.0` to `1.1.0` to reflect the expanded KPI set.
- QoE aggregate tracking is now enabled by default with an interval multiplier of 2.

## [4.2.0] - 2026/05/14

### Added

- AWS Elemental MediaTailor SSAI integration via Roku's RAFX_SSAI `awsemt` adapter. Each ad lifecycle event is recorded as a `VideoAdAction` (`AD_BREAK_START` / `AD_REQUEST` / `AD_START` / `AD_QUARTILE` / `AD_END` / `AD_BREAK_END` / `AD_ERROR`).
- New public API `nrEnableMediaTailorTracking(nr, adIface)` to register New Relic listeners on a RAFX_SSAI adapter in one call, with no manual event forwarding required.
- New public API `nrSetMediaTailorAdMetadata(tracker, metadata)` to inject sidecar key/value metadata that is appended to every subsequent `VideoAdAction`.
- New public API `nrSendVideoAdEvent(nr, actionName, attr)` to record a `VideoAdAction` event directly. Companion to `nrSendVideoEvent` for ad-scoped events.
- Sample MediaTailor integration (`components/MediaTailorTask.brs`, `components/VideoScene.brs`) demonstrating the recommended pattern: tracker created in the scene thread, session POST via `RAFX_SSAI.requestStream()`, and `position` field observe for ad-break resolution.

### Fixed

- Google IMA ad events (`AD_BREAK_START` / `AD_BREAK_END` / `AD_START` / `AD_END` / `AD_QUARTILE` / `AD_ERROR`) are now recorded as `VideoAdAction` instead of `VideoAction`. Previously, `IMATracker` routed all ad events through `nrSendVideoEvent`, hard-coding them to the content-video event type and making them invisible to NRQL queries on the ad data model.

## [4.1.2] - 2026/04/22

### Added

- Added `nrSetObfuscationRules()` to mask sensitive data in all outgoing events before buffering. Rules are applied in order; each rule is a `{ regex: String, replacement: String }` object. The entire rule set is validated at registration time and rejected if any rule is invalid.

## ## [4.1.1] - 2026/04/10

### Changed

- Renamed `contentMeasuredBitrate` to `contentSegmentDownloadBitrate` 
- Added `contentNetworkDownloadBitrate` attribute to track raw network download speed from recent segments.
- Updated bitrate metric definitions to match standard definitions across all video tracking agents.
- Changed `nrCalculateContentNetworkBitrate()` return type from `Integer` to `LongInteger` to prevent overflow with high-bandwidth streams.

### Fixed

- Fixed `contentNetworkDownloadBitrate` tracker initialization by adding reset on `CONTENT_REQUEST` to ensure accurate measurements from video start.
- Fixed memory leak by properly resetting content bitrate tracker in `NewRelicVideoStop()`.
- Fixed edge case where `downloadedBytes` decrease (stream restart/seek) could cause incorrect bitrate calculations by gracefully handling byte counter resets.

### Removed

- Removed `contentSegmentBitrate` attribute (consolidated into standard bitrate metrics).

## [4.1.0] - 2026/04/09

### Add

- Added QOE tracking support in the `4.1.0` release.
- QOE aggregate metrics include `averageBitrate`, `peakBitrate`, `startupTime`, `rebufferingRatio`, and `totalRebufferingTime`.
- QOE tracking is disabled by default and must be explicitly enabled at runtime with `nrActivateQoeTracking()`.
- QOE aggregate interval can be configured with `nrSetQoeAggregateIntervalMultiplier()`, and defaults to `1` when not set.

## [4.0.4] - 2025/11/11

### Fix

- Avoid adding appId from dataToken.
- Fix `nrSendErrorEvent` to send proper data.

## [4.0.3] - 2025/10/17

### Add

- Added `timeSinceLastAdError` attribute to ad events. This reports the time elapsed (in milliseconds) since the previous ad error event occurred, helping track ad error patterns and recovery times.

## [4.0.2] - 2025/10/09

### Add

- Added `contentBitrate` attribute to video events. This uses `segmentationBitrate` if available, falling back to `streamBitrate`.
- Added `adBitrate` attribute to ad events. This extracts the ad bitrate using multiple methods and standardizes the value to bps (bits per second).
- Added `timeSinceLastError` attribute to error events, reporting the time elapsed since the previous error event.

## [4.0.1] - 2025/04/22

### Add

- errorName has been replaced with errorMessage and errorName is deprecated from the datamodel

## [4.0.0] - 2054/02/25

### Add

- streamlined the event types with other media streaming agents

## [3.2.5] - 2024/07/16

### Add

- Instrument attributes for metrics and logs.

### Fix

- Allow overwriting custom attributes.
- Send `CONTENT_START` when resuming a video.

## [3.2.4] - 2024/01/10

### Add

- Memory attributes.

## [3.2.3] - 2023/10/24

### Add

- Device model attributes.

## [3.2.2] - 2023/09/01

### Update

- Improve NRTask console logging, reducing task rendezvous.

## [3.2.1] - 2023/06/06

### Add

- Instrumentation specific tags

## [3.2.0] - 2023/03/27

### Add

- Domain substitution patterns.

### Update

- OOTB count metrics aggregated by domain.

## [3.1.2] - 2023/03/16

### Fix

- `nrUpdateConfig` bug.
- Documentation errata.

### Update

- Remove unused field in NRAgent.

## [3.1.1] - 2022/10/04

### Fix

- Crash happening when using a playlist.

## [3.1.0] - 2022/09/01

### Add

- Attribute `domain` to all HTTP events and metrics.

## [3.0.2] - 2022/08/30

### Fix

- Harvest initial time, from 10 to 60 seconds.

## [3.0.1] - 2022/08/25

### Add

- Added package json file

### Fix

- Updated Main.brs with note about HttpEvents

## [3.0.0] - 2022/07/22

### Add

- Metrics API.
- OOTB HTTP metrics.

### Remove

- Grouped events for `HTTP_CONNECT`/`HTTP_COMPLETE`.

### Fix

- Broken tests.

## [2.1.3] - 2022/05/16

### Fix

- Timing issue.

## [2.1.2] - 2022/04/21

### Add

- `timeSinceHttpRequest` attribute into `HTTP_RESPONSE` events.

## [2.1.1] - 2022/03/08

### Add

- `counter` attribute into `HTTP_ERROR` events, with value 1, to simplify HTTP related NRQL requests.

## [2.1.0] - 2022/03/03

### Add

- System log events custom grouping mechanism.

### Fix

- Improve harvest performance in high density event traffic situations.

## [2.0.0] - 2022/01/25

### Add

- New Relic Logs.
- US/EU end point selection.

## [1.4.0] - 2021/11/09

### Add

- added network proxy support

## [1.3.4] - 2021/08/02

### Fix

- Fix hbTimer callback attachment

## [1.3.3] - 2021/06/18

### Fix

- Fix NewRelicVideoStop function - remove license status observer.

## [1.3.2] - 2021/05/31

### Add

- `totalAdPlaytime` attribute and NRAgent `nrAddToTotalAdPlaytime` public method (not wrapped).

## [1.3.1] - 2021/05/28

### Add

- Unit testing.

### Fix

- `nrGetOSVersion` bug.

## [1.3.0] - 2021/05/13

### Add

- Ad errors.

## [1.2.0] - 2021/05/10

### Add

- Support for Ad trackers: RAF and Google IMA.

## [1.1.3] - 2021/04/14

### Fix

- Use `GetOSVersion()` (when available) instead of deprecated `GetVersion()`.

## [1.1.2] - 2021/04/14

### Add

- DRM related events and attributes.

## [1.1.1] - 2021/03/09

### Change

- Fix NewRelicVideoStop function - remove timer observer.

## [1.1.0] - 2021/03/04

### Change

- Added NewRelicVideoStop function. In case the scene changes from the one containing a video player to another without it.

## [1.0.8] - 2021/02/10

### Change

- Improved how the events are sent to New Relic. Now are sent in batches, instead of one by one.

### Fix

- In case of a network link disconnection, the NRTask doesn't wait forever.

## [1.0.7] - 2021/02/04

### Fix

- Check if `Video.content` exists before using it.

## [1.0.6] - 2020/10/28

### Fix

- Multiple bug fixes.

## [1.0.5] - 2020/04/29

### Change

- Improve nrGetBackEvents and nrExtractAllEvents array handling.

## [1.0.4] - 2020/04/08

### Fix

- Check for the existance of errorInfo before adding attributes.

## [1.0.3] - 2020/04/01

### Add

- Attribute totalPlaytime.
- Attribute timeToStartStreaming.
- Attribute playtimeSinceLastEvent.
- Attribute uptime.

### Change

- Update documentation.

### Fix

- Issue with all timeSinceXXX attributes.
- Reduce rendezvous events in NRTask.

## [1.0.2] - 2020/03/17

### Add

- Error attributes.

### Change

- Update documentation.

## [1.0.1] - 2020/02/26

### Change

- Improve task rendezvous.
- Update documentation.

## [1.0.0rc3] - 2020/02/19

### Remove

- Argument "nr" from NewRelicSystemStart function.

## [1.0.0rc2] - 2020/02/18

### Change

- Use post async in NRTask.

## [1.0.0rc1] - 2020/02/14

- Initial Version.
