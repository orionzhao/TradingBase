# Join Waitlist 设置说明

网站当前使用 **FormSubmit.co** 处理 Join Waitlist 表单提交（无需注册，直接使用邮箱）。

## 重要：首次使用需激活

1. 首次有人提交表单时，FormSubmit 会向 **orion@buenalab.com** 发送一封 **「Activate Form」** 邮件
2. 请点击邮件中的激活链接，完成表单激活
3. 激活后，后续提交会正常工作，新提交会发到该邮箱

## 如需更改接收邮箱

在 `assets/index-DA3v3hA-.js` 中搜索 `orion@buenalab.com`，替换为目标邮箱即可。新邮箱同样需要完成一次激活。

## 效果

- 用户输入邮箱并点击 "Join Waitlist"
- 提交成功后显示 "You've been added to the priority queue"
- FormSubmit 将提交信息发送到 orion@buenalab.com
