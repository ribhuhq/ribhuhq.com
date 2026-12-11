\# 001 – Email routing for ribhuhq.com

Date: 11 Dec 2026



\## What I did

\- Enabled Cloudflare Email Routing for ribhuhq.com

\- Verified my Gmail as the destination address

\- Created hello@, support@, security@ and agents@ – all forward to Gmail

\- Left catch-all disabled, so unknown addresses bounce

\- Added a DMARC record by hand in DNS

\- Sent a test mail from another account – it arrived



\## What each record does

\- MX: tells the internet where to deliver mail for ribhuhq.com (Cloudflare's 3 servers)

\- SPF: lists which servers may send mail as ribhuhq.com

\- DKIM: signs mail digitally so receivers can prove it is genuine

\- DMARC: tells receivers what to do with mail that fails SPF/DKIM (p=none = report only)



\## What I learned

\- DMARC is a DNS TXT record at `\_dmarc`, not part of Email Routing

\- Email Routing only receives and forwards – there is no mailbox

\- Gmail can hide mail you send to yourself, so test from another account


- Branch protection must be enforced for admins too, or the owner can bypass it
