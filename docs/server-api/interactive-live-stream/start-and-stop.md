---
sidebar_position: 3
slug: /server-api/live-stream-api/interactive-live-stream/start-and-stop
---

# Start and stop

## Start a live stream

To start an interactive live stream, send an HTTP POST request to the API endpoint with the [authentication header](../authentication.md).

```bash
https://app.tpstreams.com/api/v1/<organization_id>/assets/<asset_id>/start_live_stream/
```

This endpoint only works for interactive live streams. Broadcast live streams start when the encoder starts streaming.

This call opens the session so that the host and attendees can join. The live stream stays in `Not Started` until someone joins the stage, either the host or an attendee. It then moves to `Streaming`.

Call this API just before the host is ready to join.

For valid requests the API server returns `200 OK` with the live stream asset:

```json
{
    "title": "Data science live class",
    "type": "livestream",
    "id": "5h6EpZQC6sh",
    "live_stream": {
        "type": "interactive",
        "external_session_id": "6a9d565031ba022f16368188",
        "status": "Not Started",
        "start": null,
        "enable_drm": true
    }
}
```

- `start` is `null` until the live stream moves to `Streaming`, unless you set a `start` time when you created it.
- You can call start again while the live stream is `Not Started`. If it is already `Streaming`, the API returns the live stream asset and changes nothing.

**Errors**

| Status code | Reason |
| ----------- | ------ |
| 400 Bad Request | The live stream is not interactive, or it is already `Completed`, `Stopped` or in `Error`. |
| 404 Not Found | No live stream exists with this asset id. |
| 502 Bad Gateway | The interactive session could not be started. Retry the request. |

## Stop a live stream

To stop an interactive live stream, use the same [stop API](../live-stream-api/stop-a-live-stream-api.md) as broadcast live streams:

```bash
https://app.tpstreams.com/api/v1/<organization_id>/assets/<asset_id>/stop_live_stream/
```

For valid requests the API server returns:

```json
{
    "message": "Live stream stopped successfully",
    "trim_scheduled": false
}
```

The live stream moves to `Completed` and all attendees leave the session. Stopping a live stream that is already `Completed` returns `204 No Content`.

If the host ends the session from the studio, the live stream also moves to `Completed`, so you do not need to call the stop API in that case.

## Status lifecycle

| Status      | Description |
| ----------- | ----------- |
| Not Started | The live stream is created, but no one has joined the stage yet. It stays in this status after you call the start API. |
| Streaming   | Someone has joined the stage and the live stream is live. |
| Completed   | The session has ended. The `playback_url` now plays the recording. |

## Webhooks

If you have [registered a webhook](../webhooks.md), TPStreams sends the live stream asset to it on every status change: when the live stream is created (`Not Started`), when someone joins the stage (`Streaming`) and when it ends (`Completed`). Calling the start API does not send a webhook. The payload has the same format as [broadcast live stream webhooks](../live-stream-api/webhook-response.md), with `live_stream.type` set to `interactive`.

After the session ends, TPStreams also notifies your webhook when the [recording and transcript are ready](recording-and-transcript#webhooks).
