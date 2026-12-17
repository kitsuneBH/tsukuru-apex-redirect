# tsukuru-apex-redirect

`tsukuru-app.com`（wwwなし）で開いた人を `https://www.tsukuru-app.com/` に移すだけのページ。
LP本体は Cloudflare Pages（www）にある。Cloudflare Pages はネームサーバーがCloudflareでないと
wwwなしの住所を受け付けないため、wwwなしだけを GitHub Pages で受けている。

- DNS（ムームーDNS）: `tsukuru-app.com` の A レコードを 185.199.108.153 / .109.153 / .110.153 / .111.153
- パスは残す（`/ig` → `https://www.tsukuru-app.com/ig`）。index.html と 404.html は同じ中身。
