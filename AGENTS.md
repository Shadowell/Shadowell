# Repository Agent Instructions

## Git 提交与推送规范

- 每次完成本仓库的修改（如更新个人主页 `README.md`、`README_CN.md`、证书/图片资源或相关配置）并确认 `git diff` 无误后，**无需再次询问确认，直接 `git commit` 并 `git push origin main`**。
- 推送前如远端 `origin/main` 已有新提交，先执行 `git pull --rebase origin main` 解决同步后再推送，禁止强制覆盖远端历史。
- 仅提交当前任务相关的改动文件；修改个人主页内容时需同步更新 `README.md` 与 `README_CN.md`。
