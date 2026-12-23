---
menu: "main"
weight: 1
---

# Private, encrypted, and secure DNS

Yet another ad/tracker/malware-blocking, no-log, and free public DNS with over one million malicious domains blocked.


## DNS over TLS (DoT)
Port 853/tcp

### Usage
```
tls://dns.repinger.com / dns.repinger.com
```

### IPv4 stamp
```
sdns://AwMAAAAAAAAACzQzLjE1Ni4wLjc4ABRkbnMucmVwaW5nZXIuY29tOjg1Mw
```

### IPv6 stamp
```
sdns://AwMAAAAAAAAAJlsyYTExOjZjNzpmMDc6MWIyOmJmMjA6ODUxNjplYWJhOjc5M2JdABRkbnMucmVwaW5nZXIuY29tOjg1Mw
```

## DNS over HTTPS/{2,3} (DoH)
Port 443/{tcp,udp}

### Usage
```
https://dns.repinger.com/dns-query
```

### IPv4 stamp
```
sdns://AgMAAAAAAAAACzQzLjE1Ni4wLjc4ABRkbnMucmVwaW5nZXIuY29tOjQ0MwovZG5zLXF1ZXJ5
```

### IPv6 stamp
```
sdns://AgMAAAAAAAAAJlsyYTExOjZjNzpmMDc6MWIyOmJmMjA6ODUxNjplYWJhOjc5M2JdABRkbnMucmVwaW5nZXIuY29tOjQ0MwovZG5zLXF1ZXJ5
```

## DNS over QUIC (DoQ)
Port 853/udp

### Usage
```
quic://dns.repinger.com
```

### IPv4 stamp
```
sdns://BAMAAAAAAAAACzQzLjE1Ni4wLjc4ABRkbnMucmVwaW5nZXIuY29tOjg1Mw
```

### IPv6 stamp
```
sdns://BAMAAAAAAAAAJlsyYTExOjZjNzpmMDc6MWIyOmJmMjA6ODUxNjplYWJhOjc5M2JdABRkbnMucmVwaW5nZXIuY29tOjg1Mw
```

## DNSCrypt
Port 5443/{tcp,udp}

### IPv4 stamp
```
sdns://AQMAAAAAAAAAEDQzLjE1Ni4wLjc4OjU0NDMgrfFIk8GFTKUXukjgHYLfsMEUwIUIelRe2UeeY55MyZggMi5kbnNjcnlwdC1jZXJ0LmRucy5yZXBpbmdlci5jb20
```

### IPv6 stamp
```
sdns://AQMAAAAAAAAAK1syYTExOjZjNzpmMDc6MWIyOmJmMjA6ODUxNjplYWJhOjc5M2JdOjU0NDMgrfFIk8GFTKUXukjgHYLfsMEUwIUIelRe2UeeY55MyZggMi5kbnNjcnlwdC1jZXJ0LmRucy5yZXBpbmdlci5jb20
```

## Why no *plain* DNS?

Mainly due to [transparent DNS proxies](https://dnsleaktest.com/what-is-transparent-dns-proxy.html); a simple trick that will workaround the issue is to change the serving-port other than 53/{tcp,udp}.

Even with the aforementioned workaround, incoming and outcoming DNS queries are **still unencrypted** and anyone with the ability can see what you're up to effortlessly. Sending unencrypted queries to a third-party DNS service defeats the whole purpose of secure DNS.
