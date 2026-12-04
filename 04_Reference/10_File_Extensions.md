

# Gobuster Master Academy

# 04 — Reference

# Reference 10 — File Extensions

---

## Reference Information

**Reference Number:** 10

**Category:** Directory and File Enumeration  
**Difficulty:** Beginner  
**Estimated Reading Time:** 10–15 minutes  
**Tool:** Gobuster  
**Mode:** Directory Mode  
**Reference Type:** Technical Reference

---

# Table of Contents

1. Introduction
2. What Are File Extensions?
3. Why File Extensions Matter
4. Common Web File Extensions
5. Technology-Specific Extensions
6. Using Extensions with Gobuster
7. Practical Examples
8. Choosing the Right Extensions
9. Common Mistakes
10. Security Considerations
11. Quick Reference Table
12. References

---

# 1. Introduction

File extensions are an important part of web content discovery.

During directory and file enumeration, a web server may expose files with extensions such as:

- `.php`
- `.html`
- `.js`
- `.json`
- `.xml`
- `.bak`
- `.zip`
- `.config`

Gobuster can append specified extensions to every word in a wordlist. This helps identify files that would otherwise remain undiscovered.

For example, a wordlist containing:

```text
admin
login
config
backup
```

Can be combined with extensions to generate requests such as:

```text
admin.php
admin.html
login.php
login.json
config.php
config.xml
backup.zip
backup.bak
```

Understanding which extensions to test makes enumeration more efficient.

---

# 2. What Are File Extensions?

A file extension is the suffix after the final period in a filename.

Examples:

| Filename | Extension |
|---|---|
| `index.php` | `.php` |
| `login.html` | `.html` |
| `app.js` | `.js` |
| `config.json` | `.json` |
| `backup.zip` | `.zip` |
| `database.sql` | `.sql` |

In web applications, extensions can provide clues about:

- Server-side technologies
- Client-side resources
- API endpoints
- Configuration files
- Backup files
- Archived content
- Development artifacts

**Important:** An extension alone does not prove how a file is processed. Server configuration determines the actual behavior.

---

# 3. Why File Extensions Matter

Directory enumeration without extensions may miss important files.

Consider a wordlist containing:

```text
login
admin
config
```

A scan without extensions might discover:

```text
/admin/
```

But it may not discover:

```text
/login.php
/config.json
/admin.html
```

Adding extensions expands the search space.

This is particularly useful when:

- The application uses extension-based routing.
- Important files are stored directly in web directories.
- Configuration or backup files are exposed.
- The application uses legacy technologies.
- The wordlist contains filenames without extensions.

---

# 4. Common Web File Extensions

## 4.1 HTML and Web Documents

| Extension | Description |
|---|---|
| `.html` | HTML document |
| `.htm` | Alternative HTML extension |
| `.shtml` | Server Side Includes HTML |
| `.xhtml` | XHTML document |

Example targets:

```text
index.html
login.html
admin.htm
```

## 4.2 Server-Side Extensions

| Extension | Common Technology |
|---|---|
| `.php` | PHP |
| `.asp` | Classic ASP |
| `.aspx` | ASP.NET Web Forms |
| `.ashx` | ASP.NET HTTP Handler |
| `.asmx` | ASP.NET Web Service |
| `.jsp` | JavaServer Pages |
| `.jspx` | XML-based JSP |
| `.cgi` | Common Gateway Interface |
| `.pl` | Perl |
| `.py` | Python-related scripts |
| `.rb` | Ruby-related scripts |

These extensions may reveal clues about the application's server-side stack.

However, modern frameworks frequently use extensionless routes.

## 4.3 JavaScript and Frontend Resources

| Extension | Description |
|---|---|
| `.js` | JavaScript |
| `.mjs` | JavaScript module |
| `.css` | Stylesheet |
| `.map` | Source map |
| `.json` | JSON data |

Example filenames:

```text
app.js
main.css
bundle.js
app.js.map
config.json
```

Source maps may expose original source filenames and development information.

## 4.4 API and Data Extensions

| Extension | Description |
|---|---|
| `.json` | JSON data |
| `.xml` | XML document |
| `.yaml` | YAML data |
| `.yml` | YAML data |
| `.csv` | Comma-separated values |
| `.txt` | Plain text |
| `.rss` | RSS feed |
| `.atom` | Atom feed |

