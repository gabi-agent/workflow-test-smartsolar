# AI Agent Skills - Hiểu đúng, làm đúng

## Một tài liệu nền tảng về thiết kế Skills cho AI Agents hiện đại

---

## Tóm tắt

Trong các AI Agents hiện đại như Claude Code, OpenClaw, Cline, Cursor và các agent framework khác, “Skill” đang trở thành một cơ chế quan trọng để mở rộng năng lực của agent mà không cần nhồi toàn bộ hướng dẫn vào system prompt hoặc project rules.

Tuy nhiên, khái niệm Skill thường bị hiểu nhầm là một file prompt, một rule, một tool, hoặc một workflow engine. Cách hiểu này dẫn đến các hệ thống skill khó mở rộng, khó tái sử dụng, dễ trùng lặp và khó dùng chung giữa nhiều loại agent.

Tài liệu này trình bày một cách tiếp cận có hệ thống để hiểu và thiết kế AI Agent Skills, bắt đầu từ định nghĩa gốc của Anthropic, sau đó phân tích cách các agent hiện nay triển khai hoặc mô phỏng cơ chế skill. Tài liệu cũng đề xuất các nguyên tắc thiết kế, mô hình phân loại, kiến trúc portable skills, bài toán skill routing, quản lý skill ở quy mô lớn và các lưu ý khi chia sẻ skill cho cộng đồng hoặc tổ chức.

---

## 1. Giới thiệu

AI Agent ngày càng được sử dụng để thực hiện các tác vụ phức tạp như lập trình, quản lý Jira, tạo pull request, xử lý email, vận hành hệ thống, phân tích sự cố và tự động hóa quy trình nội bộ.

Khi agent chỉ xử lý các tác vụ đơn giản, system prompt, custom instructions hoặc project rules có thể đủ. Nhưng khi số lượng quy trình, công cụ và ngữ cảnh nghiệp vụ tăng lên, việc đưa toàn bộ hướng dẫn vào prompt trở nên kém hiệu quả.

Các vấn đề thường gặp gồm:

* Context window bị lãng phí.
* Agent bị nhiễu vì nhận quá nhiều hướng dẫn không liên quan.
* Các hướng dẫn bị trùng lặp giữa nhiều project.
* Khó chia sẻ quy trình cho người khác.
* Khó chuẩn hóa cách agent thực hiện các tác vụ lặp lại.
* Khó bảo trì khi số lượng workflow tăng lên.

Skill ra đời để giải quyết bài toán này: đóng gói năng lực thực hiện một nhiệm vụ cụ thể thành một đơn vị có thể tái sử dụng, có thể khám phá, có thể nạp khi cần và có thể chia sẻ.

---

## 2. Định nghĩa khái niệm

### 2.1 Skill là gì?

Theo cách hiểu hiện đại, đặc biệt từ hệ sinh thái Anthropic, Skill có thể được định nghĩa như sau:

> Skill là một gói năng lực dùng để hướng dẫn AI Agent thực hiện một nhiệm vụ chuyên biệt, thường bao gồm hướng dẫn, quy trình, ví dụ, template, tài nguyên tham khảo, script và chỉ dẫn sử dụng công cụ.

Nói ngắn gọn:

```text
Skill = Procedure + Knowledge + Resources + Examples + Tool Guidance
```

Skill không nên được hiểu đơn giản là:

```text
Skill = Prompt
```

Một prompt có thể chỉ là một đoạn hướng dẫn. Một skill tốt thường là một package có cấu trúc.

Ví dụ một skill có thể có dạng:

```text
fix-issue/
├── SKILL.md
├── templates/
│   └── pr-description.md
├── references/
│   └── debugging-guide.md
└── scripts/
    └── collect_logs.py
```

Trong đó:

* `SKILL.md` mô tả khi nào dùng skill và quy trình thực hiện.
* `templates/` chứa mẫu đầu ra.
* `references/` chứa tài liệu tham khảo.
* `scripts/` chứa công cụ hỗ trợ tác vụ.

---

### 2.2 Skill khác Rule như thế nào?

Rule là ràng buộc hành vi.

Rule trả lời câu hỏi:

