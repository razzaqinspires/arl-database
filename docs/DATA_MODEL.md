# Data model

- `posts/YYYY/MM/{postId}/post.json`: canonical post document.
- `posts/YYYY/MM/{postId}/media/{assetId}.{ext}`: uploaded media bytes.
- `profiles/{profileId}.json`: creator profile document.
- `index/posts.json`: ordered post IDs and publication timestamps.
- `index/profiles.json`: profile IDs and usernames.
- `events/comments.jsonl`: append-only comment events.
- `events/reactions.jsonl`: append-only reaction events.
- `events/follows.jsonl`: append-only follow events.

Indexes are derived data and must be rebuildable from canonical documents/events. Empty event streams are intentional. Do not add fake sample activity.
