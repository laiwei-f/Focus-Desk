# Focus Desk (Tauri v2 绿色版)

基于 **Tauri v2（纯 Rust + WebView2）** 构建的番茄钟与待办清单桌面应用，无需 Node.js，编译产物为单个绿色免安装 `Focus-Desk.exe`。
<img width="2080" height="1540" alt="image" src="https://github.com/user-attachments/assets/3e8f8b5d-4a28-427d-b31d-ea46f84cb71a" />

## 云端编译绿色 `.exe` 步骤

1. 将本文件夹内的所有文件（注意包含隐藏目录 `.github/workflows/build.yml`）上传到 GitHub 仓库的 `main` 分支：
   - https://github.com/laiwei-f/Focus-Desk
2. 打开仓库顶部的 **Actions** 标签页，等待 `Build Portable Windows Exe` 运行完成（绿色对勾）。
3. 点击该次运行记录，在底部的 **Artifacts** 区域下载 `Focus-Desk-Windows-Portable`。
4. 解压后直接双击 `Focus-Desk.exe` 即可运行（Windows 10/11 已内置 WebView2）。

## 本地编译（如已安装 Rust + MSVC Build Tools）

```bash
cargo build --release --manifest-path src-tauri/Cargo.toml
```

编译后的单文件绿色程序位于 `src-tauri/target/release/focus-desk.exe`。
