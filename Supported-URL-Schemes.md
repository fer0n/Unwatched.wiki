| Deep link | Description |
|---|---|
| `unwatched://play?url=<youtube-url>` | Play a video immediately |
| `unwatched://play?v=<video-id>` | Play a video immediately by its YouTube video ID (> v2.0.2) |
| `unwatched://queue?url=<youtube-url>` | Add a video to the end of the queue |
| `unwatched://queue?url=<youtube-url>&next=true` | Add a video to play next |
| `unwatched://queue?url=<youtube-url>&x-success=<callback-url>` | x-callback-url style, opens callback after queueing |
| `unwatched://inbox?url=<youtube-url>` | Add a video to the Inbox (> v1.8.8) | 

Every `url=<youtube-url>` link also takes `v=<video-id>` instead (> v2.0.2), e.g. `unwatched://play?v=_x58r9TBois` or `unwatched://queue?v=_x58r9TBois&next=true`.
