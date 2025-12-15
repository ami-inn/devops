
# 🔧 DEVOPS — AI Prompts

Use these ready-to-copy prompts when you need AI help for debugging, configuration, or explanations. The clearer the context you provide (code + error + environment), the better the response.

---

## ✨ Quick Tips
- **Include:** the code/config file, the exact error message, steps to reproduce, and the environment (`OS`, `shell`, `tool versions`).
- **Small reproducible example:** Trim your code to the minimal case that still reproduces the issue.
- **Expected vs actual:** State what you expected to happen and what actually happened.
- **Use Markdown preview:** Press `Ctrl+Shift+V` in VS Code to preview this file.

---

## 1) Bash script — Syntax or runtime error
Copy-paste your script and the exact error message using this prompt:

```text
I have a Bash script that is failing. Here is the script:
```bash
<paste your script here>
```
When I run it I get this error:
```
<paste exact error output here>
```
Please analyze the script and the error, explain the root cause in simple terms, and provide a corrected version of the script with a short explanation of the fix. Also include a minimal test command I can run to verify the fix.
```

---

## 2) Docker Compose — Compose file error
Provide the `docker-compose.yml` and the runtime error using this prompt:

```text
I'm getting an error when running `docker compose up`. Here is my `docker-compose.yml`:
```yaml
<paste docker-compose.yml here>
```
The error I see is:
```
<paste full error output here>
```
Please explain the cause, list possible fixes (with the recommended one first), and give the exact commands to apply the fix and to re-run the stack.
```

---

## 3) Complex project — Step-by-step debugging (when tools are unfamiliar)
If a tool or component in your project is blocking progress, give context and ask for a guided debugging plan:

```text
I am troubleshooting a project that uses: <list tools, e.g. Docker, Kubernetes, Terraform, PostgreSQL, Nginx>
Describe the problem and include relevant logs or errors:
```
<paste logs/errors and a short description of what you tried>

Use this prompt:

```text
Explain what each listed tool's role is in my project, and provide a prioritized, step-by-step debugging plan to identify the root cause. If you need more info, list the exact commands or files I should run/send back.
```

---

## 4) Explain a complex concept in simple terms
Ask for a plain-language explanation and concrete examples:

```text
Explain <topic> in simple terms for an engineer who knows the basics. Include:
- A short definition
- How it works behind the scenes (high level)
- Required resources or components to set it up
- A simple real-world example and commands/configs (if applicable)

For example: "Explain Kubernetes StorageClasses in simple words. I know they provision storage dynamically but I don't understand how they work in the background. Do I need to set up additional resources? How is the storage backend created? Give details and examples."
```

---

## 🧭 Prompting Best Practices
- Be explicit about versions (e.g., `Ubuntu 22.04`, `Docker 25.0`) and environment (local VM, cloud provider).
- Paste full error output (don't paraphrase) — stack traces and exact messages matter.
- If you accept code fixes automatically, mention whether automated changes are allowed or if you want explanations only.
- Ask for a short summary and then a detailed step-by-step plan.

---

_Remember:_ The quality of the AI's output depends on the quality of your input — better inputs get better fixes.

Ctrl+Shift+V to open the Markdown preview in VS Code.

---

## 5) Kubernetes manifest / runtime error
When `kubectl apply` or pods/crashes fail, provide manifests and logs with this prompt:

```text
I have these Kubernetes manifests:
```yaml
<paste Deployment, Service, PVC, etc. here>
```
I ran:
```
kubectl apply -f <file>
kubectl describe pod <pod-name>
kubectl logs <pod-name> -c <container>
```
The error/output is:
```
<paste full `kubectl describe` and `kubectl logs` output here>
```
Please explain the likely cause, list checks I should run, and provide exact manifest fixes or `kubectl` commands to resolve it.
```

---

## 6) Terraform — Plan/apply error or state drift
Provide your `*.tf` files and the command output using this prompt:

```text
I have these Terraform files:
```hcl
<paste relevant .tf files or minimal repro>
```
When I run `terraform plan` or `terraform apply` I get:
```
<paste exact error/stack trace here>
```
Describe the root cause, whether state is inconsistent, and provide step-by-step remediation (commands to run and whether to modify state files). If there are safer alternatives (import, taint, refresh), recommend them.
```

---

## 7) CI/CD pipeline failure (GitLab CI / GitHub Actions)
Share the pipeline YAML and failing job logs with this prompt:

```text
Here is my pipeline config:
```yaml
<paste .gitlab-ci.yml or .github/workflows/*.yml>
```
The failing job is `<job-name>` and its logs show:
```
<paste full job log here>
```
Please explain the failing step, indicate whether it's environment, permission, or syntax related, and give exact fixes plus any environment or secret changes required.
```

---

## 8) Helm chart rendering / upgrade issues
When `helm install/upgrade` fails or resources render incorrectly, use:

```text
Here is my Helm chart (values.yaml and templates):
<paste values.yaml>
<briefly paste problematic templates or `helm template` output>
```
The error / unexpected behavior is:
```
<paste error or diff vs expected>
```
Please show a corrected template snippet or values change and explain why it fixes the rendering or upgrade problem.
```

---

## 9) Database query or connection problem
For SQL errors, slow queries, or connection failures use:

```text
Database type/version: <e.g. PostgreSQL 15>
Query or SQL file:
```sql
<paste query here>
```
Error/behavior seen:
```
<paste exact DB error or explain slowness>
```
Include schema or `EXPLAIN ANALYZE` output if performance related. Ask for index recommendations or query rewrite suggestions and provide the small DDL if possible.
```

---

## 10) Nginx / reverse proxy and SSL issues
When TLS or proxying fails, provide config and errors with this prompt:

```text
Nginx config (server block):
<paste server block here>

Commands run and errors:
```
nginx -t
systemctl status nginx
<paste certbot or openssl errors>
```
Describe the expected behavior and the observed issue. Ask for config corrections and commands to reload certificates safely.
```

---

## 11) `systemd` service failed to start
Provide the service unit and journal logs with this prompt:

```text
Service unit file (`/etc/systemd/system/<name>.service`):
<paste unit file here>

Command output:
```
sudo systemctl daemon-reload
sudo systemctl start <name>
sudo journalctl -u <name> --no-pager -n 200
```
Paste the journal output. Ask for root cause, service file fixes, and whether `Restart=` or `Type=` should be changed.
```

---

## 12) Linux permissions, SELinux or AppArmor problems
When file/permission issues or security profiles block access:

```text
Describe the command that fails and the file path(s).
Provide `ls -la <path>` and `getenforce` (SELinux) or `aa-status` (AppArmor) output.
Paste the exact permission/denial message.
```
Ask whether to change permissions, SELinux contexts, or AppArmor profiles and request exact commands to run (with safety notes).
```

---

## 13) Log analysis — Help me interpret logs
When you have large logs and need help finding the root cause, use this prompt:

```text
I have logs from <service> covering <time range>. Here are the important snippets or the full log:
<paste logs>
```
Ask the AI to summarize the most likely root causes, highlight error patterns, and list the top 5 timestamps/events to investigate further. If helpful, ask for regexes to filter the logs locally.
```

---

_Want more prompts?_ Tell me which tools or failure modes you see most often and I will add tailored templates.
