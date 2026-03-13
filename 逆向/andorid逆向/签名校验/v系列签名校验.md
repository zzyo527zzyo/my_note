###  APK 签名方案差异

- **v1 签名（JAR 签名）**：基于传统 JAR 文件签名机制，仅对 APK 中的文件逐个计算摘要并签名，不保护 ZIP 元数据，易受“ZIP 污染”攻击（如在不改变文件内容的情况下插入冗余数据），兼容性最好（支持所有 Android 版本）
    
- **v2 签名（APK Signature Scheme v2）**：Android 7.0（API 24）引入的全文件签名方案，对整个 APK 文件生成固定格式的签名块，保护文件内容、结构与元数据，有效防御 ZIP 中间插入攻击，提升完整性校验强度
    
- **v3 签名（APK Signature Scheme v3）**：Android 9（API 28）新增，支持密钥轮换（key rotation），允许应用在更新时安全地更换签名密钥，并通过 `apksigner` 工具链维护签名历史，增强长期维护安全性
    
- 早期版本的 `Android Studio` 在打包时允许手动选择签名方案（v1、v2 或两者），但从较新版本开始默认启用推荐配置。经测试，当前版本默认采用 **v2 签名方案**，以兼顾安全性和兼容性

### v1
```
> > 签名算法: SHA256withRSA
基于jar包进行签名校验
第一步对所有文件做SHA-1消息摘要计算放入MANIFEST.MF文件中的，系统安装时会重新计算每个文件的 SHA-1 值，与MANIFEST.MF中记录的对比，如果不同 → 说明被篡改。
第二步对MANIFEST.MF文件本体做SHA-1消息摘要计算，计算出来的字段名叫做SHA1-Digest-Manifest，在CERT.SF中
第三步对SHA1-Digest-Manifest进行私钥加密，最后写入RSA中。
解密：CERT.RSA中存放着数字证书，签名算法：SHA256withRSA，RSA公钥
```
CERT.RSA    ← 签名文件（包含证书和公钥）
│   ├── CERT.SF    ← 签名清单文件
│   └── MANIFEST.MF ← 文件清单
### v2
```
> > 签名算法: SHA256withRSA
> > v2签名是对整个APK文件进行签名，并且把签名信息放入apk压缩包里面
```
### v3
```
> > 签名算法: SHA256withRSA
v3签名信息和v2放在同一个位置，v3支持密钥轮换，也就是支持更换密钥库
```
### v4
```
> > 签名算法: SHA256withRSA
- 当你在 Android Studio 点击 ⚡ Apply Changes不重启 App 只更新代码，
- 系统会通过 ADB 发送一个修改后的 dex 或资源文件相当于“小补丁”，
- v4 签名（.idsig文件）用来快速验证这个“补丁”是否来自原始 APK 的合法开发者，
- 如果验证失败，系统拒绝加载，防止被注入恶意代码。
```
### android版本
```
enableV1Signing true // 支持 Android 1.0 ~ 6.0 
enableV2Signing true // 支持 Android 7.0+
如果minSdkVersion 小于24，设置v1就会没有效果
```
### 为旧版 Android 设计 + 闪退
```
你看到的为旧版 Android 设计 + 闪退，是因为游戏的targetSdkVersion太低
```
### 自动签名
```
❗ “底层自动完成 v1-v3 的签名校验” —— 这句话是对的。  
✅ `enableV1Signing = true` 不会“开启”或“强制”某个签名方案，它只是控制是否生成 v1 签名文件。
```

```
android {
    signingConfigs {
        release {
            storeFile file("my-release-key.jks")
            storePassword "your-password"
            keyAlias "my-key"
            keyPassword "your-password"
        }
    }

    buildTypes {
        release {
            signingConfig signingConfigs.release

            // 可选：显式控制签名行为
            enableV1Signing = true   // 启用 v1 签名（兼容老设备）
            enableV2Signing = true   // 启用 v2 签名（推荐）
            enableV3Signing = true   // 启用 v3 签名（新设备推荐）
        }
    }
}
```
### 签名效果检验
```
C:\Users\wangdaye\AppData\Local\Android\Sdk\build-tools\34.0.0\apksigner verify -v  C:\Users\wangdaye\Desktop\app-release.apk	 
```
### 配置环境变量后
```
apksigner verify -v C:\Users\rivotek\Desktop\app-release.apk
```