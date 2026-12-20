# 发布一个新版本

以 `金价油价查询`（slug：`gold-oil-monitor`）为例。

## 1. 打包并自测

- PyInstaller 用 `--onedir --windowed`（当前实际模式：exe + `_internal` 依赖目录）；整个产物目录压成 zip 即绿色版
- 在**没装 Python** 的机器（或干净虚拟机）里解压后双击 exe 跑一遍，确认不缺 DLL、不闪退

## 2. 算 SHA256 与体积

PowerShell：

```powershell
Get-FileHash .\GoldOilMonitor-1.0.0-win64.zip -Algorithm SHA256
(Get-Item .\GoldOilMonitor-1.0.0-win64.zip).Length / 1MB
```

记下哈希和 MB 数，写进 Release 正文。

## 3. 提交源码与 README（如有变动）

```bash
git add .
git commit -m "gold-oil-monitor: v1.0.0 源码"
git push
```

二进制文件不要 `git add`（`.gitignore` 已挡掉 `*.exe`）。

## 4. 网页建 Release

仓库右侧 **Releases → Draft a new release**：

1. **Choose a tag**：输入新 tag，如 `gold-oil-monitor-v1.0.0` → Create new tag
2. **Release title**：`金价油价查询 v1.0.0`
3. **正文**：复制 [templates/release-body.md](templates/release-body.md) 填好
4. **附件**：把打包好的 zip 拖进 "Attach binaries" 区域，等上传完成
5. 测试版勾选 **Set as a pre-release**；正式版直接 **Publish release**

发布后复制附件链接，形如：

```text
https://github.com/accaller/Tools/releases/download/gold-oil-monitor-v1.0.0/GoldOilMonitor-1.0.0-win64.zip
```

## 5. 回填索引

- 本仓库 `README.md` 的工具索引表：填上最新版本和下载链接
- 攻略站 `src/data/learning.ts` 对应条目：把占位按钮改成

```ts
{
  label: '下载程序包（绿色版 zip · 免安装）',
  url: 'https://github.com/accaller/Tools/releases/download/gold-oil-monitor-v1.0.0/GoldOilMonitor-1.0.0-win64.zip',
  size: '50 MB',
  external: true,
}
```

去掉 `disabled: true`，本地 `npx astro build` + 预览确认后再 push 站点仓库。

## 版本号规则

- 修 bug：`1.0.0 → 1.0.1`
- 加功能：`1.0.0 → 1.1.0`
- 不兼容改动：`1.0.0 → 2.0.0`

**已发布的附件不要覆盖替换**；发错了就删掉该 Release，换个版本号重发。
