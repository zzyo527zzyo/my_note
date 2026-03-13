
## 初始化
### 设置你的用户名和邮箱
```
git config --global user.email "your-email@example.com" 
```

```
git config --global user.name "Your Full Name"
```

### 检查设置成功

^d55b1c

```
git config --list
```

## 本地仓库
### 初始化本地仓库
```
git init
```

### 添加本地仓库代码到暂存区
```
git add .
```

### 查询状态
```
git status
```

### 取消暂存
```
git reset 文件名
```

### 推送暂存区代码到版本库
```
git commit -m "Initial commit: add source code"
```

### 回退版本
```
git reset --hard 版本号
```

### 查看日志
```
git log
```

## 远程仓库

### 远程仓库名称 默认(origin)
```
git remote
```

### 远程仓库地址 
```
git remote -v
```

### 克隆远程仓库到本地
```
cd 文件夹名
git clone https://github.com/AstrBotDevs/AstrBot
```

### 本地仓库关联github仓库
```
git remote add origin https://github.com/zzyo527zzyo/-android.git
```

### 删除关联关系
```
git remote remove origin
```

### 修改关联仓库
```
git remote set-url origin git@github.com:zzyo527zzyo/-android.git
```

### 推送代码到 GitHub

```
git push -u origin main
```

### 拉取代码
```
git pull origin main
```

###  设置代理 
```
git config --global http.proxy http://127.0.0.1:19090 
git config --global https.proxy http://127.0.0.1:19090 # 测试是否能访问
```

## 分支
### 查看分支
```
git branch 本地
git branch -r 远程
git branch -a 本地+远程
```

### 创建分支
```
git branch 分支名
```

### 切换分支
```
git checkout 分支名
```

### 合并指定分支到当前分支
```
git merge 分支名
```

### 推送分支到远程仓库
```
git push origin 分支名
```

### 删除分支
```
git branch -d 分支名
```

## 标签
### 查看标签
```
git tag
```
### 创建标签
```
git tag 标签名
```
### 推送标签
```
git push origin 标签名
```
### 把标签剪出为一个分支
```
git checkout -b 分支名 标签名
```
## ✅ 解决方案：创建 .ssh 文件夹并生成密钥

### ✅ 步骤一：创建 .ssh 文件夹

在 Git Bash 中运行：
```
mkdir ~/.ssh
```

> 这会在 `C:\Users\wangdaye\.ssh` 创建文件夹（自动映射）

---

### ✅ 步骤二：生成 SSH 密钥

```
ssh-keygen -t ed25519 -C "your-email@example.com"
```

> 把 `your-email@example.com` 换成你 GitHub 账号绑定的邮箱。


```
Enter file in which to save the key (/c/Users/wangdaye/.ssh/id_ed25519): ← 直接回车
Enter passphrase (empty for no passphrase): ← 直接回车（不设密码）
Enter same passphrase again: ← 直接回车
```

✅ 完成后会看到：

```
Your identification has been saved in /c/Users/wangdaye/.ssh/id_ed25519
Your public key has been saved in /c/Users/wangdaye/.ssh/id_ed25519.pub
```

---

### ✅ 步骤三：复制公钥到 GitHub

```
cat ~/.ssh/id_ed25519.pub
```

你会看到类似内容：

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... your-email@example.com
```

👉 复制这一整行。

---

### ✅ 步骤四：添加到 GitHub

1. 打开：https://github.com/settings/keys
2. 点击 **“New SSH key”**
3. Title：填 `My PC` 或其他名字
4. Key：粘贴刚才复制的内容
5. 点击 **Add SSH key**

---

### ✅ 步骤五：测试连接

运行：

```
ssh -T git@github.com
```

如果看到：

```
Hi zzyo527zzyo! You've successfully authenticated, but GitHub does not provide shell access.
```

🎉 成功！

---

### ✅ 步骤六：修改远程地址并推送


//删除关联关系
```
git remote remove origin
```
//建立关联
```
git remote add origin git@github.com:zzyo527zzyo/passjun.git
```
//修改关联
```
git remote set-url origin git@github.com:zzyo527zzyo/-android.git
```

```
git push -u origin main
```

---

## 🔍 如果远程和本地仓库不一致


### 拉取远程内容（会自动合并）

```
git pull origin main --rebase
```


---

## ✅ 最终验证

运行以下命令检查是否成功：


```
ls ~/.ssh
```

应该输出：

```
id_ed25519     id_ed25519.pub
```

然后运行：

```
ssh -T git@github.com
```

看到欢迎信息就说明一切正常！