# slides-builder

Markdown → Reveal.js 课件编译器，本站 `teaching/*.html` 的唯一生成来源。

移植自 [feynman / jyyslide-md](https://github.com/zweix123/jyyslide-md) 的 Markdown 方言，
补上了公式保护、静态资源同步、无用图片与过期页面的清理。

## 依赖

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
```

## 用法

```bash
# 在站点仓库根目录执行（默认 --root 为当前目录）
python3 tools/slides-builder/build_slides.py              # 编译 slides/**/*.md
python3 tools/slides-builder/build_slides.py slides/c/fork.md   # 只编译一份

# 站点在别处
python3 build_slides.py --root ../syaojun.github.io
```

参数：

| 参数 | 默认 | 说明 |
|---|---|---|
| `files...` | 空 = 全量 | 要编译的 Markdown，相对 `--root` 解析 |
| `--root` | `.` | 站点仓库根目录 |
| `--slides-dir` | `<root>/slides` | Markdown 源目录 |
| `--out-dir` | `<root>/teaching` | 生成的 HTML 目录 |

## Markdown 约定

| 写法 | 含义 |
|---|---|
| `---` | 横向换章 |
| `----` | 章节内换页 |
| `--` | 逐条显示（fragment） |
| `++++` | auto-animate 连续帧 |
| `+++++` | front-matter 分隔符（上方为 YAML） |

front-matter 支持的字段：`title`、`author`、`departments`、`bilibili`、`description` 等，
详见 `slides_template.html`。

## 输出

- 页面写到 `--out-dir`，文件名由 `slides/` 下的相对路径决定（`slides/c/fork.md` → `teaching/c-fork.html`）。
- 每次编译会把 `static/` 下的 css / reveal / katex / jyy 复制到 `<out-dir>/static/`。
- 全量编译后会删除不再有 Markdown 对应的旧页面，以及没有被任何页面引用的图片。

## 公式

`$$...$$`、`\[...\]`、`\(...\)` 会在 Markdown 处理前被挖出并原样回填，
所以公式里的 `\_`、`\\` 不会被 Markdown 吃掉；代码块里的 `$` 不受影响。