These files may expose API responses, metadata, application data, or configuration information.

## 4.5 Configuration Extensions

| Extension | Description |
|---|---|
| `.config` | Configuration file |
| `.ini` | Initialization file |
| `.env` | Environment variables |
| `.properties` | Java-style properties |
| `.conf` | Configuration file |
| `.xml` | XML configuration or data |

Examples:

```text
web.config
app.config
settings.ini
.env
database.properties
```

Configuration files can contain sensitive information. Only inspect files on systems you are authorized to test.

## 4.6 Backup and Temporary Extensions

| Extension | Description |
|---|---|
| `.bak` | Backup |
| `.old` | Older version |
| `.backup` | Backup copy |
| `.orig` | Original file |
| `.save` | Saved copy |
| `.tmp` | Temporary file |
| `.swp` | Editor swap file |
| `.log` | Log file |
| `.disabled` | Disabled file |

Examples:

```text
config.php.bak
index.html.old
database.sql
settings.ini.save
```

Backup files can accidentally expose source code or sensitive data.

## 4.7 Archive and Database Extensions

| Extension | Description |
|---|---|
| `.zip` | ZIP archive |
| `.tar` | TAR archive |
| `.gz` | Gzip archive |
| `.7z` | 7-Zip archive |
| `.rar` | RAR archive |
| `.sql` | SQL script or database dump |
| `.db` | Database file |
| `.sqlite` | SQLite database |
| `.sqlite3` | SQLite database |

These extensions are useful when checking for accidentally exposed archives or database-related files.

---

# 5. Technology-Specific Extensions

Extensions can help identify likely application technologies.

| Technology | Potential Extensions |
|---|---|
| PHP | `.php`, `.phtml`, `.phar` |
| ASP.NET | `.aspx`, `.ashx`, `.asmx`, `.config` |
| Classic ASP | `.asp` |
| Java | `.jsp`, `.jspx`, `.do`, `.action` |
| Python | `.py` |
| Ruby | `.rb` |
| JavaScript | `.js`, `.mjs` |

These are indicators, not definitive technology fingerprints.

For example, an ASP.NET application may use extensionless MVC routes rather than exposing `.aspx` files.

---

# 6. Using Extensions with Gobuster

Gobuster Directory Mode supports extension enumeration through:

```bash
-x, --extensions
```

The option accepts a comma-separated list of extensions.

General syntax:

```bash
gobuster dir -u TARGET -w WORDLIST -x EXTENSIONS
```

Example:

```bash
gobuster dir -u http://target.local -w common.txt -x php,html,txt
```

Gobuster combines each word with the specified extensions.

Given:

```text
admin
login
config
```

And:

```text
php,html,txt
```

Possible requests include:

```text
/admin.php
/admin.html
/admin.txt

/login.php
/login.html
/login.txt

/config.php
/config.html
/config.txt
```

**Note:** Gobuster's extension behavior and accepted syntax should always be verified against the installed version's help output.

Check:

```bash
gobuster dir --help
```

---

# 7. Practical Examples

The following examples are intended for authorized lab environments.

## Example 1 — Basic PHP Enumeration

```bash
gobuster dir -u http://target.local -w common.txt -x php
```

Purpose:

- Search for PHP files.
- Identify extension-based application endpoints.
- Discover potentially overlooked pages.

## Example 2 — Multiple Web Extensions

```bash
gobuster dir -u http://target.local -w common.txt -x php,html,htm,txt
```

Purpose:

- Test several common web document extensions.
- Expand filename discovery.
- Compare results across extensions.

## Example 3 — Configuration and Data Files

```bash
gobuster dir -u http://target.local -w common.txt -x json,xml,config,ini
```

Purpose:

- Identify potentially exposed data and configuration files.
- Discover application metadata.
- Investigate unexpected responses.

## Example 4 — Backup File Enumeration

```bash
gobuster dir -u http://target.local -w common.txt -x bak,old,backup,orig
```

Purpose:

- Search for backup naming patterns.
- Identify accidentally exposed older files.
- Detect possible deployment leftovers.

