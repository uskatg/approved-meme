# approved-meme

When someone requests a review on a pull request, a GitHub Action comments on the PR with the
[SEGA "Meme Approved"](https://www.reddit.com/r/SEGA/comments/gktmh6/meme_approved/) video and
@mentions the requested reviewer — so they get notified with the proper level of ceremony.

![meme approved](assets/meme-approved.gif)

[🔊 watch with sound](assets/meme-approved.mp4)

## How it works

- [`.github/workflows/meme-approved.yml`](.github/workflows/meme-approved.yml) triggers on the
  `pull_request` / `review_requested` event.
- It posts a PR comment embedding `assets/meme-approved.gif` (hosted in this public repo) and
  @mentions the requested reviewer (or names the requested team). The @mention is what pings
  your teammate.

## Install in another repo

Copy `.github/workflows/meme-approved.yml` into that repo's `.github/workflows/` directory.
That's all — the GIF and MP4 are referenced by absolute URL from this repo, so no assets need
to be copied. The event fires once per requested reviewer, so each reviewer gets their own meme.

To only fire when *you* request the review, add this line under `send-meme:`:

```yaml
    if: github.event.sender.login == 'uskatg'
```
