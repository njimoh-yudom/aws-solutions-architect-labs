# NexaPay Route 53 Lab

## Overview
Built a public Route 53 hosted zone for a lab domain, created A, CNAME and TXT records, tested them with dig against authoritative nameservers, then cleaned up. No real domain purchased and no real server IP used.

## Architecture
- Public hosted zone: nexapay-lab.example (Standard tier)
- Auto-created NS record: 4 Route 53 nameservers, TTL 172800
- Auto-created SOA record: TTL 900
- www A record: 192.0.2.10 (TEST-NET-1 documentation IP), TTL 300, Simple routing
- app CNAME record: www.nexapay-lab.example, TTL 300, Simple routing
- Root TXT record: "nexapay-lab", TTL 300, Simple routing
- Alias: No for all records, targets were not AWS resources

## Key Concepts
- A record maps name to IPv4 address.
- CNAME maps name to another name, subdomain only, never root domain.
- Alias maps name to AWS resource such as ALB, works at root, Route 53 tracks target IPs.
- TXT stores text for domain ownership verification and email security SPF/DKIM/DMARC.
- NS record lists authoritative nameservers. In production, copy these to registrar.
- SOA holds zone authority and timing information.
- TTL is resolver cache time in seconds. Low TTL means faster change, more queries.
- Route 53 operates at DNS level before connection. ALB operates at HTTP level after connection.
- Routing policies: Simple, Weighted, Latency, Failover, Geolocation, Geoproximity, Multivalue.

## Testing
Queried authoritative nameserver directly with dig over UDP port 53.
- www returned A 192.0.2.10, authoritative answer, NOERROR.
- app returned CNAME chain: app to www to 192.0.2.10.
- Root TXT returned "nexapay-lab".
- One nameserver was unreachable, another answered, demonstrating why Route 53 provides four nameservers.

## Cleanup
Deleted custom A, CNAME and TXT records, then deleted hosted zone. NS and SOA removed with zone. No resources left running.

## Lessons Learned
- Query authoritative server directly when lab domain is not delegated publicly.
- Type dig commands manually if paste injects bracketed-paste codes.
- Hard reload Console when lists look stale.
