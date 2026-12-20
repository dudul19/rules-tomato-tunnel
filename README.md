<p align="center">
  <img src="https://img.shields.io/badge/for-Tomato%20Tunnel-ec185d" alt="for Tomato Tunnel">
  <img src="https://img.shields.io/badge/license-GPL--3.0-555" alt="license GPL-3.0">
</p>

# rules-tomato-tunnel

Rule-sets for [Tomato Tunnel](https://github.com/dudul19/luci-app-tomato-tunnel)
(Settings › Rules). Each file is a Clash YAML list (`payload:`), so it also
works in any Clash-compatible client.

## Lists

| Name | File | What is in it | Entries | Use it as |
|---|---|---|---|---|
| Direct | [`direct.yaml`](rules/direct.yaml) | LAN and local addresses | 14 | Direct |
| Bank | [`bank.yaml`](rules/bank.yaml) | Banks and e-wallets | 68 | Bank |
| Ads | [`adblock.yaml`](rules/adblock.yaml) | oisd big plus extra ad domains | ~224k | Block |
| Reject | [`reject.yaml`](rules/reject.yaml) | Trackers and ads | ~600 | Block |
| Lainnya | [`lainnya.yaml`](rules/lainnya.yaml) | AI, meetings, marketplaces, updates | 170 | Lainnya |
| Sosmed | [`sosmed.yaml`](rules/sosmed.yaml) | Social media and chat | 245 | Sosmed |
| Streaming | [`streaming.yaml`](rules/streaming.yaml) | Streaming and video | 361 | Streaming |
| Games | [`games.yaml`](rules/games.yaml) | Online games | ~1.8k | Games |

Links for Rule-sets:

```
https://raw.githubusercontent.com/dudul19/rules-tomato-tunnel/main/rules/direct.yaml
https://raw.githubusercontent.com/dudul19/rules-tomato-tunnel/main/rules/bank.yaml
https://raw.githubusercontent.com/dudul19/rules-tomato-tunnel/main/rules/adblock.yaml
https://raw.githubusercontent.com/dudul19/rules-tomato-tunnel/main/rules/reject.yaml
https://raw.githubusercontent.com/dudul19/rules-tomato-tunnel/main/rules/lainnya.yaml
https://raw.githubusercontent.com/dudul19/rules-tomato-tunnel/main/rules/sosmed.yaml
https://raw.githubusercontent.com/dudul19/rules-tomato-tunnel/main/rules/streaming.yaml
https://raw.githubusercontent.com/dudul19/rules-tomato-tunnel/main/rules/games.yaml
```

Ads uses about 19 MB of RAM on the router. On a router with little RAM, leave it
out and keep Reject.

## Use in Tomato Tunnel

1. **Settings › Rules › Rule-sets › Add rule-set**: add each list with the Name
   from the table and its link.
2. **Import Clash rules…**: paste [`tomato-tunnel.yaml`](tomato-tunnel.yaml).
   Set each group to **Keep as group** (Bank, Lainnya, Sosmed, Streaming, Games,
   Umum). DIRECT becomes Direct and REJECT becomes Block.
3. **Groups**: edit each group and tick the accounts it may use.
4. **Routing** = Rule, then **Save & Apply**.

Order matters: the first match wins. Direct is first so the router and LAN
never go through the tunnel. Bank comes before Ads so no bank site is blocked by
mistake.

## Credits

- Ads includes the [oisd](https://oisd.nl) big list (GPL-3.0).

## License

GPL-3.0. See [LICENSE](LICENSE).