> Agent được phép hoặc không được phép làm gì?

Ví dụ:

```text
- Không deploy production sau 17h.
- Không dùng `any` trong TypeScript.
- Luôn viết test cho code mới.
- Không xóa dữ liệu nếu chưa có xác nhận rõ ràng.
```

Skill trả lời câu hỏi:

> Agent nên thực hiện công việc này như thế nào?

Ví dụ:

```text
- Fix Issue
- Create Jira Bug
- Prepare Release Notes
- Investigate Production Incident
```

Do đó:

```text
Rule = Constraint
Skill = Capability
```

Rule thường được áp dụng rộng và liên tục. Skill nên được nạp khi tác vụ phù hợp.

---

### 2.3 Skill khác Tool như thế nào?

Tool là khả năng thực thi một hành động cụ thể.

Ví dụ:

```text
- GitHub API
- Jira API
- Bash
- Docker
- kubectl
- Browser
```

Skill hướng dẫn agent dùng tool đúng cách để hoàn thành một mục tiêu.

Ví dụ:

```text
Skill: release-service
Tools used:
- GitHub
- Docker
- kubectl
- Slack
```

Tool giống như “tay chân”. Skill giống như “cách làm việc”.

```text
Tool = Action primitive
Skill = Operational know-how
```

---

### 2.4 Skill khác Workflow Engine như thế nào?

Workflow engine là hệ thống thực thi quy trình theo trạng thái, nhánh điều kiện, retry, timeout và logging.

Skill thường chỉ là hướng dẫn quy trình cho agent.

Ví dụ:

```text
Skill:
1. Đọc issue.
2. Tìm nguyên nhân.
3. Implement fix.
4. Chạy test.
5. Chuẩn bị PR.
```

Workflow engine:

```text
State A -> State B -> State C
with retry, timeout, condition, rollback
```

Đa số AI Agent hiện nay chưa có workflow engine thực thụ cho skill. Vì vậy, không nên nhầm skill với một state machine.

---

## 3. Tiêu chuẩn thiết kế Skill theo Anthropic

### 3.1 Tư tưởng cốt lõi

Theo định hướng của Anthropic, skill nên được thiết kế cho các tác vụ cụ thể, lặp lại, có giá trị thực tế và cần hướng dẫn chuyên biệt.

Ví dụ skill tốt:

```text
- Generate Brand-Compliant Slides
- Create Jira Bug Ticket
- Perform Incident Review
- Generate Release Notes
- Analyze Financial Spreadsheet
```

Ví dụ skill kém:

```text
- Python Programming
- React Basics
- Docker Introduction
```

Lý do: các mô hình ngôn ngữ lớn thường đã biết kiến thức phổ thông. Skill nên bổ sung tri thức hoặc quy trình mà model không thể tự suy ra chắc chắn, đặc biệt là quy trình nội bộ, tiêu chuẩn tổ chức, template riêng, hoặc cách sử dụng tool trong một môi trường cụ thể.

---

### 3.2 Progressive Disclosure

Một nguyên tắc quan trọng của Anthropic là progressive disclosure: agent không nên nạp toàn bộ nội dung của mọi skill ngay từ đầu.

Thay vào đó, quá trình lý tưởng là:

```text
1. Discovery
   Agent chỉ biết metadata ngắn của các skill.

2. Activation
   Khi prompt phù hợp, agent nạp nội dung chính của skill.

3. Execution
   Khi cần, agent mới đọc thêm references, templates, scripts.
```

Mục tiêu của progressive disclosure:

* Tiết kiệm context window.
* Giảm nhiễu.
* Giúp agent chọn đúng hướng dẫn.
* Cho phép hệ thống có nhiều skill mà không làm prompt phình to.
* Hỗ trợ chia sẻ và cài đặt skill ở quy mô lớn.

---

### 3.3 Metadata của Skill

Metadata là phần mô tả ngắn giúp agent hoặc skill router biết skill dùng để làm gì.

Ví dụ:

```yaml
---
name: fix-issue
description: Resolve software defects from issue understanding to tested code changes.
keywords:
  - bug
  - issue
  - defect
  - regression
type: business
related_skills:
  - jira-assistant
  - github-assistant
priority: 80
---
```

