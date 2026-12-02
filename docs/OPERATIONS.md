# Operations

## Repository access

Configure `ARL_DATABASE_REPOSITORY=razzaqinspires/arl-database` and `ARL_DATABASE_BRANCH=main` in the ARL Vercel project. The application needs a server-side fine-grained GitHub token with Contents read/write access to this repository only. Never commit that token.

## Publishing

For a post with media, use Git Data API blobs and a tree/commit to publish media, metadata, and index updates together. If using Contents API, upload media first and write post metadata/index last. Do not return a successful publish response until GitHub confirms the metadata and index update.

Use current branch head / blob SHAs to protect against concurrent writes. On a conflict, reload the index and retry with bounded retries. Avoid force-pushing.

## Reading

Read `index/posts.json` for feed ordering, then load each referenced `post.json`. Keep feed payloads small; media URLs should be referenced rather than downloaded into server memory.

## Privacy

This repository must be private before storing non-public drafts or creator data. Do not store credentials, session tokens, private messages, sensitive personal data, or access tokens here. Public posts/media in a public repository are publicly accessible.

## Limits

GitHub is a file-backed persistence layer, not a transactional database. This design is intended for a low-write-volume creator MVP. Add caching and rate-limit handling. Move to a purpose-built database only if concurrency, query, or volume requirements exceed this model.
