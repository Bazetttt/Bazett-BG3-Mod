# 安装 Bazett / Installing Bazett

模组作者 / Mod author — Astolfo · 图像素材来源 / Image source — Mooncell

适用于 Windows 上的 GitHub 发行包。建议先备份存档并关闭游戏。只选一种安装渠道，避免重复加载同一 UUID。

For the Windows download, back up your saves and close the game. Use one installation channel to avoid duplicate copies.

1. 下载 [Bazett.zip](Bazett.zip) 和 [BG3 Mod Manager](https://github.com/LaughingLeader/BG3ModManager/releases)。Download both files and open the manager.
2. 在 File → Import Mod 中选择发行 ZIP。若导入失败，解压后仅导入 Bazett.pak。info.json 无需单独安装。Import the release ZIP. If needed, extract and import only Bazett.pak. The info.json file is optional for manual installation.
3. 将 Bazett 移至 Active，保存加载顺序并导出到游戏。Move Bazett to Active, save the load order and export it to the game.
4. 启动游戏，确认已启用。新建角色时查找巴泽特主职业，清空主手试用三色卡。Launch BG3, check that Bazett is enabled, then look for the class in character creation. Keep your main hand empty to use Cards.

## 前置与排查 / Requirements and troubleshooting

- Bazett 无需任何前置模组、Lib 或 Script Extender。仅手动补发装备时需要 Script Extender 控制台。
- Bazett requires no other mods, libraries or Script Extender. The optional item recovery commands require the Script Extender console.
- 仅提供中文游戏文本。职业未出现时，检查是否已导出正确的加载顺序、是否有重复版本，再用独立测试存档排查职业或 UI 模组冲突。尚未广泛测试兼容性。
- Only Chinese game text is included. If the class is missing, check the exported order and duplicate installs. Test with a separate save and isolate other class or UI mods. Broad compatibility is untested.
- 重置职业或兼职不会补发初始装备。商人和可选补发方式见[攻略](GUIDE.md)。For respecs and multiclass characters, see the [guide](GUIDE.md) for merchants and optional recovery.

## 文件校验 / Verification

PowerShell — `Get-FileHash .\Bazett.zip -Algorithm SHA256`

SHA-256 — `583211094e4b6ff19f496939f6f8e41dffc875eb472ff7c6813df1c09d9b4922`