Metadata nên phục vụ các mục tiêu:

* Discovery: tìm skill liên quan.
* Routing: chọn skill phù hợp với user prompt.
* Ranking: xếp hạng skill ứng viên.
* Dependency analysis: phát hiện skill liên quan.
* Cataloging: hiển thị trong skill registry.
* Portability: giúp nhiều agent khác nhau hiểu skill.

---

## 4. Cách một số AI Agent sử dụng hoặc mô phỏng Skill

### 4.1 Claude và Claude Code

Claude Skills là mô hình gần với khái niệm gốc nhất.

Đặc điểm chính:

* Skill là một thư mục có `SKILL.md`.
* Có metadata để phục vụ discovery.
* Có cơ chế progressive disclosure.
* Có thể chứa script, reference, template và tài nguyên bổ sung.
* Được dùng để mở rộng năng lực Claude trong các tác vụ chuyên biệt.

Claude Code cũng sử dụng skill như một extension point quan trọng cho các tác vụ lập trình và vận hành quy trình phần mềm.

Điểm mạnh:

* Cơ chế skill tương đối chính thức.
* Tư tưởng thiết kế rõ ràng.
* Phù hợp với mô hình capability package.

Điểm cần chú ý:

* Skill vẫn không phải workflow engine.
* Skill không nên thay thế validation ở tool layer.
* Skill cần được viết rõ điều kiện kích hoạt để tránh chọn sai.

---

### 4.2 OpenClaw

OpenClaw hỗ trợ skill gần với mô hình AgentSkills-compatible.

Đặc điểm thường thấy:

* Skill là thư mục có `SKILL.md`.
* `SKILL.md` có YAML frontmatter.
* Metadata có thể mô tả name, description, requirements, env vars, binaries, OS hoặc config.
* OpenClaw có cơ chế load skill từ nhiều nguồn như bundled, global, workspace.
* Có thể filter skill dựa trên môi trường, config hoặc binary hiện có.
* Có thể snapshot skill để tránh scan lại liên tục.

OpenClaw tiến gần hơn Cline ở chỗ nó có skill discovery và metadata parsing thực sự.

Điểm mạnh:

* Có skill registry và metadata.
* Phù hợp với portable skill packages.
* Có thể kiểm tra điều kiện sẵn sàng của skill.
* Có thể dùng cho cả skill cá nhân, workspace skill và skill chia sẻ.

Điểm cần chú ý:

* Skill có thể chứa script hoặc chỉ dẫn thực thi, nên có rủi ro bảo mật.
* Third-party skills cần được xem như untrusted code.
* Metadata nên khai báo rõ requirement và phạm vi sử dụng.

---

### 4.3 Cline

Cline hiện tại chủ yếu có cơ chế rules, custom instructions, project context và tools. Cline không có một skill registry chuẩn giống Claude Skills hoặc OpenClaw.

Trong Cline, thứ được gọi là “skill” thường chỉ là:

```text
Markdown knowledge files
```

hoặc:

```text
Project docs + rules + manually referenced files
```

Ví dụ:

```text
.cline/
├── rules/
├── skills/
│   ├── fix-issue.md
│   └── jira-assistant.md
└── tools/
    └── skill_router.py
```

Nếu muốn có skill discovery trong Cline, thường cần tự xây thêm:

* Quy ước thư mục.
* Metadata trong markdown.
* Skill router.
* Rule bắt agent đọc skill router trước task phức tạp.

Điểm mạnh:

* Linh hoạt.
* Dễ tùy biến.
* Có thể dùng skill như project knowledge hoặc workflow docs.

Điểm yếu:

* Không có progressive disclosure chuẩn.
* Không tự động index metadata.
* Không tự động chọn skill nếu không được hướng dẫn.
* Dễ bị phụ thuộc vào prompt discipline.

---

### 4.4 Cursor

Cursor không có khái niệm skill chính thức theo nghĩa Anthropic.

Thông thường có thể mô phỏng skill bằng:

```text
- .cursor/rules
- Project documentation
- Context files
- Custom instructions
```

