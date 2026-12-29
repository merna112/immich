## Description

Running the "Missing" thumbnail job queues a second `AssetGenerateThumbnails` job for assets that already have one waiting, so the same asset can be processed multiple times.

This adds a BullMQ deduplication id for `AssetGenerateThumbnails` jobs in `JobRepository.getJobOptions`, keyed by asset id plus the `source` and `notify` payload fields. Plain thumbnail jobs now deduplicate against each other while waiting, but an upload/notify job is never dropped because a plain job is waiting, since `JobService.onDone` uses `source`/`notify` to queue SmartSearch, face detection, OCR, video encoding, and the upload notification.

I used deduplication instead of a fixed `jobId` because failed jobs are retained (`removeOnFail: false`), which would block re-queueing that asset after a failure. Simple-mode deduplication frees the key on completion or failure.

Fixes #34600

## How Has This Been Tested?

- [x] Added unit tests in `job.repository.spec.ts` covering per-asset deduplication ids, distinct ids for upload/notify payloads, and bulk adding for non-deduplicated jobs
- [x] Ran `job.repository.spec.ts`, `media.service.spec.ts`, and `job.service.spec.ts`: 246/246 passed
- [x] Prettier, ESLint, and TypeScript checks pass on the changed files

<details><summary><h2>Screenshots (if appropriate)</h2></summary>

Not applicable, server-side queue change only.

</details>

## Checklist:

- [x] I have read the CONTRIBUTING.md file
- [x] I have performed a self-review of my code
- [x] I have made corresponding changes to the documentation (not applicable)
- [x] My changes generate no new warnings
- [x] I have added tests that prove my fix is effective or that my feature works
- [x] New and existing unit tests pass locally with my changes

## Please describe to which degree, if any, an LLM was used in creating this pull request.

An LLM assistant helped me investigate the queue code, implement the deduplication change, and write the tests. I reviewed the change and understand how it works, including why the deduplication key includes `source` and `notify`.


