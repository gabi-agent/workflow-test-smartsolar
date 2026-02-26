# AGENT-PROTOCOL.md - Inter-Agent Communication Protocol

## Mục đích

Định nghĩa chuẩn giao tiếp giữa các agents trong hệ thống OpenClaw của chúng ta để đảm bảo:
- Không hiểu nhầm
- Dễ parse và xử lý
- Reliable và testable
- Hỗ trợ cả simple và complex scenarios

---

## 1. Message Types

### 1.1 Command Messages (CMD)

**Format:**
```
CMD:<TYPE>|TARGET:<agent>|DATA:<payload>
```

**Types:**
| Type | Mô tả | Example |
|------|-------|---------|
| `TASK_START` | Bắt đầu task mới | `CMD:TASK_START\|TARGET:vinicius\|DATA:Implement user auth API` |
| `TASK_STATUS` | Kiểm tra trạng thái task | `CMD:TASK_STATUS\|TARGET:vinicius\|DATA:task-123` |
| `MEM_QUERY` | Truy vấn Mem0 | `CMD:MEM_QUERY\|TARGET:vinicius\|DATA:smartsolar-project-mem\|API endpoints` |
| `MEM_SAVE` | Lưu vào Mem0 | `CMD:MEM_SAVE\|TARGET:vinicius\|DATA:smartsolar-project-mem\|New API: /auth/refresh` |
| `FILE_READ` | Đọc file | `CMD:FILE_READ\|TARGET:vinicius\|DATA:PROJECT-TRUTH.md` |
| `FILE_UPDATE` | Cập nhật file | `CMD:FILE_UPDATE\|TARGET:vinicius\|DATA:PROJECT-TRUTH.md\|Add port 5001` |
| `HEARTBEAT` | Kiểm tra agent sống | `CMD:HEARTBEAT\|TARGET:vinicius` |

### 1.2 Response Messages (RESPONSE)

**Format:**
```
[RESPONSE:<STATUS>]
FROM: <agent>
RESULT: <data or summary>
[END]
```

**Status codes:**
| Status | Mô tả |
|--------|-------|
| `OK` | Thành công |
| `ERROR` | Lỗi |
| `DONE` | Task hoàn thành |
| `CLARIFY` | Cần thêm thông tin |
| `BUSY` | Agent đang bận |

### 1.3 Natural Language Messages

**Khi nào dùng:**
- Heartbeat checks
- Simple queries
- Non-critical communication

**Format:**
```
<Agent name>: <natural language instruction>

Examples:
- "Vinicius: check status of backend API task"
- "Veras: what's the current database schema?"
- "Nunes: query Mem0 for recent changes"
```

---

## 2. Communication Channels

### 2.1 Primary: sessions_send

**Khi dùng:** Cần response ngay, conversation ngắn

**Best practices:**
- Giữ message dưới 500 characters
- Một task per message
- Include message ID nếu cần tracking

### 2.2 Secondary: exec openclaw agent

**Khi dùng:** Fire-and-forget, task dài

**Command:**
```bash
openclaw agent --agent <agentId> --message "<CMD message>"
```