Với Cursor, skill nên được thiết kế như tài liệu hướng dẫn có thể được agent tham chiếu, thay vì kỳ vọng có cơ chế activation tự động.

Điểm mạnh:

* Tốt cho rules và coding conventions.
* Phù hợp với tài liệu dự án.

Điểm yếu:

* Không có skill registry chuẩn.
* Không có dynamic loading chuẩn.
* Không có metadata-driven skill selection chuẩn.

---

## 5. Phân loại Skill

### 5.1 Foundation Skills

Foundation Skills là các skill hướng dẫn agent sử dụng một hệ thống, công cụ hoặc nền tảng.

Ví dụ:

```text
- jira-assistant
- github-assistant
- slack-assistant
- confluence-assistant
- database-assistant
```

Foundation Skill trả lời câu hỏi:

> Muốn thao tác với hệ thống này thì dùng công cụ nào, input format ra sao, cần kiểm tra gì, và cần tránh điều gì?

Ví dụ nội dung của `jira-assistant`:

```text
- Cách tạo issue.
- Cách cập nhật issue.
- Cách thêm comment.
- Cách transition status.
- Các field bắt buộc.
- Các thao tác nguy hiểm cần xác nhận.
```

Foundation Skill không nên chứa toàn bộ nghiệp vụ như bug triage, sprint planning hoặc incident response. Những phần đó nên thuộc Business Skills.

---

### 5.2 Business Skills

Business Skills là các skill mô tả quy trình hoàn thành một mục tiêu nghiệp vụ hoặc công việc cụ thể.

Ví dụ:

```text
- fix-issue
- create-feature
- create-jira-bug
- incident-response
- release-management
- sprint-planning
```

Business Skill trả lời câu hỏi:

> Để hoàn thành công việc này, agent nên đi qua những bước nào?

Ví dụ `fix-issue`:

```text
1. Hiểu issue.
2. Xác định phạm vi ảnh hưởng.
3. Đọc code liên quan.
4. Phân tích nguyên nhân gốc rễ.
5. Đề xuất giải pháp tối thiểu.
6. Implement.
7. Chạy test.
8. Chuẩn bị PR hoặc báo cáo thay đổi.
```

Business Skill có thể hướng dẫn agent sử dụng Foundation Skill khi cần.

Ví dụ:

```text
Khi cần đọc hoặc cập nhật Jira, sử dụng jira-assistant.
Khi cần tạo PR, sử dụng github-assistant.
```

---

### 5.3 Supporting Skills

Một số skill không đại diện cho business outcome hoàn chỉnh nhưng vẫn có thể tái sử dụng rộng rãi.

Ví dụ:

```text
- testing-assistant
- log-analysis
- root-cause-analysis
- security-review
```

Những skill này chỉ nên tách riêng nếu:

* Có SOP riêng đủ phức tạp.
* Được nhiều business skill sử dụng.
* Có template hoặc tool riêng.
* Nếu làm sai sẽ gây hậu quả lớn.

Không nên tách mọi bước nhỏ thành skill riêng.

---

## 6. Nguyên tắc thiết kế Skill

### 6.1 Thiết kế theo outcome, không theo API

Không nên tổ chức skill theo action kỹ thuật:

```text
jira-create
jira-update
jira-comment
jira-transition
```

Vì người dùng thường không nghĩ theo API. Họ nghĩ theo kết quả:

```text
- Tạo bug ticket.
- Lập kế hoạch sprint.
- Triage incident.
- Chuẩn bị release.
```

Nên tổ chức:

```text
jira-create-bug
jira-create-feature
jira-triage-ticket
jira-sprint-planning
```

Các action API nên nằm trong Foundation Skill hoặc tool layer.

---

### 6.2 Một Skill nên tương ứng với một outcome rõ ràng

Một skill tốt nên có thể được mô tả bằng câu:

> Dùng skill này khi người dùng muốn đạt được kết quả X.

Ví dụ:

```text
Dùng `fix-issue` khi người dùng muốn sửa một bug hoặc defect trong codebase.
```

Nếu không thể mô tả skill bằng một outcome rõ ràng, skill đó có thể đang quá mơ hồ.

---

### 6.3 Không tách skill quá nhỏ

Với workflow:

