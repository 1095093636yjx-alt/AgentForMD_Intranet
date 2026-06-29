# AgentForMD Intranet Package

AgentForMD 内网部署包。

## 下载说明

由于文件超过 6 GB，完整包被分割为 4 个分卷（每个 ≤ 1.9 GB），请下载所有分卷后合并。

### 分卷文件列表

| 文件 | 大小 |
|------|------|
| `AgentForMD_Intranet_Package.zip.part00` | 1.9 GB |
| `AgentForMD_Intranet_Package.zip.part01` | 1.9 GB |
| `AgentForMD_Intranet_Package.zip.part02` | 1.9 GB |
| `AgentForMD_Intranet_Package.zip.part03` | 774 MB |

### 合并方法

**Linux / macOS / Git Bash:**
```bash
cat AgentForMD_Intranet_Package.zip.part* > AgentForMD_Intranet_Package.zip
```

**Windows CMD:**
```cmd
copy /b AgentForMD_Intranet_Package.zip.part00 + AgentForMD_Intranet_Package.zip.part01 + AgentForMD_Intranet_Package.zip.part02 + AgentForMD_Intranet_Package.zip.part03 AgentForMD_Intranet_Package.zip
```

合并完成后即可正常解压使用。
