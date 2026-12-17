# PhotoCraft 原生动态画笔补丁包 v1.0.0

这份补丁把“原生动态虚线与三角齿”的源码改动带到上游 PhotoCraft，让虚线和三角齿不再只是
ABR 固定印章，而是按路径实时绘制。它包含空心/实心三角齿、交替/单侧方向，以及
`.pcbrushpack` 数据包的导入。

## 结论先说

- 这是**源码补丁**，不是 `git format-patch` 之外的独立插件。
- 应用补丁后仍需 `cargo build` 生成主程序；以后上游更新后再次应用。补丁不是二进制热插拔。
- 补丁只在记录的基线及当时的上游 `main` 上验证过 `git apply --check`。上游若改了我们触及的
  文件，可能有冲突，需要 rebase；它不是永远不会冲突的免维护插件。
- 真正的零重编译画笔插件需要上游提供画笔引擎扩展接口。目前上游只对外提供滤镜类 WASM 插件，
  不能挂接落笔生成。最可持续的办法是把这个补丁提交给上游；本次没有替你向 GitHub 发布。

## 适用的上游版本

- 生成基线：`storytold/photocraft` 仓库 `main`，提交
  `70bc214c87a4404ae9d19b17e0475c811c9162f7`。
- 本工作区清单中的版本号是 `0.24.6`，但源码主体对应当前上游 main；**本补丁不针对旧的
  v0.24.6 tag `3d66f4ef4`**。如果你手上的源码是旧 tag，请从上游 main 检出后再应用。
- 不含 `Cargo.lock`：没有新增依赖，不需要携带本机的依赖解析变化。

## 应用

要求：Git、Rust 工具链（仓库的 `rust-toolchain.toml` 指定 1.100.0）。

```powershell
git clone https://github.com/storytold/photocraft.git photocraft
Set-Location photocraft
git checkout 70bc214c87a4404ae9d19b17e0475c811c9162f7

# 先检查，不改文件
git apply --check --binary "C:\path\to\0001-native-brush-enhancement-pack.patch"

# 应用（--binary 不能省：补丁含 docs 里的 PNG 预览）
git apply --binary "C:\path\to\0001-native-brush-enhancement-pack.patch"

# 构建动态版主程序
cargo build -p photocraft --features heif
```

也可以使用本目录脚本自动检查、应用并构建：

```powershell
.\apply-and-build.ps1 -Repo C:\path\to\photocraft -Build
```

不带 `-Build` 只应用补丁。脚本在 `git apply --check` 失败时会停止，不会修改源码。

构建后的程序在 `target\debug\photocraft.exe`。要使用实心/空心三角齿，启动后导入源码树中的
`examples\brush-packs\toothed-lines.pcbrushpack`（同一包 4 个预设），再在 Brushes 面板选择：

- `Alternating Toothed Line` / `One-sided Toothed Line`：空心；
- `Alternating Filled Toothed Line` / `One-sided Filled Toothed Line`：实心。

也可以在 Brushes 面板导入 `examples\brush-packs\dashed-brushes.pcbrushpack`。

## 补丁包含什么

- `crates/paint`：`Dash` / `Teeth` 画笔设置；沿路径弧长的虚线过滤；原生三角齿走笔器
  （空心轮廓、`filled: true` 的实心三角）；对应单测。
- `crates/engine-core`：画笔字段校验；`brush.presets.importPack` 命令。
- `crates/engine-paint`：导入包后通过普通 `paint.stroke` 绘制的集成测试。
- `crates/ui-egui`：`.pcbrushpack` 文件过滤器、Import Brushes 入口、画布预览缓存签名。
- `crates/automation`：把新导入命令纳入路径授权策略。
- 文档与示例：`docs/brush-packs.md`、两个 `.pcbrushpack` 示例、预览图片及署名更新。

不包含已编译的 `.exe`、已发布的便携目录、ABR 兼容包或其他 `release/` 产物；那些是单独的
交付物，不是这个上游源码补丁的一部分。

## 已做验证

- 在工作区应用后的源码上：
  - `cargo test -p photocraft-paint teeth_tests --lib`：4 项通过（含实心内部/空心透明、
    单侧限制与细基线连续）。
  - `cargo test -p photocraft-engine-paint dashed_brush_tests --lib`：4 项通过（含 4 个预设
    导入与空心/实心绘制）。
  - `cargo clippy -p photocraft-paint --all-targets -- -D warnings`：通过。
  - 原生 CLI 实际绘制四种三角齿预设成功。
- 补丁本身：在干净的 `70bc214...` 对应基线文件上 `git apply --check --binary` 通过，并实际
  `git apply --binary` 成功。

未做：未把补丁推到 GitHub；没有在上游 CI 跑全套 workspace 测试；未验证上游之后新增的提交。

## 以后怎么跟上游

这是补丁方式必须接受的边界：上游更新不会自动带上它。

1. 拉取上游新版源码到独立 checkout。
2. 先运行 `.\apply-and-build.ps1 -Repo <路径>`（或先 `git apply --check`）。
3. 若干净应用就重新构建即可；若有冲突，说明上游改到了相关文件，需要把补丁 rebase 到新基线。
4. 长期方案是向上游提交这项功能的 PR/设计，让它进入正式版本；届时不再需要本地补丁。

这个补丁包不会影响你已经安装的便携动态版或之前的 ABR 包。
