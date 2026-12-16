# clash-rules

Automated daily mirror of [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) (`release` branch), compiled into binary `.mrs` rulesets via [Mihomo](https://github.com/MetaCubeX/mihomo) for faster loading and lower memory usage.

## Features

- **Daily Sync**: Automatically fetches upstream rules every day at `00:17 UTC` (`08:17 CST`).
- **Dual Format**: Publishes both compiled `.mrs` binary files and the original `.txt` (YAML) files.
- **Clean History**: Uses an orphan `release` branch with force-push to prevent repository bloat.
- **CDN Ready**: Directly accessible via Fastly jsDelivr without relying on third-party mirrors.

## Available Rulesets

All files are published to the `release` branch.

| Ruleset        | Behavior    | Formats                                           |
| :------------- | :---------- | :------------------------------------------------ |
| `direct`       | `domain`    | `.mrs`, `.txt`                                    |
| `proxy`        | `domain`    | `.mrs`, `.txt`                                    |
| `reject`       | `domain`    | `.mrs`, `.txt`                                    |
| `private`      | `domain`    | `.mrs`, `.txt`                                    |
| `apple`        | `domain`    | `.mrs`, `.txt`                                    |
| `icloud`       | `domain`    | `.mrs`, `.txt`                                    |
| `google`       | `domain`    | `.mrs`, `.txt`                                    |
| `gfw`          | `domain`    | `.mrs`, `.txt`                                    |
| `greatfire`    | `domain`    | `.mrs`, `.txt`                                    |
| `tld-not-cn`   | `domain`    | `.mrs`, `.txt`                                    |
| `cncidr`       | `ipcidr`    | `.mrs`, `.txt`                                    |
| `lancidr`      | `ipcidr`    | `.mrs`, `.txt`                                    |
| `telegramcidr` | `ipcidr`    | `.mrs`, `.txt`                                    |
| `applications` | `classical` | `.txt` only (`.mrs` does not support `classical`) |

## Usage

Add the desired rulesets to your Mihomo / Clash Meta configuration:

```yaml
x-mrs-domain: &mrs_domain
  type: http
  behavior: domain
  format: mrs
  interval: 86400

x-mrs-ip: &mrs_ip
  type: http
  behavior: ipcidr
  format: mrs
  interval: 86400

rule-providers:
  direct:
    <<: *mrs_domain
    url: [https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/direct.mrs](https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/direct.mrs)
    path: ./ruleset/direct.mrs

  proxy:
    <<: *mrs_domain
    url: [https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/proxy.mrs](https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/proxy.mrs)
    path: ./ruleset/proxy.mrs

  reject:
    <<: *mrs_domain
    url: [https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/reject.mrs](https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/reject.mrs)
    path: ./ruleset/reject.mrs

  private:
    <<: *mrs_domain
    url: [https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/private.mrs](https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/private.mrs)
    path: ./ruleset/private.mrs

  apple:
    <<: *mrs_domain
    url: [https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/apple.mrs](https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/apple.mrs)
    path: ./ruleset/apple.mrs

  icloud:
    <<: *mrs_domain
    url: [https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/icloud.mrs](https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/icloud.mrs)
    path: ./ruleset/icloud.mrs

  google:
    <<: *mrs_domain
    url: [https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/google.mrs](https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/google.mrs)
    path: ./ruleset/google.mrs

  gfw:
    <<: *mrs_domain
    url: [https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/gfw.mrs](https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/gfw.mrs)
    path: ./ruleset/gfw.mrs

  greatfire:
    <<: *mrs_domain
    url: [https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/greatfire.mrs](https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/greatfire.mrs)
    path: ./ruleset/greatfire.mrs

  tld-not-cn:
    <<: *mrs_domain
    url: [https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/tld-not-cn.mrs](https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/tld-not-cn.mrs)
    path: ./ruleset/tld-not-cn.mrs

  cncidr:
    <<: *mrs_ip
    url: [https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/cncidr.mrs](https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/cncidr.mrs)
    path: ./ruleset/cncidr.mrs

  lancidr:
    <<: *mrs_ip
    url: [https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/lancidr.mrs](https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/lancidr.mrs)
    path: ./ruleset/lancidr.mrs

  telegramcidr:
    <<: *mrs_ip
    url: [https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/telegramcidr.mrs](https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/telegramcidr.mrs)
    path: ./ruleset/telegramcidr.mrs

  applications:
    type: http
    behavior: classical
    format: yaml
    interval: 86400
    url: [https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/applications.txt](https://fastly.jsdelivr.net/gh/mrasong/clash-rules@release/applications.txt)
    path: ./ruleset/applications.yaml
```

## Credits

- Upstream rules: [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules)
- MRS compiler: [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo)