```text
Hiểu mô tả issue
↓
Đọc code liên quan
↓
Phân tích nguyên nhân
↓
Tạo giải pháp
↓
Implement
↓
Self-test
↓
Tạo pull request
```

Không nên tạo:

```text
understand-issue
read-code
root-cause-analysis
create-solution
implement
self-test
create-pr
```

Cách tốt hơn:

```text
fix-issue
```

với các bước trên nằm bên trong `SKILL.md`.

Chỉ nên tách `create-pr` hoặc `root-cause-analysis` thành skill riêng nếu chúng được dùng lại trong nhiều workflow và có quy trình riêng đáng kể.

---

### 6.4 Tách Foundation Skill và Business Skill

Một kiến trúc tốt:

```text
Business Skill
    ↓
Foundation Skill
    ↓
Tool / Script
    ↓
External System
```

Ví dụ:

```text
fix-issue
    ↓
jira-assistant
github-assistant
testing-assistant
    ↓
Jira API
GitHub API
Test Runner
```

Lợi ích:

* Dễ thay tool.
* Dễ tái sử dụng.
* Dễ mở rộng.
* Giảm trùng lặp.
* Giữ business logic độc lập với implementation detail.

---

### 6.5 Viết điều kiện kích hoạt rõ ràng

Mỗi skill nên có:

```text
Use when
Do not use when
Inputs expected
Outputs expected
Related skills
Safety notes
```

Ví dụ:

```markdown
## Use when

- User asks to resolve a bug, defect, or regression.
- User provides a Jira/GitHub issue and expects code changes.

## Do not use when

- User only wants to create a ticket.
- User asks for feature ideation without implementation.
- User asks for general explanation only.
```

Điều này giúp giảm lỗi chọn sai skill.

---

### 6.6 Skill không thay thế validation

Agent có thể chọn sai skill. Router có thể chọn sai candidate. Model có thể hiểu sai yêu cầu.

Vì vậy, validation phải nằm ở tool layer hoặc script layer.

Ví dụ:

```text
- Không xóa Jira issue nếu chưa có xác nhận rõ ràng.
- Không transition issue sang Done nếu chưa có test hoặc acceptance criteria.
- Không push code lên main nếu policy cấm.
- Không deploy production nếu chưa qua checklist.
```

Skill hướng dẫn agent. Tool layer bảo vệ hệ thống.

---

## 7. Bài toán Skill Discovery

### 7.1 Khi số lượng skill tăng

Khi chỉ có 5-10 skill, agent hoặc người dùng có thể chọn thủ công.

Khi có 50-100 skill, vấn đề bắt đầu xuất hiện:

* Skill trùng lặp.
* Skill có tên gần giống nhau.
* Agent chọn skill không tối ưu.
* Người dùng không biết skill nào tồn tại.
* Context bị nhiễu nếu load quá nhiều skill.

Khi có hàng trăm hoặc hàng nghìn skill, cần có skill discovery và routing có hệ thống.

---

### 7.2 Metadata-based discovery

Cách đơn giản nhất là tìm theo metadata:

```yaml
name: fix-issue
description: Resolve software defects.
keywords:
  - bug
  - defect
  - regression
```

Router có thể match prompt với:

```text
name
description
keywords
use_when
do_not_use_when
```

Ưu điểm:

* Dễ triển khai.
* Nhanh.
* Không cần embedding.

Nhược điểm:

* Dễ bỏ sót nếu prompt không chứa đúng keyword.
* Khó hiểu đồng nghĩa hoặc ngữ cảnh gián tiếp.

Ví dụ prompt:

```text
Login bị fail sau bản deploy hôm qua.
```

Prompt không có chữ “bug”, nhưng vẫn nên match `fix-issue`.

---

### 7.3 Semantic discovery

Cách tốt hơn là dùng semantic search hoặc embedding.

Thay vì chỉ match keyword, router hiểu rằng:

```text
login failure
crash
unexpected behavior
regression after deploy
```

đều liên quan đến:

```text
fix-issue
```

Semantic discovery phù hợp khi:

* Số lượng skill lớn.
* Prompt đa dạng.
* Người dùng dùng nhiều cách diễn đạt khác nhau.
* Skill có mô tả dài và phức tạp.

