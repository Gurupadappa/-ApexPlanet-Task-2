# Google Dorking – Search Engine Reconnaissance

## 1. What is Google Dorking?
Google Dorking is a reconnaissance technique that uses advanced Google search operators to find specific information available on publicly indexed webpages.

## 2. Why is Google Dorking Used?
- Discover publicly accessible webpages.
- Identify exposed documents.
- Find information indexed by search engines.
- Discover website directories and resources.
- Identify accidental information exposure.
- Support passive reconnaissance.

## 3. Installation

Google Dorking does not require installation. It can be performed directly using Google Search.

Website: https://www.google.com

## 4. Basic Commands (Search Queries) and Their Description

Replace `example.com` with an authorized test domain.

| No. | Search Query | Description |
|---|---|---|
| 1 | `site:example.com` | Finds indexed pages from a domain. |
| 2 | `site:example.com filetype:pdf` | Finds indexed PDF documents. |
| 3 | `site:example.com filetype:docx` | Finds indexed Word documents. |
| 4 | `site:example.com filetype:xlsx` | Finds indexed Excel documents. |
| 5 | `site:example.com intitle:login` | Finds pages with login in the title. |
| 6 | `site:example.com inurl:admin` | Finds URLs containing admin. |
| 7 | `site:example.com inurl:blog` | Finds blog-related URLs. |
| 8 | `site:example.com intext:contact` | Finds pages containing contact. |
| 9 | `site:example.com intitle:about` | Finds pages with about in the title. |
| 10 | `site:example.com filetype:txt` | Finds indexed text files. |
| 11 | `site:example.com -www` | Excludes results containing www. |
| 12 | `site:example.com "privacy policy"` | Finds pages containing an exact phrase. |
| 13 | `site:example.com inurl:careers` | Finds career-related pages. |
| 14 | `site:example.com filetype:pptx` | Finds indexed PowerPoint files. |
| 15 | `site:example.com intitle:documentation` | Finds documentation pages. |

## 5. Information That Can Be Collected
- Publicly indexed webpages.
- Public documents and files.
- Website subpages.
- Login and administrative page locations.
- Public documentation.
- Website directory references.
- Organization-related information.
- Accidentally exposed public resources.

## 6. Analysis and Findings

Analyze the search results:

1. Identify publicly indexed website resources.
2. Examine whether sensitive information is unintentionally exposed.
3. Identify publicly accessible documents.
4. Review indexed administrative and login pages.
5. Check whether unnecessary information is available through search engines.

**Findings:**
- Search engines can reveal more website information than expected.
- Publicly indexed documents may contain sensitive business information.
- Proper access controls are important even when pages are difficult to discover.
- Search indexing does not automatically mean a resource is vulnerable.

## 7. Security Recommendations
- Avoid publishing confidential documents.
- Restrict access to sensitive resources.
- Review publicly indexed website content.
- Remove unnecessary sensitive information.
- Use appropriate robots and indexing controls.
- Regularly audit publicly accessible resources.

## 8. Conclusion

Google Dorking is a useful passive reconnaissance technique. It helps security professionals understand what information about a website is publicly discoverable through search engines.

**Disclaimer:** Use these