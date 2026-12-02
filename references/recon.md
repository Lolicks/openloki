# Recon - passive footprint first

Goal: turn a name into a complete, ranked host list without touching the target yet. Passive until you have anchors, then active on a small set.

## Anchor the org

```bash
whois example.com                     # registrant, dates, NS
dig +short NS example.com; dig +short MX example.com; dig +short TXT example.com
curl -s https://bgp.he.net/AS<asn>    # or: amass intel -org "Company Name"
```

MX/NS hosts, ASN ranges, and TXT records (`SPF include:`, `MS=`, `google-site-verification`) reveal third-party providers, mail providers, and sometimes CIDRs. Record every CIDR in SCOPE.md before scanning.

## Subdomain enumeration (in this order)

```bash
subfinder -d example.com -all -recursive -o raw/subs.txt
amass enum -passive -d example.com -o raw/amass.txt
curl -s "https://crt.sh/?q=%25.example.com&output=json" | jq -r '.[].name_value' | sort -u >> raw/crtsh.txt
```

Also: dnsx brute with a strong wordlist, permutation tools (`alterx`, `dnsgen`) on high-value names. Merge, dedupe, resolve:

```bash
cat raw/subs.txt | sort -u | dnsx -silent -a -resp -o raw/resolved.txt
```

Only resolved hosts belong in scope.

## Favicon / tech pivoting

Same favicon hash = same product on other hosts (`httpx -favicon`). Reverse-IP and reverse-whois via Shodan/Censys/SecurityTrails API catch hosts outside the subdomain list.

## Live probing

```bash
httpx -l raw/resolved.txt -silent -sc -title -tech-detect -cdn -o raw/live.txt
```

Drop CDN edges from deep testing; note them. Group live hosts by tech and title - that is your attack map.

## Dorking

```
site:example.com -www filetype:pdf|docx|xlsx|sql|env
site:example.com inurl:admin|login|api|dev|staging|test
"example.com" password|secret|api_key
```

Shodan: `ssl:"example.com"`, `org:"Company"`, `http.favicon.hash:<hash>`. Censys the same way. Filter for products worth testing (Jenkins, Grafana, GitLab, Confluence, vCenter, ESXi, Citrix, VPN appliances).

## Leak / source recon

```bash
trufflehog github --org=<org> --results=verified
gitleaks detect --source . -v
# manual: search org for .env, config.php, terraform.tfstate, id_rsa
git log -p --all | grep -iE 'password|secret|token'
```

Commit history is gold; deleted files still live in history.

## Wayback / JS recon

```bash
waybackurls example.com | tee raw/wayback.txt | grep -E '\.js$' | sort -u > raw/js.txt
gau example.com >> raw/wayback.txt
```

Extract endpoints and params from wayback and JS (LinkFinder, `nuclei -t exposures/`). Old paths are often still live and unauthenticated.

## Cloud footprint

```bash
cloud_enum -k companyname
# bucket guessing: companyname, companyname-dev, companyname-backup, companyname-prod
aws s3 ls s3://bucket --no-sign-request
```

Open buckets are instant wins.

## Hand off

Write `raw/attack-map.md`: hosts grouped by tech, ranked by likelihood (dev/staging/old panels/admin first). Then `references/web.md`, `references/network.md` or `references/identity.md` per host type.