---

### 7.4 Skill Router

Skill Router là thành phần chọn skill ứng viên dựa trên user prompt và metadata.

Kiến trúc:

```text
User Prompt
    ↓
Skill Router
    ↓
Candidate Skills
    ↓
Agent reads selected SKILL.md
    ↓
Agent acts
```

Router không nên ép agent dùng duy nhất một skill. Router nên trả về danh sách ứng viên có lý do.

Ví dụ output:

```text
Primary candidate:
- fix-issue
  Reason: user reports a software defect requiring investigation and code changes.

Supporting candidates:
- jira-assistant
  Reason: prompt contains Jira issue key.
- github-assistant
  Reason: code changes may require branch and pull request.
```

Router nên làm:

```text
- Ranking
- Recommendation
- Dependency suggestion
- Conflict detection
```

Router không nên làm:

```text
- Ép agent dùng một skill duy nhất
- Nhồi toàn bộ nội dung skill vào prompt
- Bỏ qua phán đoán của agent
```

---

## 8. Portable Skills: viết skill dùng chung cho nhiều agents

### 8.1 Vấn đề

Mỗi agent có cách xử lý context và skill khác nhau.

Ví dụ:

```text
Claude Code: có skill mechanism gần chuẩn Anthropic.
OpenClaw: có SKILL.md, frontmatter, metadata, discovery.
Cline: chủ yếu dùng rules và markdown files.
Cursor: chủ yếu dùng rules và context files.
```

Nếu viết skill quá phụ thuộc vào một agent, skill sẽ khó tái sử dụng.

---

### 8.2 Nguyên tắc portable skill

Không nên viết:

```text
Use OpenClaw command-dispatch tool.
```

Nên viết:

```text
Use the available repository management tool configured for this environment.
```

Không nên viết:

```text
Run Cline tool X.
```

Nên viết:

```text
Use the available file editing and shell execution capabilities.
```

Phần core skill nên mô tả:

```text
- Mục tiêu
- Điều kiện kích hoạt
- Quy trình
- Input/Output
- Safety notes
- Related skills
```

Phần agent-specific nên để trong adapter.

---

### 8.3 Adapter Pattern

Kiến trúc khuyến nghị:

```text
agent-skills/
├── skills/
│   ├── fix-issue/
│   │   ├── SKILL.md
│   │   ├── templates/
│   │   └── references/
│   ├── jira-assistant/
│   └── github-assistant/
│
├── adapters/
│   ├── openclaw/
│   ├── cline/
│   ├── cursor/
│   └── claude-code/
│
└── scripts/
```

Trong đó:

```text
skills/
```

chứa nội dung portable.

```text
adapters/
```

chứa cấu hình riêng cho từng agent.

```text
scripts/
```

chứa logic thực thi có thể dùng chung.

---

## 9. Quản lý skill ở quy mô lớn

### 9.1 Skill Registry

Khi số lượng skill tăng, cần registry.

Registry nên lưu:

```text
- name
- description
- version
- owner
- tags
- type
- related_skills
- requirements
- trust level
- source
- last updated
```

Registry giúp:

* Tìm kiếm.
* Quản lý phiên bản.
* Kiểm tra trùng lặp.
* Phân quyền.
* Audit.
* Chia sẻ trong tổ chức.

---

### 9.2 Versioning

Skill nên có version.

Ví dụ:

```text
fix-issue@1.0.0
fix-issue@1.1.0
fix-issue@2.0.0
```

Versioning giúp:

* Rollback khi skill mới gây lỗi.
* Theo dõi thay đổi.
* Đảm bảo compatibility.
* Dễ phân phối cho nhiều team.

---

### 9.3 Dependency Management

Skill có thể có quan hệ phụ thuộc hoặc liên quan.

Ví dụ:

```yaml
related_skills:
  - jira-assistant
  - github-assistant
  - testing-assistant
```

Tuy nhiên, cần nhớ:

> Skill không gọi skill như gọi hàm.

Quan hệ này chủ yếu giúp agent hoặc router biết skill nào nên được cân nhắc cùng nhau.

---

### 9.4 Skill Catalog

