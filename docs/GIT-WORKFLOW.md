# 🔧 Git Config for All Agents
# Cấu hình Git cho team Gabi agents

## 🎯 Global Settings (apply cho tất cả)

### User Identity
```bash
# Gabi sẽ yêu cầu user config này khi nào
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

### Commit Message Template
```bash
# Convention: <type>(<scope>): <subject>
# Types: feat, fix, docs, style, refactor, test, chore

git config --global commit.template "<type>(<scope>): <subject>"
```

### Branch Strategy
```bash
# Branch naming: feature/<agent>-<description>
git config --global init.defaultBranch main
```

---

## 🎯 Per-Agent Config (định nghĩa cho từng agent)

### ⚙️ Vinicius (Backend)
```bash
# Backend branch convention: backend/vinicius-<ticket-id>
# Commit prefix: backend/vinicius
```

### 🎨 Veras (Frontend)
```bash
# Frontend branch convention: frontend/veras-<ticket-id>
# Commit prefix: frontend/veras
```

### 🏛️ Nunes (Architecture)
```bash
# Architecture branch convention: arch/nunes-<ticket-id>
# Commit prefix: arch/nunes
```

### 🚀 Adauto (DevOps)
```bash
# DevOps branch convention: devops/adauto-<ticket-id>
# Commit prefix: devops/adauto
```

### 🔒 Flicker (Security)
```bash
# Security branch convention: security/flicker-<ticket-id>
# Commit prefix: security/flicker
```

---

## 📋 Commit Message Convention

### Format
```
<type>(<scope>): <subject>

<body>

<type> options:
  feat:     New feature
  fix:      Bug fix
  docs:     Documentation only
  style:    Code style changes (formatting, etc.)
  refactor: Code refactoring
  perf:      Performance improvement
  test:     Adding tests
  chore:    Maintenance tasks

<scope>: agent-name/ticket-id (optional but recommended)

Examples:
  feat(vinicius/api-001): Implement user authentication API
  fix(veras/ui-123): Fix button click handler
  docs(nunes/arch-001): Update architecture documentation
  test(flicker/security-001): Add unit tests for auth
  refactor(vinicius/db-001): Optimize query performance
```

### Example Full Message
```
feat(vinicius/api-001): Implement user authentication API

- Add JWT token generation
- Add password hashing with bcrypt
- Add login endpoint with OpenAPI spec

Closes #123
```

---

## 🔧 Git Commands Mỗi Agent Nên Biết

| Command | Mô tả | Sử dụng |
|---------|---------|----------|
| `git status` | Check thay đổi | Trước khi commit |
| `git add <files>` | Stage files | `git add .` cho tất cả |
| `git commit -m "..."` | Commit với message | Follow convention |
| `git push origin <branch>` | Push lên GitHub | Sau khi commit |
| `gh pr create` | Tạo PR | `gh pr create --title "..." --body "..."` |
| `gh pr list` | Liệt kê PRs | Để check status |
| `gh pr view <number>` | Xem chi tiết PR | Để review |
| `gh pr comment` | Comment trên PR | User/agent có thể dùng |
| `gh issue comment` | Comment trên Issue | Tất cả agents |

---

## 📝 Notes

- **GitHub CLI (gh)** đã cài & authenticated (gabi-agent)
- **Git config** cần user.name, user.email (user sẽ config)
- **Agents có thể** tự động chạy tất cả git/gh commands
- **Workflow hoàn toàn tự động** - user chỉ cần review và @mention

---

*Last updated: 2026-02-23 by Gabi*
