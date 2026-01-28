# 100-days-challenge-day-32-CSP-bypass-techniques

CSP bypass techniques showed how misconfigured security headers fail.

CSP Bypass Techniques 

CSP is designed to prevent XSS and malicious script execution, but misconfigurations can make it ineffective. Most “bypasses” happen because policies are too permissive or incorrectly implemented.

1️ unsafe-inline Allowed

What Happens

If CSP allows: script-src 'unsafe-inline'

Attackers can run JavaScript directly inside HTML.

Risk

Allows: Inline <script> tags, onerror=, onclick= attributes

Defense

 Never use unsafe-inline, Use nonces or hashes instead
 
2️ Wildcard Domains (*)

What Happens

If CSP allows: script-src *

Any external domain can load scripts.

Risk

Attackers host malicious JS on their own server and load it.

Defense

Whitelist specific trusted domains only

3️ Trusted CDN Abuse

What Happens

CSP allows: script-src https://cdn.example.com

Some CDNs allow user-controlled uploads or packages.

Risk

Attackers load malicious scripts from allowed CDN paths.

Defense

 Use Subresource Integrity (SRI), Avoid open CDNs like unpkg, jsdelivr without hash checking
 
4️ JSONP Endpoints

What Happens

Some trusted domains support: callback=alert(1)

Which returns JavaScript instead of JSON.

Risk

If domain is whitelisted, attacker can inject JS via callback.

Defense

 Do not whitelist domains that support JSONP, Block script-src from API domains
 
5️ data: and blob: Sources

What Happens

If CSP allows: script-src data:

Scripts can be encoded in Base64 and executed.

Risk

Lets attackers bypass external domain restrictions.

Defense

 Never allow data: or blob: for scripts
 
6️ Predictable or Reused Nonces

What Happens

If nonce values are:

Static, Reused, Guessable

Attackers can copy the nonce and inject scripts.

Defense

 Generate random nonce per request,  Never reuse across sessions
 
7️ strict-dynamic Misuse

What Happens

If CSP trusts one script, and that script loads another, CSP may allow it automatically.

Risk

If attacker controls first script, they control everything.

Defense

 Only use strict-dynamic with trusted, static scripts
 
8️ File Upload Abuse

What Happens

If CSP allows: script-src 'self'

And file uploads go to same domain, attackers upload JS files and execute them.

Defense

 Serve uploads from a different domain, Block .js, .html, .svg uploads
 
9 frame-src / object-src Weakness

What Happens

Old plugins or iframes can be used to inject scripts indirectly.

Defense

 Disable with:
 
object-src 'none'

frame-src 'none'

Common Misconfiguration Patterns

Mistake	Risk

* in policy	Full bypass
  
unsafe-inline	XSS works

JSONP domains	Script injection

data: allowed	Encoded JS

Uploads on same domain	Script hosting

Report-only mode	No real protection

Best Practice CSP Template

Content-Security-Policy:

default-src 'none';

script-src 'self' 'nonce-RANDOM';

style-src 'self';

img-src 'self';

connect-src 'self';

object-src 'none';

base-uri 'none';

frame-ancestors 'none';

Why This Matters for VAPT & Bug Bounty

Understanding CSP bypass helps you:

Identify false sense of security, Find XSS chaining vulnerabilities, Recommend stronger defense policies

Ethical Note

Only test CSP on:

 Your own apps,  Labs (DVWA, PortSwigger, Hack The Box), Authorized bug bounty programs
 

 How Misconfigured Security Headers Fail 
 
Security headers are meant to reduce attack surface, but when they’re missing, weak, or incorrectly configured, they often create a false sense of protection rather than real security.

1️ Content-Security-Policy (CSP)

 Common Failures
 
script-src *, unsafe-inline, Allowing data: or blob:, Predictable or reused nonces, Report-Only mode in production

 Result
 
XSS still works, Attackers can load scripts from external servers, Inline JavaScript execution is possible

2️ X-Frame-Options / Frame-Ancestors

 Common Failures
 
Missing header, Using ALLOW-FROM (deprecated, ignored by browsers),CSP frame-ancestors not defined

 Result
 
Clickjacking attacks, UI redressing, Credential harvesting via hidden iframes

3️ X-Content-Type-Options

 Common Failures
 
Header not set,Incorrect value (not nosniff)

 Result
 
MIME sniffing attacks, Browsers may execute files as scripts (e.g., uploaded images running as JS)

4️ Strict-Transport-Security (HSTS)

 Common Failures
 
Not enabled, Low max-age, Missing includeSubDomains, No HTTPS redirect

 Result
 
SSL stripping,Man-in-the-middle attacks, Session hijacking over HTTP

5️ Referrer-Policy

 Common Failures
 
Not set,Using unsafe-url

 Result
 
Sensitive data leaks via URL referrer, Token/session exposure to third-party sites

6️ Permissions-Policy

 Common Failures
 
Not defined, Too permissive (e.g., camera=*, microphone=*)

 Result
 
Abuse of browser features, Privacy violations, Tracking via sensors or device APIs

7️ CORS (Access-Control Headers)

 Common Failures
 
Access-Control-Allow-Origin: *, Allowing credentials with wildcard, Reflecting attacker origin

 Result
 
Data exfiltration, Unauthorized API access, Session abuse

8️ Cache-Control

Common Failures

Missing on sensitive pages, Using public on auth responses

 Result
 
Sensitive data stored in browser or proxy caches, Session replay attacks

9️ Server Information Headers

 Common Failures
 
X-Powered-By: PHP/8.1,Server version exposed

 Result
 
Fingerprinting, Targeted exploitation based on known vulnerabilities

Real-World Impact Summary

Header	Failure	Attack Enabled

CSP	Wildcards / unsafe-inline	XSS

HSTS	Missing	MITM / SSL Strip

X-Frame-Options	Missing	Clickjacking

X-Content-Type	Missing	MIME attacks

CORS	Wildcard	Data theft

Referrer-Policy	Unsafe	Info leaks

Permissions-Policy	Open	Privacy abuse

Secure Baseline Header Set

Content-Security-Policy: default-src 'none'; script-src 'self'; object-src 'none'; frame-ancestors 'none'

Strict-Transport-Security: max-age=31536000; includeSubDomains; preload

X-Frame-Options: DENY

X-Content-Type-Options: nosniff

Referrer-Policy: strict-origin-when-cross-origin

Permissions-Policy: camera=(), microphone=(), geolocation=()

Cache-Control: no-store

Why This Matters for VAPT & Bug Bounty

Security headers are often:

First findings in security audits, High-impact low-effort fixes, Key indicators of security maturity

Ethical Reminder

Only test headers on:

Your own apps, Legal lab environments,Authorized bug bounty scopes

#CSP

#CSPBypass

#WebSecurity

#CyberSecurity

#CyberLearning

Academy: SKILLSUPRISE

Mentor: Manojkumar Koravangi