## Example 5 — Combined Enumeration

```bash
gobuster dir -u http://target.local -w common.txt -x php,html,js,json,txt,bak,old
```

Purpose:

- Perform broader file discovery.
- Compare different file categories.
- Identify interesting results for manual verification.

**Operational note:** More extensions generate more HTTP requests. Start with a focused list and expand it when evidence supports doing so.

---

# 8. Choosing the Right Extensions

Do not blindly use every extension in every scan.

Choose extensions based on the target's observed technology and behavior.

| Target Observation | Extensions to Consider |
|---|---|
| PHP application | `php`, `phtml` |
| ASP.NET application | `aspx`, `ashx`, `asmx`, `config` |
| Java application | `jsp`, `jspx`, `do`, `action` |
| Static website | `html`, `htm`, `js`, `css` |
| JSON-based API | `json`, `xml` |
| Possible exposed backups | `bak`, `old`, `backup`, `orig` |
| Possible database exports | `sql`, `db`, `sqlite` |

## Recommended Enumeration Strategy

1. Identify the likely technology.
2. Select a small extension list.
3. Run a focused Gobuster scan.
4. Review interesting responses.
5. Expand the extension list when necessary.
6. Validate findings manually.

This approach reduces unnecessary requests and makes results easier to analyze.

---

# 9. Common Mistakes

## 9.1 Using Too Many Extensions

Testing dozens of extensions increases the number of requests.

**Improvement:** Start with technology-specific extensions.

## 9.2 Assuming an Extension Proves Technology

A `.php` filename does not guarantee that PHP is executing the file.

**Improvement:** Validate findings using response behavior and other evidence.

## 9.3 Ignoring Extensionless Routes

Many modern frameworks use routes such as:

```text
/login
/dashboard
/api/users
```

**Improvement:** Perform directory enumeration without extensions as well.

## 9.4 Ignoring False Positives

Some servers return identical responses for nonexistent files.

**Improvement:** Compare response status, length, content, and application behavior.

## 9.5 Forgetting Case Sensitivity

Some server environments distinguish between:

```text
config.php
Config.php
CONFIG.PHP
```

**Improvement:** Consider case sensitivity when results or application behavior suggest it matters.

## 9.6 Treating Every Backup Filename as Vulnerable

A discovered backup file is not automatically a security vulnerability.

**Improvement:** Confirm whether the file is accessible and whether its contents expose sensitive information.

---

# 10. Security Considerations

File extension enumeration can reveal information that helps assess web application exposure.

Potential security issues include:

- Exposed configuration files
- Public database dumps
- Source code backups
- Debugging artifacts
- JavaScript source maps
- Temporary files containing sensitive data
- Old application versions

During an authorized assessment:

1. Record the discovered path.
2. Verify whether it is accessible.
3. Determine whether the response contains sensitive information.
4. Avoid downloading or modifying data unnecessarily.
5. Document the impact and evidence.
6. Report findings through the approved process.

Never access, download, or disclose sensitive data without authorization.

---

# 11. Quick Reference Table

| Category | Extensions |
|---|---|
| HTML | `html`, `htm`, `xhtml` |
| PHP | `php`, `phtml`, `phar` |
| ASP.NET | `aspx`, `ashx`, `asmx`, `config` |
| Java | `jsp`, `jspx`, `do`, `action` |
| Frontend | `js`, `mjs`, `css`, `map` |
| Data | `json`, `xml`, `csv`, `txt` |
| Configuration | `config`, `ini`, `env`, `conf` |
| Backup | `bak`, `old`, `backup`, `orig`, `save` |
| Archive | `zip`, `tar`, `gz`, `7z`, `rar` |
| Database | `sql`, `db`, `sqlite`, `sqlite3` |
| Logs and temporary | `log`, `tmp`, `swp` |

## Essential Command

```bash
gobuster dir -u http://target.local -w common.txt -x php,html,txt
```

## Help Command

```bash
gobuster dir --help
```

---

# 12. References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Documentation](https://github.com/OJ/gobuster#readme)
- [SecLists — Web Content Discovery](https://github.com/danielmiessler/SecLists/tree/master/Discovery/Web-Content)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>04 — Reference</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

