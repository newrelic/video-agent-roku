# Introduction

This document provides an overview of the Events and Attributes used for media monitoring in New Relic.

# Glossary

This section defines the key terms used in the context of New Relic Media monitoring:

## Event Types

- **ConnectedDeviceSystem**: Events related to system tracking.
- **videoAction**: Events triggered by general video interactions, such as starting, pausing, or seeking.
- **videoAdAction**: Events related to ad playback, such as starting, completing, or skipping an ad.
- **videoErrorAction**: Events triggered by errors encountered during video or ad playback.
- **videoCustomAction**: Custom events defined to capture specific actions or interactions beyond default event types.

## Attribute

An Attribute is a piece of data associated with an event. Attributes provide additional context or details about the event, such as the video’s title, duration, or playback position.

- Most attributes are included with every event.
- Some attributes are specific to certain event types, such as ad-related data sent with ad events.

## Event Type Reference

### ConnectedDeviceSystem

| Attribute Name              | Description                                                                                              |
| --------------------------- | -------------------------------------------------------------------------------------------------------- |
| instrumentation.provider    | Always “newrelic”.                                                                                       |
| instrumentation.name        | Always “roku”.                                                                                           |
| instrumentation.version     | Agent’s version.                                                                                         |
| newRelicAgent               | Always “RokuAgent”.                                                                                      |
| newRelicVersion             | Agent’s version.                                                                                         |
| sessionId                   | Session ID, a hash that is generated every time the Roku app starts.                                     |
| hdmiIsConnected             | Boolean. HDMI is connected or not.                                                                       |
| hdmiHdcpVersion             | HDCP version.                                                                                            |
| deviceUuid                  | Roku Device UUID.                                                                                        |
| deviceName                  | Roku device name.                                                                                        |
| deviceSize                  | Always "xLarge".                                                                                         |
| deviceGroup                 | Always “Roku”.                                                                                           |
| deviceManufacturer          | Always “Roku”.                                                                                           |
| deviceModel                 | Roku model.                                                                                              |
| deviceType                  | Roku model type.                                                                                         |
| vendorName                  | Roku model vendor.                                                                                       |
| modelNumber                 | Roku model number.                                                                                       |
| vendorUsbName               | USB vendor.                                                                                              |
| screenSize                  | Size of the Roku TV.                                                                                     |
| osName                      | Always “RokuOS”.                                                                                         |
| osVersion                   | Firmware version.                                                                                        |
| countryCode                 | Country from where the current user is connected.                                                        |
| timeZone                    | Current user’s timezone.                                                                                 |
| locale                      | Current user’s locale.                                                                                   |
| memoryLevel                 | Device memory level.                                                                                     |
| memLimitPercent             | Usage percentage of memory limit for the channel. Only reported if the memory monitor is enabled.        |
| channelAvailMem             | Estimated kilobytes of memory available for the channel. Only reported if the memory monitor is enabled. |
| connectionType              | Network connection type (WiFi, etc).                                                                     |
| displayType                 | Type of display, screen, TV, etc.                                                                        |
| contentRenditionName        | Display mode.                                                                                            |
| displayAspectRatio          | Aspect ratio.                                                                                            |
| videoMode                   | Device video output mode (e.g. `2160p60`). Not the resolution of the stream being played.                |
| graphicsPlatform            | Graphics platform (OpenGL, etc).                                                                         |
| timeSinceLastKeyPress       | Time since last keypress in the remote. Milliseconds.                                                    |
| appId                       | Application ID.                                                                                          |
| appVersion                  | Application version.                                                                                     |
| appName                     | Application name.                                                                                        |
| appDevId                    | Developer ID.                                                                                            |
| appBuild                    | Application build number.                                                                                |
| timeSinceLoad               | Time since NewRelic function call. Seconds.                                                              |
| uptime                      | Uptime of the system since the last reboot. Seconds.                                                     |
| httpCode                    | Response code.                                                                                           |
| method                      | HTTP method.                                                                                             |
| origUrl                     | Original URL of request.                                                                                 |
| domain                      | Host part of `origUrl`.                                                                                  |
| status                      | Current request status.                                                                                  |
| targetIp                    | Target IP address of request.                                                                            |
| url                         | Actual URL of request.                                                                                   |
| bytesDownloaded             | Number of bytes downloaded.                                                                              |
| bytesUploaded               | Number of bytes uploaded.                                                                                |
| connectTime                 | Total connection time.                                                                                   |
| contentType                 | Mime type of response body.                                                                              |
| dnsLookupTime               | DNS lookup time.                                                                                         |
| downloadSpeed               | Download speed.                                                                                          |
| firstByteTime               | Time elapsed until the first bytes arrived.                                                              |
| transferTime                | Total transfer time.                                                                                     |
| uploadSpeed                 | Upload speed.                                                                                            |
| bandwidth                   | Bandwidth.                                                                                               |
| lastExitOrTerminationReason | The reason for the last app exit / termination.                                                          |
| splashTime                  | The splash time in ms.                                                                                   |
| instantOnRunMode            | Value of `instant_on_run_mode` property sent to Main.                                                    |
| launchSource                | Value of `source` property sent to Main.                                                                 |
| httpResult                  | Request final status.                                                                                    |
| http\*                      | Multiple attributes. All the header keys.                                                                |
| transferIdentity            | HTTP request identificator.                                                                              |
| sceneName                   | Identifier of the scene.                                                                                 |
| timeSinceHttpRequest        | Time since `HTTP_REQUEST` in milliseconds.                                                               |
| enduser.id                  | User ID.                                                                                                 |

