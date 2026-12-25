# Changelog

## 0.3.0 - 2026-12-25

- Requires `FoPost.Sdk` 0.4.0, whose `Platform` list covers every network the API serves, LinkedIn
  Pages included.
- **Breaking:** removed the article receiver: `MapFoPostArticles`, `AddFoPostArticleHandler`,
  `IFoPostArticlePublishedHandler`, `FoPostBlogOptions` (`FoPost:Blog`),
  `FoPostDefaults.ArticlesPath` and the `article.*` names on `FoPostWebhookEvents`. It served the
  retired website blog target; the API no longer sends `article.published`.

## 0.2.0 - 2026-10-18

- `MapFoPostArticles` receives published blog articles from a website target: verifies
  the delivery, answers `article.test`, and hands `article.published` to an
  `IFoPostArticlePublishedHandler` or delegate registered with `AddFoPostArticleHandler`.
- `FoPost:Blog:WebhookSecret` option, `FoPostDefaults.ArticlesPath`,
  `FoPostDefaults.TimestampHeader`, `FoPostDefaults.TimestampedSignatureHeader`.
- Behaviour change: `MapFoPostWebhook` now verifies through `FoPostWebhooks.Verify` from
  `FoPost.Sdk`. A delivery carrying `X-FoPost-Timestamp` is checked against
  `X-FoPost-Signature-256` and refused when older than 300 seconds; a signed body that is
  not JSON is now `401` instead of `400`.
- Requires `FoPost.Sdk` 0.3.0, now resolved from NuGet; the parent-from-source build shim is gone.
