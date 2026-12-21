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
| Bank | [`bank.yaml`](rules/bank.yaml) | Banks (Indonesia and Malaysia), e-wallets, paylater, investing, local services | ~230 | group Bank |
| Block | [`block.yaml`](rules/block.yaml) | Ads and trackers (oisd big plus extras) | ~225k | Block |
| Streaming | [`streaming.yaml`](rules/streaming.yaml) | YouTube, Netflix, TikTok, Spotify, live and video apps | ~400 | group Streaming |
| Games | [`games.yaml`](rules/games.yaml) | Online games | ~1.6k | group Games |

Everything else goes through the tunnel, so there is no list for it.

Links for Rule-sets:

```
https://raw.githubusercontent.com/dudul19/rules-tomato-tunnel/main/rules/direct.yaml
https://raw.githubusercontent.com/dudul19/rules-tomato-tunnel/main/rules/bank.yaml
https://raw.githubusercontent.com/dudul19/rules-tomato-tunnel/main/rules/block.yaml
https://raw.githubusercontent.com/dudul19/rules-tomato-tunnel/main/rules/streaming.yaml
https://raw.githubusercontent.com/dudul19/rules-tomato-tunnel/main/rules/games.yaml
```

Block uses about 5 MB of RAM on the router.

## Use in Tomato Tunnel

1. **Settings › Rules › Rule-sets › Add rule-set**: add each list with the Name
   from the table and its link.
2. **Import Clash rules…**: paste [`tomato-tunnel.yaml`](tomato-tunnel.yaml).
   Set Bank, Streaming and Games to **Keep as group**. DIRECT becomes Direct,
   REJECT becomes Block and Tunnel stays Tunnel.
3. **Groups**:
   - Add **Best Ping** first: type Fastest with your accounts. It always uses
     the account with the lowest ping.
   - Bank, Streaming and Games: type Select with Tunnel, Best Ping, your
     accounts and Direct, so each one can be switched in Zashboard.
   - Suggested picks: Bank = Tunnel (Direct when a bank app refuses the VPN),
     Streaming = the account you want for video, Games = Best Ping.
4. **Routing** = Rule, then **Save & Apply**.

| Order | Rule | Why |
|---|---|---|
| 1 | Direct | The router and LAN never go through the tunnel |
| 2 | Bank | Comes before Block, so no bank site is blocked by mistake |
| 3 | Block | Ads and trackers are refused |
| 4 | Streaming | Video on its own account |
| 5 | Games | Games through Best Ping, or any account you pick |
| – | Everything else | Tunnel |

## Credits

- Block includes the [oisd](https://oisd.nl) big list (GPL-3.0).

## License

GPL-3.0. See [LICENSE](LICENSE).