#### List of possible ConnectedDeviceSystem Actions

| Action Name      | Description                                                 |
| ---------------- | ----------------------------------------------------------- |
| BANDWIDTH_MINUTE | Report the bandwidth every minute.                          |
| HTTP_CONNECT     | An HTTP request, generated by roSystemLog.                  |
| HTTP_COMPLETE    | An HTTP response, generated by roSystemLog.                 |
| HTTP_ERROR       | An HTTP error, generated by roSystemLog.                    |
| HTTP_REQUEST     | An HTTP request. Generated by nrSendHttpRequest function.   |
| HTTP_RESPONSE    | An HTTP response. Generated by nrSendHttpResponse function. |
| APP_STARTED      | The app did start. Generated by nrAppStarted function.      |
| SCENE_LOADED     | A scene did load. Generated by nrSceneLoaded function.      |

### VideoAction

| Attribute Name           | Definition                                                                                                    |
| ------------------------ | ------------------------------------------------------------------------------------------------------------- |
| actionName               | The specific action being performed in the video player, such as play, pause, resume, content buffering, etc. |
| appId                    | The ID of your application, as recorded by New Relic.                                                         |
| appName                  | The name of the application.                                                                                  |
| playerName               | The name of the video player.                                                                                 |
| playerVersion            | The version of the video player.                                                                              |
| deviceType               | The specific type of the device: iPhone 8, iPad Pro, etc.                                                     |
| deviceGroup              | The category of the device, such as iPhone or Tablet.                                                         |
| deviceManufacturer       | The manufacturer of the device, such as Motorola or HTC.                                                      |
| deviceModel              | The model number of the device.                                                                               |
| deviceName               | The device's name.                                                                                            |
| deviceSize               | The display size of the device: Small, normal, large, xlarge.                                                 |
| deviceUuid               | A unique identifier assigned at the time of app installation by New Relic.                                    |
| viewSession              | Trackers will generate unique IDs for every new video session. This could be the session ID from the client.  |
| viewId                   | Trackers will generate unique IDs for every new video iteration.                                              |
| contentId                | The ID of the video.                                                                                          |
| contentTitle             | The title of the video.                                                                                       |
| contentBitrate                      | The actual encoding bitrate of the currently playing rendition (in bits per second).                          |
| contentRenditionHeight              | Height in pixels of the encoded video currently streaming. Omitted when unavailable.                          |
| contentRenditionWidth               | Width in pixels of the encoded video currently streaming. Omitted when unavailable.                           |
| contentSegmentDownloadBitrate       | Measured bitrate (in bits per second) based on segment download performance.                                  |
| contentNetworkDownloadBitrate       | Network download bitrate (in bits per second) measured during content delivery.                               |
| contentIsFullscreen      | Always "true".                                                                                                |
| contentRenditionName     | Name of the rendition (e.g., 1080p).                                                                          |
| contentDuration          | Duration of the video, in ms.                                                                                 |
| contentPlayhead          | Playhead (currentTime) of the video, in ms.                                                                   |
| contentSrc               | URL of the resource being played.                                                                             |
| contentIsFullscreen      | True if the video is currently fullscreen.                                                                    |
| contentIsMuted           | True if the video is currently muted.                                                                         |
| totalAdPlaytime          | Total time ad is played for this video session.                                                               |
| elapsedTime              | Active content watched between two consecutive heartbeats, in milliseconds.                                                                    |
| bufferType               | When buffer starts, i.e., initial, seek, pause & connection.                                                  |
| timestamp                | The time (date, hour, minute, second) at which the interaction occurred.                                      |
| instrumentation.provider | Player/agent name.                                                                                            |
| instrumentation.name     | Name of the instrumentation collecting the data.                                                              |
| instrumentation.version  | Agent's version.                                                                                              |
| enduser.id               | User ID.                                                                                                      |