**Lưu ý:**
- Escape special characters
- Test với simple messages trước
- Dùng quotes phù hợp (' vs ")

### 2.3 Tertiary: Shared Files

**Khi dùng:** Data lớn, cần persistence

**Files:**
- `PROJECT-TRUTH.md` - Project state (ports, APIs, configs)
- `TASK-QUEUE.md` - Active tasks
- `AGENT-STATUS.md` - Agent status tracking

---

## 3. Error Handling

### 3.1 Timeout Strategy

Nếu `sessions_send` timeout:

1. **Retry với message ngắn hơn:**
   ```
   Original: "CMD:TASK_START|TARGET:vinicius|DATA:Implement user auth API with JWT tokens and refresh logic"
   Retry: "CMD:TASK_START|TARGET:vinicius|DATA:auth API"
   ```

2. **Fallback to file-based:**
   ```
   Gabi writes to TASK-QUEUE.md:
   - [ ] vinicius: Implement user auth API
   
   Vinicius reads TASK-QUEUE.md periodically
   ```

3. **Use exec với simple heartbeat:**
   ```bash
   openclaw agent --agent vinicius --message "CMD:HEARTBEAT"
   ```

### 3.2 Parse Error Strategy

Nếu agent không hiểu message:

```
[RESPONSE:CLARIFY]
FROM: vinicius
ERROR: Cannot parse message
ORIGINAL: <original message>
NEED: Resend with proper format
[END]
```

---

## 4. Agent Roles & Responsibilities

### 4.1 Gabi (Orchestrator)

- Nhận task từ user
- Delegating cho appropriate agent
- Tracking progress
- Aggregating results
- Updating PROJECT-TRUTH.md

### 4.2 Domain Agents

| Agent | Domain | Skills |
|-------|--------|--------|
| Vinicius | Backend Development | .NET, APIs, Database |
| Veras | Frontend Development | Flutter, UI/UX |
| Adauto | DevOps | CI/CD, Infrastructure |
| Flicker | Security | Audits, Hardening |
| Nunes | QA/Testing | Test automation, Reviews |

### 4.3 Agent Workflow (Stateless)

```
┌─────────────────────────────────────────┐
│           AGENT WORKFLOW                 │
├─────────────────────────────────────────┤
│                                          │
│  1. RECEIVE message from Gabi            │
│     ↓                                    │
│  2. READ PROJECT-TRUTH.md (context)      │
│     ↓                                    │
│  3. EXECUTE task                         │
│     ↓                                    │
│  4. UPDATE files if needed               │
│     - PROJECT-TRUTH.md (state changes)   │
│     - TASK-QUEUE.md (task status)        │
│     ↓                                    │
│  5. RESPOND to Gabi                      │
│     [RESPONSE:DONE] Result: ...          │
│                                          │
└─────────────────────────────────────────┘
```

---

## 5. Testing & Debugging

### 5.1 Health Check Command

```bash
# Test all agents
for agent in vinicius veras adauto flicker nunes; do
  openclaw agent --agent $agent --message "HEARTBEAT_CHECK"
done
```

### 5.2 Communication Test

```bash
# Test simple message
openclaw agent --agent vinicius --message "Ping from Gabi"

# Test structured message
openclaw agent --agent vinicius --message "CMD:MEM_QUERY|DATA:test"
```

### 5.3 Debug Mode

Agents nên log vào file khi debug:
```
~/.openclaw/agents/<agentId>/debug.log
```

---

## 6. Configuration Checklist

Để giao tiếp inter-agent hoạt động, cần:

- [ ] `tools.agentToAgent.enabled = true`
- [ ] `tools.agentToAgent.allow` includes all agents
- [ ] `agents.list[].subagents.allowAgents` configured
- [ ] All agents have read access to `PROJECT-TRUTH.md`
- [ ] All agents have write access to `TASK-QUEUE.md`
- [ ] All agents understand this protocol

---

## 7. Examples

### Example 1: Delegate Backend Task

```
Gabi → Vinicius:
"CMD:TASK_START|TARGET:vinicius|DATA:Implement /api/auth/login endpoint"

Vinicius → Gabi:
"[RESPONSE:OK]
FROM: vinicius
RESULT: Task started, reading PROJECT-TRUTH.md
[END]"

... (later) ...

Vinicius → Gabi:
"[RESPONSE:DONE]
FROM: vinicius
RESULT: Endpoint implemented at port 5000
UPDATED: PROJECT-TRUTH.md with new endpoint
[END]"
```

### Example 2: Query Shared Memory

```
Gabi → Nunes:
"CMD:MEM_QUERY|TARGET:nunes|DATA:smartsolar-project-mem|current database schema"

Nunes → Gabi:
"[RESPONSE:OK]
FROM: nunes
RESULT: Found 3 tables: Users, Projects, Settings
SCHEMA: Users(id, name, email), Projects(id, name, owner_id), Settings(key, value)
[END]"
```

### Example 3: Error Handling

```
Gabi → Veras:
"CMD:TASK_START|TARGET:veras|DATA:Fix bug in production"

Veras → Gabi:
"[RESPONSE:ERROR]
FROM: veras
ERROR: Insufficient context
NEED: Which bug? Which file? What symptoms?
[END]"

Gabi → Veras:
"CMD:TASK_START|TARGET:veras|DATA:Fix login crash in AuthScreen.dart - null pointer on line 45"
```

---

*Last updated: 2026-02-26 by Gabi*
*Version: 1.0*
