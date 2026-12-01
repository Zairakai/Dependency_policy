# Contributing

> This project follows the [Zairakai Global Contributing Guide][handbook-contributing].  
> Please read it before contributing. The sections below document project-specific workflow.
> Questions and bugs: [open an issue][issues].

---

## Development Workflow

| Step | Command / Action | Description |
| :--- | :--- | :--- |
| **1. Branch** | `git checkout -b feature/#TICKET-name` | Create a branch from `main`, the only long-lived branch (the tools read it live). |
| **2. Change** | `node.json` or `php.json` | Add, change or remove an entry: `package`, `reason`, `since` and, if it can be, `unblock`. |
| **3. Check** | `policy:validate` | The pipeline checks the shape of the files on the merge request. |
| **4. Commit** | `git commit -m "feat(policy): #TICKET subject"` | Use [Conventional Commits][git-rules] format, signed. |
| **5. Push** | `git push origin feature/#TICKET-name` | Push and open a Merge Request to `main`. |

---

## Types of Contributions

| Type | Guidelines |
| :--- | :--- |
| **Hold a package** | Add an entry with the real cause in one sentence, the day (`since`) and, when it can be, the condition that lifts it (`unblock`). |
| **Lift a block** | Remove the entry. The scheduled job opens this request by itself when the `unblock` condition is met. |
| **Another tool** | Another file (bash, docker...) can be added for another tool: say which tool reads it. |

---

## Checking by hand

The job installs `@zairakai/js-dev-tools` and runs its `policy-validate` command. To run the same check on your computer, in the Node image of the group:

```bash
npm install --no-save @zairakai/js-dev-tools@latest
node node_modules/@zairakai/js-dev-tools/scripts/update-dependencies.mjs policy-validate
```

---

[handbook-contributing]: https://gitlab.com/zairakai/handbook/-/blob/main/CONTRIBUTING.md
[git-rules]: https://gitlab.com/zairakai/handbook/-/blob/main/policies/git-rules.md
[issues]: https://gitlab.com/zairakai/dependency-policy/-/issues