Khi chia sẻ skill cho nhiều người, catalog trở nên quan trọng.

Catalog nên hỗ trợ:

```text
- Search
- Tags
- Categories
- Examples
- Requirements
- Trust level
- Security notes
- Installation guide
```

Một catalog tốt giúp người dùng hiểu:

* Skill làm gì.
* Khi nào nên dùng.
* Cần quyền gì.
* Có rủi ro gì.
* Ai là người duy trì.
* Có phiên bản nào mới hơn không.

---

## 10. Chia sẻ Skills cho người khác

### 10.1 Đóng gói skill

Một skill nên được đóng gói thành thư mục độc lập:

```text
skill-name/
├── SKILL.md
├── templates/
├── examples/
├── references/
└── scripts/
```

Không nên rải hướng dẫn ở nhiều nơi không có cấu trúc.

---

### 10.2 Khai báo yêu cầu rõ ràng

Nếu skill cần env var, binary hoặc tool, cần khai báo rõ.

Ví dụ:

```yaml
requirements:
  env:
    - JIRA_API_TOKEN
  binaries:
    - python3
  tools:
    - jira-api
```

Điều này giúp người dùng biết skill có thể chạy được trong môi trường của họ hay không.

---

### 10.3 An toàn khi chia sẻ skill

Skill có thể chứa script hoặc hướng dẫn agent thao tác với hệ thống thật. Vì vậy, skill cần được xem như software package, không chỉ là tài liệu.

Khi sử dụng third-party skill:

* Đọc `SKILL.md`.
* Kiểm tra script.
* Kiểm tra quyền truy cập.
* Không cấp secret không cần thiết.
* Chạy trong môi trường sandbox nếu có thể.
* Ưu tiên skill có nguồn gốc rõ ràng.

Khi chia sẻ skill:

* Không hardcode secret.
* Không yêu cầu quyền quá rộng.
* Không tự động thực hiện destructive action.
* Có dry-run nếu thao tác quan trọng.
* Có confirmation cho hành động nguy hiểm.

---

## 11. Mẫu cấu trúc SKILL.md khuyến nghị

```markdown
---
name: fix-issue
description: Resolve software defects from issue understanding to tested code changes.
type: business
keywords:
  - bug
  - defect
  - issue
  - regression
related_skills:
  - jira-assistant
  - github-assistant
  - testing-assistant
version: 1.0.0
---

# Fix Issue

## Purpose

Use this skill to resolve software bugs or defects in a codebase.

## Use When

- The user asks to fix a bug, defect, or regression.
- The user provides a Jira/GitHub issue requiring code changes.
- The user reports unexpected software behavior that needs investigation.

## Do Not Use When

- The user only wants to create a ticket.
- The user asks for feature planning without implementation.
- The user only asks for explanation or documentation.

## Inputs

- Issue description
- Error logs, if available
- Reproduction steps, if available
- Related ticket key, if available

## Procedure

1. Understand the issue.
2. Identify affected components.
3. Inspect relevant code.
4. Reproduce or reason about the failure.
5. Identify root cause.
6. Propose minimal fix.
7. Implement the fix.
8. Run relevant tests.
9. Summarize changes.
10. Prepare PR notes if requested.

## Related Skills

- Use `jira-assistant` when reading or updating Jira issues.
- Use `github-assistant` when preparing branches, commits, or pull requests.
- Use `testing-assistant` when test strategy is non-trivial.

## Safety Notes

- Do not make broad refactors unless necessary.
- Do not modify unrelated files.
- Do not mark the issue as resolved unless tests pass or the user explicitly accepts the limitation.
```

---

## 12. Các nguyên tắc vàng

### Nguyên tắc 1: Thiết kế theo capability, không theo API

Skill nên đại diện cho năng lực hoàn thành công việc, không phải một endpoint hoặc command.

---

### Nguyên tắc 2: Một skill nên có một outcome rõ ràng

Nếu skill không có outcome rõ, agent sẽ khó chọn đúng.

---

### Nguyên tắc 3: Không tách skill quá nhỏ

Các bước nhỏ nên nằm trong procedure của skill, trừ khi chúng có SOP riêng và được tái sử dụng rộng rãi.