**QoE (Quality of Experience) Attributes** - These attributes are sent with `actionName = QOE_AGGREGATE` events:


| Attribute Name           | Definition                                                                                                                                         |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| startupTime              | Time from CONTENT_REQUEST to CONTENT_START in milliseconds. Measures video startup performance. Only included if value is not null.               |
| peakBitrate              | Maximum contentBitrate (in bits per second) observed during content playback. Tracks the highest quality achieved. Only included if value > 0.    |
| hadStartupError          | Boolean indicating if CONTENT_ERROR occurred before CONTENT_START. True if video failed to start due to an error.                                 |
| hadPlaybackError         | Boolean indicating if CONTENT_ERROR occurred at any time during content playback.                                                                  |
| totalRebufferingTime     | Total milliseconds spent rebuffering during content playback (excludes initial buffering).                                                         |
| rebufferingRatio         | Rebuffering time as a percentage of total playtime. Calculated as (totalRebufferingTime / totalPlaytime) × 100.                                   |
| totalPlaytime            | Total milliseconds user spent watching content (excludes pausing, buffering, and ads). Represents actual content viewing time.                    |
| averageBitrate           | Time-weighted average bitrate (in bits per second) across all content playback. Calculated by weighing bitrate by duration at each quality level. |
| avgDownloadRate                 | Average network download bitrate in bits per second across every sample observed during content playback. Omitted if no sample was observed.                                     |
| minDownloadRate                 | Minimum network download bitrate in bits per second observed during content playback. Omitted if no sample was observed.                                                         |
| maxDownloadRate                 | Maximum network download bitrate in bits per second observed during content playback. Omitted if no sample was observed.                                                         |
| totalSwitchUps                  | Count of rendition switches to a higher bitrate during content playback. Always emitted; 0 is a valid value.                                                                     |
| totalSwitchDowns                | Count of rendition switches to a lower bitrate during content playback. Always emitted; 0 is a valid value.                                                                      |
| totalPauseTime                  | Total milliseconds the user kept content paused. Always emitted; 0 is a valid value.                                                                                              |
| totalRenditions             | Count of distinct rendition bitrates selected during content playback. Always emitted; 0 is a valid value.                                                                        |
| qoeAggregateVersion      | Version identifier for QOE calculation algorithm. Currently "1.0.0".                                                                               |

#### List of possible Video Actions

| Action Name          | Definition                                                                                       |
| -------------------- | ------------------------------------------------------------------------------------------------ |
| PLAYER_READY         | The player is ready to start sending events.                                                     |
| CONTENT_REQUEST      | Content video has been requested.                                                                |
| CONTENT_START        | Content video started (first frame shown).                                                       |
| CONTENT_END          | Content video ended.                                                                             |
| CONTENT_PAUSE        | Content video paused.                                                                            |
| CONTENT_RESUME       | Content video resumed.                                                                           |
| CONTENT_BUFFER_START | Content video buffering started.                                                                 |
| CONTENT_BUFFER_END   | Content video buffering ended.                                                                   |
| CONTENT_SEEK_START   | Content video seek started. Has seekFrom and seekTo (ms).                                        |
| CONTENT_SEEK_END     | Content video seek ended. Has seekFrom and seekTo (ms).                                          |
| CONTENT_HEARTBEAT    | Content video heartbeat, an event that happens once every 30 seconds while the video is playing. |
| QOE_AGGREGATE        | Quality of Experience aggregate event containing QoE KPI metrics for content playback.           |

### VideoAdAction

