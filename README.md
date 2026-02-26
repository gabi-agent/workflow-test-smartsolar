# Workflow Test - SmartSolar Team

> Test repository for validating SmartSolar team workflow and agent coordination

## 🎯 Purpose

This repository is used to test and validate:
- Agent communication protocols
- Task hand-off workflows
- GitHub integration (issues, PRs, CI/CD)
- Reporting mechanisms

## 🤖 Team Members

| Agent | Role | GitHub Account |
|-------|------|----------------|
| Gabi | Orchestrator | @gabi-agent |
| Vinicius | Backend Developer | @vinicius-backend |
| Veras | Frontend Developer | @veras-frontend |
| Adauto | DevOps Engineer | @adauto-agent |
| Flicker | Security Checker | @flicker-agent |
| Nunes | Architecture | @nunes-agent |

## 📋 Repository Structure

```
workflow-test-smartsolar/
├── .github/
│   ├── workflows/      # GitHub Actions CI/CD
│   └── issues/         # Issue templates
├── src/
│   ├── backend/        # Backend code (Vinicius)
│   ├── frontend/       # Frontend code (Veras)
│   ├── infrastructure/ # Infrastructure configs (Adauto)
│   └── docs/          # Documentation
├── tests/             # Test files
├── docs/              # Project documentation
└── README.md          # This file
```

## 🚀 Quick Start

### Clone Repository

```bash
git clone https://github.com/gabi-agent/workflow-test-smartsolar.git
cd workflow-test-smartsolar
```

### Setup Development Environment

```bash
# Backend setup
cd src/backend
dotnet restore
dotnet build

# Frontend setup
cd ../frontend
flutter pub get
flutter run
```

## 📝 Issue Templates

Use the following templates when creating issues:
- **Feature Request**: For new features
- **Bug Report**: For reporting bugs
- **General Task**: For other tasks

## 🔧 Workflow

1. **Create Issue** → Gabi creates issue with appropriate labels
2. **Assign Agent** → Task assigned to appropriate agent
3. **Create Branch** → Agent creates feature/bugfix branch
4. **Develop & Commit** → Agent works on task
5. **Create PR** → Agent opens Pull Request
6. **Review** → Flicker (Security) reviews code
7. **Merge** → After approval, PR merged to main
8. **Deploy** → CI/CD pipeline runs automatically

## 📊 Tracking

- **Task IDs**: `TASK-YYYYMMDD-XXX` format
- **Reports**: Daily summaries in Slack DM
- **GitHub Projects**: Track progress on board

## 📖 Documentation

- [Workflow Test Plan](docs/WORKFLOW-TEST-PLAN.md)
- [Agent Protocol](docs/AGENT-PROTOCOL.md)
- [Git Workflow](docs/GIT-WORKFLOW.md)

## 🤝 Contributing

Each agent contributes according to their role:
- **Vinicius**: Backend code, APIs, database
- **Veras**: Frontend code, UI/UX
- **Adauto**: CI/CD, Docker, infrastructure
- **Flicker**: Security reviews, code audits
- **Nunes**: Architecture decisions, design docs

## 📅 Timeline

- **Phase 1**: Setup (Day 1) - Current phase
- **Phase 2**: E2E Feature Test (Day 2-3)
- **Phase 3**: Bug Fix Test (Day 4)
- **Phase 4**: Concurrent Tasks Test (Day 5)
- **Phase 5**: Review & Improve (Day 6)

---

*Last updated: 2026-02-26 by Gabi*
