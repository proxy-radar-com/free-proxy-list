# Free Proxy List — HTTP, HTTPS, SOCKS4, SOCKS5

Free public proxies collected by [Proxy Radar](https://proxy-radar.com/free-proxy) from openly published lists and refreshed automatically every hour.

**Last update:** 2026-12-26 20:17 UTC · **Proxies:** 48,025 · **Unique ip:port:** 45,345

| Protocol | Proxies | Raw list |
| --- | ---: | --- |
| HTTP | 22,414 | [http.txt](https://raw.githubusercontent.com/proxy-radar-com/free-proxy-list/main/http.txt) |
| HTTPS | 17,852 | [https.txt](https://raw.githubusercontent.com/proxy-radar-com/free-proxy-list/main/https.txt) |
| SOCKS4 | 3,135 | [socks4.txt](https://raw.githubusercontent.com/proxy-radar-com/free-proxy-list/main/socks4.txt) |
| SOCKS5 | 4,624 | [socks5.txt](https://raw.githubusercontent.com/proxy-radar-com/free-proxy-list/main/socks5.txt) |
| All (ip:port, deduplicated) | 45,345 | [all.txt](https://raw.githubusercontent.com/proxy-radar-com/free-proxy-list/main/all.txt) |

Full data with country, anonymity, speed and check time: [proxies.json](https://raw.githubusercontent.com/proxy-radar-com/free-proxy-list/main/proxies.json), [proxies.csv](https://raw.githubusercontent.com/proxy-radar-com/free-proxy-list/main/proxies.csv).

## Usage

```bash
curl -s https://raw.githubusercontent.com/proxy-radar-com/free-proxy-list/main/socks5.txt -o socks5.txt
curl -s https://raw.githubusercontent.com/proxy-radar-com/free-proxy-list/main/countries/us.txt   # protocol://ip:port, one per line
```

```python
import requests
proxies = requests.get("https://raw.githubusercontent.com/proxy-radar-com/free-proxy-list/main/http.txt").text.split()
```

## By country

Files in [`countries/`](countries) list `protocol://ip:port` for countries with at least 20 proxies.

| Country | Proxies | File |
| --- | ---: | --- |
| United States | 6,186 | [countries/us.txt](countries/us.txt) |
| Indonesia | 4,904 | [countries/id.txt](countries/id.txt) |
| India | 1,540 | [countries/in.txt](countries/in.txt) |
| Canada | 1,349 | [countries/ca.txt](countries/ca.txt) |
| Mexico | 1,178 | [countries/mx.txt](countries/mx.txt) |
| Australia | 1,175 | [countries/au.txt](countries/au.txt) |
| Brazil | 1,089 | [countries/br.txt](countries/br.txt) |
| China | 999 | [countries/cn.txt](countries/cn.txt) |
| Germany | 904 | [countries/de.txt](countries/de.txt) |
| Japan | 866 | [countries/jp.txt](countries/jp.txt) |
| Thailand | 825 | [countries/th.txt](countries/th.txt) |
| Russia | 775 | [countries/ru.txt](countries/ru.txt) |
| Philippines | 681 | [countries/ph.txt](countries/ph.txt) |
| Colombia | 669 | [countries/co.txt](countries/co.txt) |
| Israel | 631 | [countries/il.txt](countries/il.txt) |
| South Korea | 589 | [countries/kr.txt](countries/kr.txt) |
| Singapore | 578 | [countries/sg.txt](countries/sg.txt) |
| Hong Kong | 569 | [countries/hk.txt](countries/hk.txt) |
| Turkey | 546 | [countries/tr.txt](countries/tr.txt) |
| Vietnam | 531 | [countries/vn.txt](countries/vn.txt) |
| South Africa | 524 | [countries/za.txt](countries/za.txt) |
| United Kingdom | 493 | [countries/gb.txt](countries/gb.txt) |
| Spain | 475 | [countries/es.txt](countries/es.txt) |
| Bangladesh | 472 | [countries/bd.txt](countries/bd.txt) |
| Netherlands | 469 | [countries/nl.txt](countries/nl.txt) |

…and 50 more in [`countries/`](countries).

## Important

- These are public proxies run by unknown third parties. Many stop working within hours. Speed and anonymity are taken from the source lists and are not guaranteed.
- Do not send passwords, payment data or anything private through them: the operator of a public proxy can see and modify unencrypted traffic.
- Use them only for lawful purposes and in line with the terms of the sites you access.

## Need stable proxies?

Proxy Radar compares paid proxy providers by price per GB or per IP, proxy type and country:

- [Residential proxies](https://proxy-radar.com/residential-proxy) · [Mobile proxies](https://proxy-radar.com/mobile-proxy) · [Datacenter proxies](https://proxy-radar.com/datacenter-proxy) · [ISP proxies](https://proxy-radar.com/isp-proxy)
- [Free proxy list with filters](https://proxy-radar.com/free-proxy) · [Proxy checker](https://proxy-radar.com/tools/proxy-checker) · [Promo codes](https://proxy-radar.com/promocodes)