| Attribute Name           | Definition                                                                                                              |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| actionName               | The specific action being performed in the video player, such as play, pause, resume, content buffering, etc.           |
| appId                    | The ID of your application, as recorded by New Relic.                                                                   |
| appName                  | The name of the application.                                                                                            |
| playerName               | The name of the video player.                                                                                           |
| playerVersion            | The version of the video player.                                                                                        |
| deviceType               | The specific type of the device: iPhone 8, iPad Pro, etc.                                                               |
| deviceGroup              | The category of the device, such as iPhone or Tablet.                                                                   |
| deviceManufacturer       | The manufacturer of the device, such as Motorola or HTC.                                                                |
| deviceModel              | The model number of the device.                                                                                         |
| viewSession              | Trackers will generate unique IDs for every new video session. This could be the session ID from the client.            |
| viewId                   | Trackers will generate unique IDs for every new video iteration.                                                        |
| adId                     | The ID of the video.                                                                                                    |
| adTitle                  | The title of the video.                                                                                                 |
| adDuration               | Duration of the video, in ms.                                                                                           |
| adPlayhead               | Playhead (currentTime) of the video, in ms.                                                                             |
| adSrc                    | URL of the resource being played.                                                                                       |
| adIsMuted                | True if the video is currently muted.                                                                                   |
| adQuartile               | Quartile of the ad. 0 before first, 1 after first quartile, 2 after midpoint, 3 after third quartile, 4 when completed. |
| adPosition               | The position of the ad.                                                                                                 |
| adCreativeId             | The creative ID of the ad.                                                                                              |
| adPartner                | The ad partner, e.g., ima, freewheel.                                                                                   |
| adSystem                 | MediaTailor and IMA only. Ad system reported by the ad server.                                                          |
| adDurationMs             | MediaTailor only. Duration of the individual ad, in ms.                                                 |
| numberOfAds              | Running count of ads started since the agent was created. It is not reset at each ad break.                              |
| timestamp                | The time (date, hour, minute, second) at which the interaction occurred.                                                |
| elapsedTime              | Active content watched between two consecutive heartbeats, in milliseconds.                                                                              |
| instrumentation.provider | Player/agent name.                                                                                                      |
| instrumentation.name     | Name of the instrumentation collecting the data.                                                                        |
| instrumentation.version  | Agent’s version.                                                                                                        |
| enduser.id               | User ID.                                                                                                                |

#### List of possible Video Ad Actions

| Action Name    | Definition                            |
| -------------- | ------------------------------------- |
| AD_REQUEST     | Ad video has been requested.          |
| AD_START       | Ad video started (first frame shown). |
| AD_END         | Ad video ended.                       |
| AD_PAUSE       | Ad video paused.                      |
| AD_RESUME      | Ad video resumed.                     |
| AD_BREAK_START | Ad break (a block of ads) started.    |
| AD_BREAK_END   | Ad break ended.                       |
| AD_QUARTILE    | Ad quartile happened.                 |

#### Ad and view tracking notes

- **timeSinceAdBreakBegin**: on every ad event inside a break for Google IMA, only on AD_BREAK_END for RAF and MediaTailor.
- **timeSinceAdRequested**: Google IMA stitches ads into the stream and has no request callback, the start of the break is used as the request.
- **adPosition**: `pre`, `mid` or `post`, or `live` for every break of a live stream. Google IMA reports pod index -1 for the VOD post-roll, the agent uses `contentIsLive` to tell it from a live break. Set `live = true` on the ContentNode for live streams.
- **Pre-roll in SSAI**: MediaTailor reports a stitched pre-roll once the adapter has the ad metadata (about 5 s into playback). The agent counts that time in the break and in the first ad, so `timeSinceAdBreakBegin` and `timeSinceAdStarted` cover the full ad.
- **Seeks**: app seeks (`seek` field) and remote seeks (position jump over 2.5 s) send CONTENT_SEEK_START (`seekFrom`, `seekTo` in ms), CONTENT_SEEK_END is sent when playback resumes. The buffering in between has `bufferType` `seek`. A seek closes the ad and ad break that were open (AD_END, AD_BREAK_END).
- **Stalled IMA ad**: if a new ad break starts while the previous one never ended, the previous AD_END / AD_BREAK_END are sent first and the stalled time is not added to `totalAdPlaytime`.
- **End of playback**: `finished` and `stopped` both close the view, but only the first one sends CONTENT_END.
- **Event buffer**: when more events arrive than the buffer holds, events are dropped at random (reservoir sampling), including start events. This is by design. Each drop is logged as a warning when logging is enabled.

### VideoErrorAction

