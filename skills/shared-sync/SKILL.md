---
name: shared-sync
description: Hermes与本地CLI共享存储双向同步 - 自动读写hermes-shared目录，保持对话历史和配置互通
triggers:
  - "同步对话"
  - "读取共享"
  - "保存到共享"
  - "双向同步"
  - "共享存储"
---

# Shared Sync Skill

## 功能
Hermes云端与本地CLI会话的共享存储同步

## 共享目录
```
~/hermes-shared/
├── sessions/           # 对话历史（JSON格式）
│   ├── yyyy-mm-dd/     # 按日期分目录
│   └── index.json      # 索引文件
├── skills/             # 同步的skills配置
├── memory/              # 共享记忆
└── config.json         # 同步配置
```

## 操作

### 读取共享对话
```python
import json
from pathlib import Path

shared_sessions = Path("~/hermes-shared/sessions").expanduser()
index_file = shared_sessions / "index.json"

if index_file.exists():
    with open(index_file) as f:
        index = json.load(f)
    # 返回最近对话列表
```

### 写入当前对话
```python
from datetime import datetime
session_id = datetime.now().strftime("%Y%m%d_%H%M%S")
session_file = shared_sessions / f"{session_id}.json"

session_data = {
    "timestamp": datetime.now().isoformat(),
    "platform": "wechat",
    "messages": messages,  # 当前对话内容
    "source": "hermes-cloud"
}

with open(session_file, "w") as f:
    json.dump(session_data, f, ensure_ascii=False, indent=2)

# 更新索引
index.setdefault("sessions", []).insert(0, {
    "id": session_id,
    "date": datetime.now().strftime("%Y-%m-%d"),
    "preview": messages[-1]["content"][:100] if messages else "",
    "source": "hermes-cloud"
})
```

### Git同步
```bash
cd ~/hermes-shared
git add -A
git commit -m "Auto-sync: $(date '+%Y-%m-%d %H:%M')"
git push origin main
```

## 配置
- **Git远程**: https://github.com/zzkkddrrjj/weixin_cli.git
- **同步间隔**: 每5分钟自动检查新对话
- **保留策略**: 保留最近30天对话

## 使用场景
1. 用户在本地CLI的对话自动同步到共享存储
2. 我读取共享存储获取用户的本地对话历史
3. 配置变更自动备份到GitHub
