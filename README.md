# hugo
> rererere-init. by Hugo with decapcms in Cloudflare

## Anthropic 爬虫阻断

本站已按 [declaude-firewall](https://v17.next.forgejo.org/chance/declaude-firewall) 追加 opt-out 与阻断声明:

- `robots.txt`: 显式 disallow ClaudeBot / Claude-User / Claude-SearchBot / `__usage_ai-training`,保留 `/robots.txt` 公开
- `functions/_middleware.ts`: CF Pages 边缘阻断 ClaudeBot / Claude-SearchBot / Claude-User / Claude-Agent 与 ASN 399358,放行 `/robots.txt`
- L1 zone WAF: 待具备 `Zone WAF:Edit` 权限的 Cloudflare token 后启用

说明与验证: fail: the 'Makeplayism/hugo' repository has disabled issues