| Attribute Name           | Definition                                                                                                    |
| ------------------------ | ------------------------------------------------------------------------------------------------------------- |
| actionName               | The specific action being performed in the video player, such as play, pause, resume, content buffering, etc. |
| appId                    | The ID of your application, as recorded by New Relic.                                                         |
| appName                  | The name of the application.                                                                                  |
| playerName               | The name of the video player.                                                                                 |
| playerVersion            | The version of the video player.                                                                              |
| deviceType               | The specific type of the device: iPhone 8, iPad Pro, etc.                                                     |
| deviceGroup              | The category of the device, such as iPhone or Tablet.                                                         |
| deviceManufacturer       | The manufacturer of the device, such as Motorola or HTC.                                                      |
| deviceModel              | The model number of the device.                                                                               |
| viewSession              | Trackers will generate unique IDs for every new video session. This could be the session ID from the client.  |
| viewId                   | Trackers will generate unique IDs for every new video iteration.                                              |
| contentId                | The ID of the video.                                                                                          |
| contentTitle             | The title of the video.                                                                                       |
| errorMessage             | Message of the error.                                                                                         |
| errorCode                | Error code if it's known.                                                                                     |
| backTrace                | Stack trace of the error.                                                                                     |
| contentSrc               | Content source URL.                                                                                           |
| elapsedTime              | Active content watched between two consecutive heartbeats, in milliseconds.                                                                    |
| timestamp                | The time (date, hour, minute, second) at which the interaction occurred.                                      |
| instrumentation.provider | Player/agent name.                                                                                            |
| instrumentation.name     | Name of the instrumentation collecting the data.                                                              |
| instrumentation.version  | Agent’s version.                                                                                              |
| enduser.id               | User ID.                                                                                                      |

#### List of possible Video Error Actions

| Action Name   | Definition           |
| ------------- | -------------------- |
| AD_ERROR      | Ad video error.      |
| HTTP_ERROR    | An HTTP error.       |
| CONTENT_ERROR | Content video error. |

### VideoCustomAction

| Attribute Name           | Definition                                                                                                   |
| ------------------------ | ------------------------------------------------------------------------------------------------------------ |
| actionName               | The name of the PageAction, as defined by client in their code.                                              |
| appId                    | The ID of your application, as recorded by New Relic.                                                        |
| appName                  | The name of the application.                                                                                 |
| playerName               | The name of the video player.                                                                                |
| playerVersion            | The version of the video player.                                                                             |
| deviceType               | The specific type of the device: iPhone 8, iPad Pro, etc.                                                    |
| deviceGroup              | The category of the device, such as iPhone or Tablet.                                                        |
| deviceManufacturer       | The manufacturer of the device, such as Motorola or HTC.                                                     |
| deviceModel              | The model number of the device.                                                                              |
| viewSession              | Trackers will generate unique IDs for every new video session. This could be the session ID from the client. |
| viewId                   | Trackers will generate unique IDs for every new video iteration.                                             |
| contentId                | The ID of the video.                                                                                         |
| contentTitle             | The title of the video.                                                                                      |
| timestamp                | The time (date, hour, minute, second) at which the interaction occurred.                                     |
| instrumentation.provider | Player/agent name.                                                                                           |
| instrumentation.name     | Name of the instrumentation collecting the data.                                                             |
| instrumentation.version  | Agent’s version.                                                                                             |
| enduser.id               | User ID.                                                                                                     |

#### The following attributes are also a part of VideoAction

| Attribute Name         | Definition                                                                                   |
| ---------------------- | -------------------------------------------------------------------------------------------- |
| contentMeasuredBitrate | Video Measured Bitrate.                                                                      |
| contentSegmentBitrate  | In case of segmented video sources (HLS, DASH), the current segment’s bitrate.               |
| sessionDuration        | Time since the session started..                                                             |
| trackerName            | Always “rokutracker”.                                                                        |
| trackerVersion         | Agent version.                                                                               |
| numberOfVideos         | Number of videos played.                                                                     |
| numberOfErrors         | Number of errors happened.                                                                   |
| timeSinceLastHeartbeat | Time since last heartbeat, in milliseconds.                                                  |
| timeSinceRequested     | Time since the video requested, in milliseconds.                                             |
| timeSinceStarted       | Time since the video started, in milliseconds.                                               |
| timeSinceLastError     | Time since the last error occurred, in milliseconds.                                         |
| timeSinceLastAdError   | Time since the last ad error occurred, in milliseconds.                                      |
| timeSinceTrackerReady  | Time since `PLAYER_READY`, in milliseconds.                                                  |
| totalPlaytime          | Total time the user spend seeing the video.                                                  |
| playtimeSinceLastEvent | Total time the user spend seeing the video since last video event.                           |
| timeToStartStreaming   | The time in milliseconds from playback being started until the video actually began playing. |
| isPlaylist             | Content is a playlist. Boolean.                                                              |
| videoFormat            | Video format, a mime type.                                                                   |
| timeSinceBufferBegin   | Time since video last video buffering began, in milliseconds.                                |
| timeSincePaused        | Time since the video was paused, in milliseconds.                                            |
