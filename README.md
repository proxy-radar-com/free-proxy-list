# Free Proxy List — HTTP, HTTPS, SOCKS4, SOCKS5

Free public proxies collected by [Proxy Radar](https://proxy-radar.com/free-proxy) from openly published lists and refreshed automatically every hour.

**Last update:** 2027-01-02 11:17 UTC · **Proxies:** 42,653 · **Unique ip:port:** 40,035

| Protocol | Proxies | Raw list |
| --- | ---: | --- |
| HTTP | 18,551 | [http.txt](https://raw.githubusercontent.com/proxy-radar-com/free-proxy-list/main/http.txt) |
| HTTPS | 17,108 | [https.txt](https://raw.githubusercontent.com/proxy-radar-com/free-proxy-list/main/https.txt) |
| SOCKS4 | 3,321 | [socks4.txt](https://raw.githubusercontent.com/proxy-radar-com/free-proxy-list/main/socks4.txt) |
| SOCKS5 | 3,673 | [socks5.txt](https://raw.githubusercontent.com/proxy-radar-com/free-proxy-list/main/socks5.txt) |
| All (ip:port, deduplicated) | 40,035 | [all.txt](https://raw.githubusercontent.com/proxy-radar-com/free-proxy-list/main/all.txt) |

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
| United States | 5,228 | [countries/us.txt](countries/us.txt) |
| Indonesia | 4,762 | [countries/id.txt](countries/id.txt) |
| India | 1,621 | [countries/in.txt](countries/in.txt) |
| Canada | 1,281 | [countries/ca.txt](countries/ca.txt) |
| Mexico | 1,148 | [countries/mx.txt](countries/mx.txt) |
| Australia | 1,130 | [countries/au.txt](countries/au.txt) |
| China | 1,018 | [countries/cn.txt](countries/cn.txt) |
| Brazil | 1,005 | [countries/br.txt](countries/br.txt) |
| Japan | 855 | [countries/jp.txt](countries/jp.txt) |
| Germany | 832 | [countries/de.txt](countries/de.txt) |
| Russian Federation | 776 | [countries/ru.txt](countries/ru.txt) |
| Thailand | 660 | [countries/th.txt](countries/th.txt) |
| Philippines | 653 | [countries/ph.txt](countries/ph.txt) |
| Colombia | 631 | [countries/co.txt](countries/co.txt) |
| Vietnam | 575 | [countries/vn.txt](countries/vn.txt) |
| Singapore | 558 | [countries/sg.txt](countries/sg.txt) |
| Turkey | 551 | [countries/tr.txt](countries/tr.txt) |
| South Korea | 533 | [countries/kr.txt](countries/kr.txt) |
| Hong Kong | 529 | [countries/hk.txt](countries/hk.txt) |
| Israel | 519 | [countries/il.txt](countries/il.txt) |
| Netherlands | 512 | [countries/nl.txt](countries/nl.txt) |
| South Africa | 501 | [countries/za.txt](countries/za.txt) |
| Bangladesh | 432 | [countries/bd.txt](countries/bd.txt) |
| Spain | 410 | [countries/es.txt](countries/es.txt) |
| Taiwan | 407 | [countries/tw.txt](countries/tw.txt) |

…and 52 more in [`countries/`](countries).

## Important

- These are public proxies run by unknown third parties. Many stop working within hours. Speed and anonymity are taken from the source lists and are not guaranteed.
- Do not send passwords, payment data or anything private through them: the operator of a public proxy can see and modify unencrypted traffic.
- Use them only for lawful purposes and in line with the terms of the sites you access.

## Need stable proxies?

Proxy Radar compares paid proxy providers by price per GB or per IP, proxy type and country:

- [Residential proxies](https://proxy-radar.com/residential-proxy) · [Mobile proxies](https://proxy-radar.com/mobile-proxy) · [Datacenter proxies](https://proxy-radar.com/datacenter-proxy) · [ISP proxies](https://proxy-radar.com/isp-proxy)
- [Free proxy list with filters](https://proxy-radar.com/free-proxy) · [Proxy checker](https://proxy-radar.com/tools/proxy-checker) · [Promo codes](https://proxy-radar.com/promocodes)