---

### Nguyên tắc 4: Tách Foundation Skill và Business Skill

Foundation Skill mô tả cách dùng hệ thống. Business Skill mô tả cách hoàn thành công việc.

---

### Nguyên tắc 5: Metadata là bắt buộc

Không có metadata, skill khó được tìm kiếm, route, catalog và chia sẻ.

---

### Nguyên tắc 6: Skill nên portable

Core skill không nên phụ thuộc vào một agent cụ thể. Agent-specific logic nên nằm trong adapter.

---

### Nguyên tắc 7: Skill Discovery là bài toán kỹ thuật nghiêm túc

Khi số lượng skill tăng, cần router, registry, semantic search hoặc ranking mechanism.

---

### Nguyên tắc 8: Validation thuộc Tool Layer

Không bao giờ tin hoàn toàn vào agent hoặc skill. Tool/script phải kiểm tra điều kiện an toàn.

---

### Nguyên tắc 9: Skill là software package

Nếu skill có script hoặc quyền thao tác hệ thống, hãy quản lý nó như software: version, audit, review, security scan.

---

### Nguyên tắc 10: Bắt đầu đơn giản, tách dần khi có nhu cầu

Không cần thiết kế 100 skill ngay từ đầu. Bắt đầu với vài skill quan trọng, quan sát lặp lại, rồi tách dần.

---

## 13. Kiến trúc tổng thể khuyến nghị

Kiến trúc bền vững cho hệ sinh thái skill:

```text
User Prompt
    ↓
Skill Router / Agent Skill Discovery
    ↓
Business Skill
    ↓
Foundation Skill
    ↓
Tool / Script
    ↓
External System
```

Ví dụ:

```text
"Fix bug ABC-123"
    ↓
Skill Router
    ↓
fix-issue
    ↓
jira-assistant + github-assistant + testing-assistant
    ↓
Jira API + GitHub API + Test Runner
```

Cấu trúc repository:

```text
agent-skills/
├── skills/
│   ├── fix-issue/
│   ├── create-feature/
│   ├── jira-assistant/
│   ├── github-assistant/
│   └── testing-assistant/
│
├── adapters/
│   ├── claude-code/
│   ├── openclaw/
│   ├── cline/
│   └── cursor/
│
├── scripts/
│   ├── jira/
│   ├── github/
│   └── testing/
│
└── registry/
    └── skill-index.json
```

---

## 14. Kết luận

Skill là một trong những cơ chế quan trọng nhất để đưa AI Agent từ mức “trợ lý hội thoại” sang mức “người thực thi quy trình”.

Một skill tốt không chỉ nói agent phải làm gì. Nó đóng gói cách làm đúng, trong đúng ngữ cảnh, với đúng công cụ, đúng tiêu chuẩn an toàn và đúng đầu ra mong muốn.

Để xây dựng hệ thống skill bền vững, cần nhớ:

```text
Skill không phải prompt.
Skill không phải rule.
Skill không phải tool.
Skill không phải workflow engine.
```

Skill nên được xem là:

```text
Reusable Capability Package
```

Một hệ sinh thái skill trưởng thành cần có:

```text
Metadata
Discovery
Routing
Registry
Versioning
Validation
Adapter Layer
Security Review
```

Thiết kế tốt nhất là tách rõ:

```text
Business Skills
    ↓
Foundation Skills
    ↓
Tools / Scripts
    ↓
External Systems
```

Cách tiếp cận này giúp skill có khả năng mở rộng, tái sử dụng, chia sẻ và di chuyển giữa nhiều agent khác nhau như Claude Code, OpenClaw, Cline, Cursor hoặc các agent framework trong tương lai.

---

## Tài liệu tham khảo

[R1] Anthropic / Claude Agent Skills documentation.
[R2] Anthropic Engineering: Equipping agents for the real world with Agent Skills.
[R3] AgentSkills.io: Agent Skills overview.
[R4] OpenClaw documentation: Skills and creating skills.
[R5] OpenClaw ClawHub skill format documentation.
[R6] Cline documentation: Rules and `.clinerules`.
[R7] Research direction: EvoSkills and self-evolving agent skills.
