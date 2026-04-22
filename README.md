# nvim-config

个人 Neovim 配置，基于 [lazy.nvim](https://github.com/folke/lazy.nvim) 包管理器。

## 目录结构

```
~/.config/nvim/
├── init.lua                          # 入口文件
├── lua/
│   ├── basic.lua                     # 基础编辑设置
│   ├── keybindings.lua               # 按键映射
│   ├── colorscheme.lua               # 主题配置
│   ├── config/
│   │   └── lazy.lua                  # lazy.nvim 引导与配置
│   ├── plugin-config/
│   │   └── lsp-server.lua            # LSP 服务器启用
│   └── plugins.lua                   # 插件定义（lazy.nvim spec）
└── lazy-lock.json                    # 插件版本锁定
```

## 基础设置

| 设置项 | 值 | 说明 |
|---|---|---|
| encoding | UTF-8 | 文件编码 |
| number / relativenumber | true | 相对行号 |
| cursorline | true | 高亮当前行 |
| tabstop / shiftwidth | 2 | 缩进 2 空格 |
| expandtab | true | 空格替代 Tab |
| ignorecase / smartcase | true | 智能大小写搜索 |
| hlsearch | false | 搜索不高亮 |
| wrap | false | 禁止折行 |
| mouse | a | 启用鼠标 |
| backup / swapfile | false | 禁止备份/交换文件 |
| termguicolors | true | 真彩色支持 |
| timeoutlen | 500 | 快捷键等待时间 |
| scrolloff | 8 | 光标上下保留行数 |

## 插件列表

| 插件 | 描述 | 加载方式 | 依赖项 |
|---|---|---|---|
| [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter) | 语法高亮与代码折叠 | lazy=false | 无 |
| [tokyonight.nvim](https://github.com/folke/tokyonight.nvim) | 主题 | lazy=false, priority=1000 | 无 |
| [oil.nvim](https://github.com/stevearc/oil.nvim) | 文件管理器 | lazy=false | mini.icons |
| [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim) | 模糊查找器 | 默认懒加载 | plenary.nvim, telescope-fzf-native.nvim |
| [bufferline.nvim](https://github.com/akinsho/bufferline.nvim) | Buffer 标签页 | 默认懒加载 | nvim-web-devicons |
| [lualine.nvim](https://github.com/nvim-lualine/lualine.nvim) | 状态栏 | 默认懒加载 | nvim-web-devicons |
| [mason.nvim](https://github.com/mason-org/mason.nvim) | LSP/格式化工具管理 | 默认懒加载 | 无 |
| [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig) | LSP 配置 + treesitter 安装/折叠 | 默认懒加载 | 无 |
| [nvim-cmp](https://github.com/hrsh7th/nvim-cmp) | 自动补全 | InsertEnter | cmp-vsnip, cmp-nvim-lsp, cmp-buffer, cmp-path, cmp-cmdline, vim-vsnip |
| [conform.nvim](https://github.com/stevearc/conform.nvim) | 代码格式化（保存时自动格式化） | 默认懒加载 | 无 |
| [nvim-autopairs](https://github.com/windwp/nvim-autopairs) | 自动补全括号 | InsertEnter | 无 |
| [render-markdown.nvim](https://github.com/MeanderingProgrammer/render-markdown.nvim) | Markdown 渲染增强 | 默认懒加载 | nvim-treesitter, nvim-web-devicons |

## LSP 服务器

通过 `vim.lsp.enable()` 启用：

- **lua_ls** — Lua
- **pyright** — Python

LSP 服务器需通过 Mason 安装，或手动安装到 PATH。

## 代码格式化

通过 conform.nvim 在保存时自动格式化：

| 语言 | 格式化工具 |
|---|---|
| Lua | stylua |
| Python | isort → black |
| JavaScript | prettierd / prettier |

## 快捷键

Leader 键: `空格`

### 窗口管理

| 快捷键 | 模式 | 功能 |
|---|---|---|
| `sv` | Normal | 垂直分屏 |
| `sh` | Normal | 水平分屏 |
| `sc` | Normal | 关闭当前窗口 |
| `so` | Normal | 关闭其他窗口 |
| `Alt+h/j/k/l` | Normal | 窗口间跳转 |
| `Ctrl+Left/Right` | Normal | 左右调整宽度 (+-2) |
| `s, / s.` | Normal | 左右调整宽度 (+-20) |
| `sj / sk` | Normal | 上下调整高度 (+-10) |
| `Ctrl+Down/Up` | Normal | 上下调整高度 (+-2) |
| `s=` | Normal | 等比例窗口 |

### 编辑

| 快捷键 | 模式 | 功能 |
|---|---|---|
| `< / >` | Visual | 缩进并保持选中 |
| `J / K` | Visual | 上下移动选中文本 |
| `p` | Visual | 粘贴不覆盖寄存器 |
| `Ctrl+h / Ctrl+l` | Insert | 跳到行首/行尾 |

### 滚动

| 快捷键 | 模式 | 功能 |
|---|---|---|
| `Ctrl+j / Ctrl+k` | Normal | 上下滚动 4 行 |
| `Ctrl+u / Ctrl+d` | Normal | 上下滚动 9 行 |

### 退出

| 快捷键 | 模式 | 功能 |
|---|---|---|
| `q` | Normal | 退出 |
| `qq` | Normal | 强制退出 |
| `Q` | Normal | 全部强制退出 |

### 插件快捷键

| 快捷键 | 模式 | 功能 |
|---|---|---|
| `<Leader>m` | Normal | 打开 Oil 文件管理器 |
| `Ctrl+p` | Normal | Telescope 查找文件 |
| `Ctrl+f` | Normal | Telescope 全局搜索 |
| `Ctrl+h / Ctrl+l` | Normal | BufferLine 切换 Tab |
| `Ctrl+w` | Normal | 关闭当前 Buffer |
| `Tab / Shift+Tab` | Insert | 补全菜单上下选择 |
| `Enter` | Insert | 确认补全 |

### 终端

| 快捷键 | 模式 | 功能 |
|---|---|---|
| `Esc` | Terminal | 退出终端模式 |

## Treesitter 已安装语言

Python, JavaScript, Lua, Markdown, Vimdoc, Vim

## 安装

```bash
# 克隆配置
git clone <repo-url> ~/.config/nvim

# 启动 nvim，lazy.nvim 会自动安装并下载所有插件
nvim

# 安装 LSP 服务器（在 nvim 中执行）
:MasonInstall lua-language-server pyright
```
