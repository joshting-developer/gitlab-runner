# Gitlab-runner
## 用途
- 拿來執行 Docker in Docker, 可在 CI/CD 中執行 docker image 包裝等相關指令

## 未來可以再做的擴充
- 加入快取
- 建立更多 runner, 目前僅有兩部 dind(docker in docker) runner, 未來業務更重時需要再建立

## 如何使用
1. https://gitlab.mukicorp.com/admin/runners
2. 右上角 Create instance runner
3. 調整 Tags.  ex:docker
4. 根據需求決定是否跑沒有 tag 的 job (Run untagged jobs是否勾選)
5. 下一步
6. 選擇 Linux
7. 回到專案內 複製 .env.example 成 .env
8. 把 .env 內的 token 改成 gitlab 頁面上 Step 1 中所顯示的 Token
9. 執行 docker compose up -d
10. 頁面點選 View runners