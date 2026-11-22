# auto_station_check - 岗位检查自动化工具

基于 Python + Edge WebDriver 的轻松夜答「岗位检查」自动化工具，每分钟轮询一次，7x24h 不间断运行。

---

## 自动化流程

1. 打开列表页 `https://rm.vankeservice.com/easycheck/#/postCheck/list`
2. 切一次「已检查 / 未检查」标签，触发数据刷新（首次进入列表是空态）
3. 检测待检查项（`.adm-pull-to-refresh-content > .bg-white.rounded`），无则本轮结束
4. 点击第一项进入「岗位检查详情」
5. 点击底部「岗位情况反馈」
6. 在弹层中选择「处理其他工作来不及答题」
7. 点击「确认」提交（提交成功后记入当日汇总日志）
8. 本轮结束，等待到下一分钟整再重复

> 单轮最多处理 `MAX_ITEMS_PER_CYCLE`（默认 20）项，剩余的下轮继续；提交失败会立即结束本轮，避免重复点同一项。

## 账号与 token

不使用配置文件，账号与选项文案硬编码在 `src/auto_station_check/core.py` 顶部：

```python
MOBILE = "18208475905"
PASSWORD = "H@ml000711"
REASON = "处理其他工作来不及答题"
TOKEN_API = "https://aec.kyrian.asia/api/get-access-token"
```

启动（及每次重建驱动）时 `POST TOKEN_API`，body `{"mobile","password"}`，取响应里的 `access_token` 写入 cookie `access_token_easycheck`，无需手动维护 JWT。

token 会缓存到运行目录下的 `cache` 文件（JSON）：

```json
{"access_token": "...", "obtained_at": 1794224847, "expires_at": 1794829649, "mobile": "..."}
```

- 启动时优先读 `cache`，未临近过期就直接复用，不打接口；
- 运行中每分钟检查一次，剩余有效期不足 `REFRESH_AHEAD`（默认 1 小时）就重新获取并更新 cookie；
- `expires_at` 取自 JWT 的 `exp`（上限 7 天，**只是上限，服务端会提前作废**）；token 不是 JWT 时按获取时间 + 1 天兜底；
- **页面弹出「请求异常」Toast 说明 token 已失效**：此时立即重取 token、更新 cookie 并重新打开列表页重试（不依赖 exp 判断，失效的 token 在页面上只表现为空列表 + 一闪而过的提示）；
- 文件损坏、账号不匹配时自动忽略并重新获取。

## 快速开始

```bash
make setup   # 创建 venv 并安装依赖（含同仓库的 easycheck_manager）
make run     # 运行
make test    # 测试
make build   # PyInstaller 打包
```

或直接：

```bash
python -m auto_station_check
```

## 恢复「确认」动作

编辑 `src/auto_station_check/core.py` 的 `_step_6_confirm()`，解开注释并删掉最后一行 `return False`。

## 项目结构

```
auto-station-check/
├── src/auto_station_check/
│   ├── __main__.py          # 入口（驱动自检 + 主循环）
│   ├── config_loader.py     # config.toml 读取
│   └── core.py              # 岗位检查流程
├── tests/
├── config.toml
├── Makefile
└── pyproject.toml
```
