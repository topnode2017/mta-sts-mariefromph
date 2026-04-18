# mta-sts-mariefromph

MTA-STS policy for mariefromph.art. Served via Cloudflare Pages at https://mta-sts.mariefromph.art/.well-known/mta-sts.txt

## Updating the policy

1. Edit `public/.well-known/mta-sts.txt`
2. Commit + push
3. After deploy, bump the `_mta-sts` TXT record's `id` in Cloudflare DNS (must be an integer that monotonically increases; unix timestamp works) so receivers re-fetch the policy.
