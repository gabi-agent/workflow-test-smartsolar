# Workflow Test Plan - SmartSolar Team

_Thiết lập bởi Gabi - 2026-02-26_

---

## 🎯 Mục tiêu

Test thử toàn bộ luồng workflow của team SmartSolar để đảm bảo:
1. Communication giữa các agents hoạt động mượt mà
2. Task hand-off hiệu quả
3. Reporting protocol hoạt động đúng
4. GitHub integration (issues, PRs) hoạt động ổn định

---

## 👥 Team Members

| Agent | Role | Specialization |
|-------|------|----------------|
| Gabi | Orchestrator | Task coordination, reporting |
| Vinicius | Backend Developer | ASP.NET Core, EF Core, API |
| Veras | Frontend Developer | Flutter, UI/UX |
| Adauto | DevOps Engineer | CI/CD, Docker, Infrastructure |
| Flicker | Security Checker | Code review, security audit |
| Nunes | Architecture | System design, decisions |

---

## 📋 Test Scenarios

### Scenario 1: End-to-End Feature Development
**Mục tiêu:** Test luồng từ task assignment đến deployment

**Steps:**
1. Gabi nhận yêu cầu feature mới từ user
2. Gabi phân tích và assign task cho agent phù hợp
3. Agent nhận task và implement
4. Code review bởi Flicker (Security)
5. PR mở trên GitHub
6. Review comments xử lý
7. Merge vào main
8. CI/CD chạy (Adauto)
9. Deploy và verify

**Expected Outcome:**
- Mỗi agent hiểu role và trách nhiệm
- Communication rõ ràng
- No context loss giữa hand-offs

---

### Scenario 2: Bug Fix Workflow
**Mục tiêu:** Test luồng xử lý bug

**Steps:**
1. Bug report từ user/tester
2. Gabi tạo GitHub issue
3. Assign cho agent phù hợp
4. Diagnose và fix
5. Test và verify
6. PR và review
7. Merge

**Expected Outcome:**
- Bug được track và fixed timely
- Root cause analysis được ghi lại

---

### Scenario 3: Concurrent Tasks
**Mục tiêu:** Test khả năng xử lý nhiều task cùng lúc

**Steps:**
1. Kích hoạt 3-4 task song song
2. Mỗi task assign cho agents khác nhau
3. Monitor progress của từng task
4. Verify no conflicts hoặc resource contention

**Expected Outcome:**
- Không có deadlock hoặc context bloat
- Các agents hoạt động độc lập nhưng coordinated

---

## 🗂️ GitHub Repository Setup

### Repo Structure

```
workflow-test/
├── .github/
│   ├── workflows/          # GitHub Actions CI/CD
│   ├── issues/             # Issue templates
│   └── project/            # GitHub Projects v2
├── src/
│   ├── backend/            # Vinicius domain
│   ├── frontend/           # Veras domain
│   ├── infrastructure/     # Adauto domain
│   └── docs/               # Documentation
├── tests/
├── docs/
│   ├── AGENT-PROTOCOL.md
│   ├── REPORTING-PROTOCOL.md
│   └── GIT-WORKFLOW.md
└── README.md
```

### Labels

| Label | Color | Purpose |
|-------|-------|---------|
| `task` | 🟢 | General task |
| `bug` | 🔴 | Bug report |
| `feature` | 🟠 | New feature |
| `security` | 🟣 | Security-related |
| `deployment` | 🔵 | DevOps/CI/CD |
| `architecture` | 🟤 | Design decisions |
| `urgent` | ⚠️ | High priority |
| `in-progress` | 🚧 | Currently being worked |
| `review-needed` | 👀 | Awaiting review |
| `blocked` | 🛑 | Blocked waiting |

### Issue Templates

#### 1. Feature Request Template

```markdown
---
name: Feature Request
about: Đề xuất feature mới
title: '[FEATURE] <title>'
labels: 'feature'
assignees: ''
---

## Mô tả
[Description của feature]

## Requirements
- [ ] Requirement 1
- [ ] Requirement 2

## Agent assign
[@vinicius] [@veras] [@adauto] [@flicker] [@nunes]
```

#### 2. Bug Report Template

```markdown
---
name: Bug Report
about: Báo cáo lỗi
title: '[BUG] <title>'
labels: 'bug,urgent'
assignees: ''
---

## Mô tả lỗi
[Bug description]

## Steps to reproduce
1. Step 1
2. Step 2

## Expected behavior
[Expected behavior]

## Actual behavior
[Actual behavior]

## Agent assign
[@vinicius] [@veras] [@flicker]
```

---

## 📊 Tracking & Reporting

### Task ID Format

Format: `TASK-YYYYMMDD-XXX`

Ví dụ: `TASK-20260226-001`

### Reporting Structure

Mỗi agent sẽ:
1. Nhận task từ Gabi với `task_id`
2. Update status vào Mem0 với metadata:
   ```json
   {
     "task_id": "TASK-20260226-001",
     "agent": "vinicius",
     "status": "in-progress",
     "progress": 50,
     "notes": "Implementing API endpoint"
   }
   ```
3. Gửi report định kỳ (2 tiếng/lần)
4. Gửi final report khi complete

### Daily Summary

Gabi sẽ tổng hợp vào:
- GitHub Issue (summary của ngày)
- Slack DM (daily report cho user)
- Mem0 (`agent-daily-reports`)

---

## 🧪 Execution Plan

### Phase 1: Setup (Day 1)
- [ ] Create GitHub repo
- [ ] Setup issues templates
- [ ] Create labels
- [ ] Setup GitHub Projects v2 board
- [ ] Document repo structure

### Phase 2: Scenario 1 - E2E Feature (Day 2-3)
- [ ] Assign feature task
- [ ] Execute workflow
- [ ] Monitor và collect issues
- [ ] Document lessons learned

### Phase 3: Scenario 2 - Bug Fix (Day 4)
- [ ] Simulate bug report
- [ ] Execute bug fix workflow
- [ ] Validate fix
- [ ] Document findings

### Phase 4: Scenario 3 - Concurrent Tasks (Day 5)
- [ ] Launch 3 parallel tasks
- [ ] Monitor resource usage
- [ ] Check for conflicts
- [ ] Document performance

### Phase 5: Review & Improve (Day 6)
- [ ] Analyze all data
- [ ] Identify bottlenecks
- [ ] Propose improvements
- [ ] Update protocols

---

## 📝 Success Criteria

| Metric | Target | Status |
|--------|--------|--------|
| Task hand-off success rate | >95% | ⬜ Pending |
| Average task completion time | <24h | ⬜ Pending |
| Context loss incidents | 0 | ⬜ Pending |
| Agent communication clarity | 5/5 | ⬜ Pending |
| GitHub integration reliability | 100% | ⬜ Pending |
| Reporting protocol adherence | 100% | ⬜ Pending |

---

## 🔄 Next Steps

1. ✅ Plan created
2. ⬜ Create GitHub repo
3. ⬜ Setup GitHub Projects v2 board
4. ⬜ Spawn agents and brief them
5. ⬜ Start Phase 1 execution

---

_Last updated: 2026-02-26_
