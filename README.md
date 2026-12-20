# Zan.Account.UI

基于 `Zan.Gui` 标准组件的通用账户登录与会话管理弹窗包（零自绘），供 `ZanOffice`、`ZanMind`、`ZanCAD`、`ZanPS` 直接复用。

```zan
AccountLoginDialog.Show(app, "ZanMind", "zan_mind", defaultServerUrl, dataDir, currentSession, (AccountSession s) => {
    // 刷新窗口权益状态与协同 JWT
});
```
