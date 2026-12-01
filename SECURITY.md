# Security Policy

> This project follows the [Zairakai Global Security Policy][handbook-security].  
> Please refer to it for standard protections, response timeline, and contact information.

---

## Reporting Vulnerabilities

| Channel | Description | Contact / Link |
| :--- | :--- | :--- |
| **GitLab Issues** | For non-sensitive issues (bugs, public vulnerabilities). | [Open Issue][issues] |
| **Service Desk** | Preferred channel for sensitive reports. | `contact-project+zairakai-dependency-policy-88065828-issue-@incoming.gitlab.com` |
| **Email** | Alternative secure contact. | `security@the-white-rabbits.fr` |

Please **do not disclose vulnerabilities publicly** until they have been reviewed.

---

## Security Features

### Protection Layers

| Layer | Security Protection |
| :--- | :--- |
| **Validation** | The job `policy:validate` checks the shape of the files on every merge request. |
| **Signed commits** | The commits of the automation and of the maintainer are signed. |

---

## Security Scope

`dependency-policy` holds data, two JSON files read by the update tools of the group (`node.json` and `php.json`):

- an entry stops a package from being updated, whatever the kind of update, the fix of an advisory included: each entry has a reason and, when it can be, a condition that lifts it
- if a file cannot be read, the update tools stop instead of updating blindly
- the repository holds no code that runs in your application and no secret

---

[handbook-security]: https://gitlab.com/zairakai/handbook/-/blob/main/SECURITY.md
[issues]: https://gitlab.com/zairakai/dependency-policy/-/issues
