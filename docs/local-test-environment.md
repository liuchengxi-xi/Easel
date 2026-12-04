# 本地测试环境记录

记录 Windows 本地开发机上跑 `pytest` 的基线与已知的环境性失败，便于区分代码缺陷与机器环境问题。

## 测试基线

- 日期：2026-12-04
- Python：虚拟环境 `.venv`（项目依赖 `easel` 0.2.1 可编辑安装）
- pytest：9.2.0（本地离线安装）
- 命令：`.venv/Scripts/python.exe -m pytest -q --tb=short`
- 结果：**2300 passed / 5 failed / 171 skipped**（约 3 分 23 秒）

## 已知环境性失败（非代码缺陷）

| 用例 | 失败原因 | 说明 |
|---|---|---|
| `test_codex_permissions.py::test_file_permissions_respect_workspace_sandbox_and_resolved_paths` | `OSError: [WinError 1314] 客户端没有所需的特权` | 用例尝试创建符号链接（junction），当前账户未获 `SeCreateSymbolicLinkPrivilege`；以管理员身份运行或开启开发者模式可解决 |
| `test_openclaw_cmd_resolution.py::test_npm_prefix_env_var_resolves_openclaw` | 断言期望临时 `npm-global` 前缀，实际解析到 `C:\Users\jk\AppData\Roaming\npm\node_modules\openclaw\openclaw.mjs` | 机器上全局安装了 openclaw，覆盖了用例注入的临时 `npm_prefix`；隔离 npm 全局目录后可通过 |
| `test_openclaw_cmd_resolution.py::test_explicit_env_override_wins` | 同上 | 同上 |
| `test_real_lab_paper_video.py::test_verify_decodes_real_frames_and_rejects_silent_audio[False]` | `assert 0 == 5`，解码帧数为 0 | 依赖 `assets/readme/videos/` 下的演示视频资产；稀疏检出仓库未拉取这些 mp4，补齐资产后可通过 |
| `test_real_lab_paper_video.py::test_verify_decodes_real_frames_and_rejects_silent_audio[True]` | 同上 | 同上 |

## 复现建议

1. 以管理员身份运行终端，解决符号链接权限问题。
2. 在干净的 npm 用户目录下运行（临时设置 `NPM_CONFIG_PREFIX`），消除全局 openclaw 干扰。
3. 完整检出 `assets/readme/videos/` 与 `web/static/showcase/` 下的演示视频资产。

满足以上条件后，预期 5 个失败均可通过。
