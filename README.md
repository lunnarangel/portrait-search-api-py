# portrait-search-api-py (Python API client)

**Python api client** for photographers whose work is copied.

## What is it?

Portrait photographers can check where their subjects' images are reused without permission. It embeds the face search widget.

## How do I use it?

1. `pip install -e .`
2. Set `HOSTED_SEARCH_URL` and `HOSTED_API_KEY` from the provider's API docs.

```bash
python -c "from portrait_search_api_py.client import HostedClient, normalise; print(normalise(HostedClient().search('me.jpg')))"
```

## Where does my referral code go?

Wherever `YOURCODE` appears. The snippet is:

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## How does it work in this stack?

A thin `requests` client for a face-search or OSINT API: rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. I do not hard-code endpoints or response fields; set them from the provider's API docs.

## Anything that can go wrong?

- Read the provider's terms and rate limits before you automate anything.
- Only search with photos you have the right to use.

## Is it okay to run searches on anyone?

No. Subjects' consent applies to searching, too. Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

## Is there more?

No GPU, no install: try the hosted Space at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

## License

MIT
