# Mediroza General Hospital -- Web Application Penetration Test

> **Cybersecurity Portfolio Project \| Networkwalks -- Week 4 \|
> December 2026**

A black-box web application penetration testing assessment conducted as
an authorised training engagement. The project focused on identifying
weaknesses in a hospital website's public-facing pages, patient portal,
and staff portal, then documenting their impact and recommending
remediation.

## Project Overview

The assessment was performed from an external, unauthenticated
perspective within the agreed scope. It followed a standard penetration
testing workflow:

1.  Reconnaissance and footprinting
2.  Enumeration and attack-surface mapping
3.  Controlled vulnerability validation
4.  Post-exploitation impact assessment
5.  Risk rating and reporting
6.  Remediation recommendations

## Scope and Environment

  Item                  Details
  --------------------- -------------------------------------------------
  Client                Mediroza General Hospital (training engagement)
  Assessment type       Black-box web application penetration test
  Testing perspective   External and unauthenticated
  Testing period        30 November -- 2 December 2026
  Environment           Kali Linux 2026.3 running in VirtualBox
  Browser               Firefox
  Author                Bungei Ian
  Role                  Cybersecurity Intern, Batch B084
  Programme             Cybersecurity -- Networkwalks

Testing was limited to the authorised target and agreed rules of
engagement. Social engineering, denial-of-service testing, and testing
outside the approved scope were excluded.

## Tools Used

  -----------------------------------------------------------------------
  Tool                                Purpose
  ----------------------------------- -----------------------------------
  `whois`, `nslookup`                 Domain registration and DNS
                                      reconnaissance

  `dnsrecon`                          DNS record enumeration

  `whatweb`, `curl`                   Technology fingerprinting and HTTP
                                      inspection

  `wafw00f`                           Web application firewall detection

  `gobuster`                          Directory and file enumeration

  `pdfcrack`, `qpdf`, `pdf2john`,     Controlled assessment of PDF
  `john`                              password protection
  -----------------------------------------------------------------------

## Key Findings

The assessment identified several security weaknesses. The following is
a sanitised, high-level summary; sensitive records, credentials, patient
details, and exploit evidence are intentionally excluded.

  -----------------------------------------------------------------------
  Finding                             Risk
  ----------------------------------- -----------------------------------
  SQL injection in the patient portal **Critical**
  authentication flow                 

  Publicly accessible legacy database **Critical**
  backup                              

  Weak PDF document password          **High**
  protection                          

  Username enumeration in the patient **Medium**
  login flow                          

  Directory listing enabled in        **Medium**
  sensitive web directories           

  Missing CSRF protections on login   **Low**
  forms                               
  -----------------------------------------------------------------------

### Impact Summary

The combined weaknesses could expose confidential patient information
and sensitive staff and organisational records. The report demonstrates
how seemingly separate issues---unsafe input handling, exposed backup
files, directory listing, and weak document passwords---can be chained
to create a much more serious security risk.

## Recommendations

The report proposed the following remediation actions:

-   Use parameterised queries or prepared statements throughout the
    application.
-   Remove database backups and other sensitive files from the public
    web root.
-   Disable directory listing on web directories.
-   Encrypt backups at rest and restrict access to authorised
    administrators.
-   Use strong, unique passwords or secure one-time links for protected
    documents.
-   Return generic authentication errors to reduce username enumeration.
-   Add CSRF protection to forms where appropriate.
-   Conduct a broader source-code review of the custom CMS.
-   Perform a follow-up penetration test after remediation.

## What I Learned

Through this engagement, I gained practical experience in:

-   Performing external reconnaissance and DNS enumeration.
-   Mapping a web application's attack surface.
-   Identifying and validating common web application security
    weaknesses.
-   Understanding the security impact of exposed backups and
    misconfigured directories.
-   Assessing document password protection in an authorised lab context.
-   Assigning risk levels based on likelihood and impact.
-   Writing a structured penetration testing report with evidence and
    remediation guidance.

## Deliverable

The primary deliverable for this project was a formal penetration
testing report containing the scope, methodology, findings, risk
ratings, evidence, and remediation recommendations.

**Note:** The original report is marked confidential and contains
sensitive information. It should not be uploaded to a public repository.
Publish only a reviewed, sanitised version if you have permission to
share it.

## Ethical and Legal Notice

This project was completed as an authorised educational engagement. The
techniques described are for learning and defensive security assessment
only. Never test, access, or attempt to exploit systems without explicit
written authorisation from the system owner.

------------------------------------------------------------------------

**Author:** Bungei Ian\
**Role:** Cybersecurity Intern -- Batch B084\
**Programme:** Networkwalks Cybersecurity\
**Project:** Week 4 -- Web Application Penetration Testing
