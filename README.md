# ARL Database

File-based data repository for **ARL — Arifi Razzaq Library**.

This repository is the persistence layer for ARL v0.1.x. It deliberately uses GitHub Contents / Git Data APIs instead of Supabase or PostgreSQL.

## Storage model

- Every published post is stored as an immutable-ID directory under `posts/YYYY/MM/{postId}/`.
- Each post has a `post.json` metadata document.
- Media binaries are stored beside the post in `media/` and referenced by relative path plus GitHub raw URL.
- Creator profile documents live under `profiles/{profileId}.json`.
- Index files provide feed ordering and lookup; they are derived/maintained by the application.
- Stories, comments, reactions, and follows have separate JSONL event streams / indexes as the product enables them.

## Layout

```text
posts/YYYY/MM/{postId}/post.json
posts/YYYY/MM/{postId}/media/{assetId}.{ext}
profiles/{profileId}.json
index/posts.json
index/profiles.json
events/comments.jsonl
events/reactions.jsonl
events/follows.jsonl
schemas/post.schema.json
schemas/profile.schema.json
```

## Publish transaction

1. Validate the creator session and content.
2. Upload media objects to the post directory.
3. Create `post.json` with the media object paths and metadata.
4. Update `index/posts.json` with the new post ID and publication timestamp.
5. Return success only after GitHub confirms the commits.

GitHub does not provide a multi-file transaction through the Contents API. The ARL app must use Git Data API trees/commits for atomic multi-file publication where possible, or publish media first and metadata/index last. Failed partial uploads must be recorded for cleanup/retry.

## Operational constraints

- GitHub API rate limits and repository size apply.
- Git is not a high-throughput database. This is suitable for an early single-creator MVP, not high-volume multi-user social networking.
- Do not store passwords, session secrets, access tokens, private messages, or sensitive personal information in this repository.
- Use server-side GitHub credentials with minimum Contents read/write permissions, stored only in Vercel environment variables.
- Cache feed reads briefly and avoid downloading media binaries when only metadata is needed.
- Use optimistic concurrency (current blob SHA / expected branch head) to prevent overwriting concurrent updates.

## Initial state

The JSON indexes are intentionally empty. No sample or fabricated user activity is included.

## Related repository

Application source: https://github.com/razzaqinspires/arl
