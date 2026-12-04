# FastMoss 选品审批

每日选品审批页，由 GitHub Pages 发布。商品数据已加密，打开页面后需输入访问密码。

发布命令（在有 FastMoss 筛选结果、访问密码环境变量和 GitHub 凭据的环境里）：

```bash
python3 /workspace/fastmoss/approval/publish.py YYYY-MM-DD
```

发布前请设置环境变量 `FASTMOSS_PAGE_PASSWORD`（访问密码）。不要把访问密码写入本仓库。点「提交给选品专员」会复制清单，请粘贴发给选品专员。
