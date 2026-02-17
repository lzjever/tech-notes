# Playwright 安装指南 - Arch Linux

本文档记录了在 Arch Linux 上安装 Playwright 时遇到的问题、探索过程和解决方案。

## 环境信息

- **系统**: Arch Linux
- **Python**: 3.14.2
- **Playwright**: 1.58.0
- **安装日期**: 2026-02-17

## 安装结果

| 浏览器 | 状态 | 备注 |
|--------|------|------|
| Chromium | ✅ 可用 | |
| Firefox | ✅ 可用 | |
| WebKit | ❌ 不可用 | 缺少 Ubuntu 特有的 flite 库 |

---

## 完整安装步骤

### 1. 安装系统依赖

```bash
sudo pacman -S --needed core/nss core/nspr extra/at-spi2-core extra/libcups extra/libdrm \
  core/dbus extra/libxcb extra/libxkbcommon extra/libx11 extra/libxcomposite \
  extra/libxdamage extra/libxext extra/libxfixes extra/libxrandr extra/mesa \
  extra/pango extra/cairo extra/alsa-lib extra/xorg-server-xvfb
```

### 2. 安装 pipx（用于全局 CLI 工具）

```bash
sudo pacman -S python-pipx
```

### 3. 安装 Playwright CLI

```bash
pipx install playwright
```

### 4. 下载浏览器

```bash
playwright install
```

### 5. 安装 ICU 74（WebKit 依赖，可选）

```bash
yay -S icu74
```

---

## 遇到的问题及解决

### 问题 1: externally-managed-environment

**现象**:
```
error: externally-managed-environment
× This environment is externally managed
```

**原因**: Arch Linux 遵循 PEP 668，不允许直接用 pip 安装到系统 Python。

**解决方案**:
```bash
# 方法1: 使用 pipx（推荐用于 CLI 工具）
pipx install playwright

# 方法2: 使用虚拟环境
python -m venv venv
source venv/bin/activate
pip install playwright
```

---

### 问题 2: 缺少系统依赖

**现象**:
```
Host system is missing dependencies to run browsers.
```

**解决方案**: 安装必要的系统库：
```bash
sudo pacman -S --needed core/nss core/nspr extra/at-spi2-core extra/libcups \
  extra/libdrm core/dbus extra/libxcb extra/libxkbcommon extra/libx11 \
  extra/libxcomposite extra/libxdamage extra/libxext extra/libxfixes \
  extra/libxrandr extra/mesa extra/pango extra/cairo extra/alsa-lib \
  extra/xorg-server-xvfb
```

---

### 问题 3: WebKit 无法启动 - 缺少 ICU 74

**现象**:
```
libicudata.so.74 => not found
libicui18n.so.74 => not found
libicuuc.so.74 => not found
```

**原因**: WebKit 是为 Ubuntu 编译的，依赖 ICU 74，而 Arch Linux 默认安装 ICU 78。

**解决方案**:
```bash
yay -S icu74
```

---

### 问题 4: WebKit 无法启动 - 缺少 flite 库（未解决）

**现象**:
```
libflite_cmu_grapheme_lang.so.1 => not found
libflite_cmu_grapheme_lex.so.1 => not found
libflite_cmu_indic_lang.so.1 => not found
libflite_cmu_indic_lex.so.1 => not found
symbol lookup error: undefined symbol: cmulex_init
```

**原因分析**:

1. WebKit 的 Linux 版本是针对 Ubuntu 编译的
2. Ubuntu 的 `flite` 包包含了额外的语音合成模块（grapheme, indic）
3. 这些模块在 Arch Linux 的 `flite` 和 AUR 的 `flite1` 包中都不存在
4. `flite` 2.2 版本的 ABI 与 WebKit 不兼容
5. `flite1` 1.4 版本缺少 grapheme 和 indic 模块

**尝试过的方案**:

| 方案 | 结果 |
|------|------|
| 安装 `flite` 2.2 | 库存在但版本不兼容 |
| 安装 `flite1` 1.4 (AUR) | 缺少 grapheme/indic 模块 |
| 创建符号链接到现有库 | 符号名不匹配 (`cmulex_init` vs `cmu_lex_init`) |
| 编译 flite 1.4 源码 | 源码中不包含 grapheme/indic 模块 |

**结论**: WebKit 在 Arch Linux 上暂时无法使用，建议使用 Chromium 或 Firefox 替代。

**替代方案**:
- 使用 Chromium 或 Firefox 进行测试
- 如需 WebKit，可在 Docker 容器中运行 Ubuntu 版本

---

## 使用示例

### Python 代码示例

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    # Chromium
    browser = p.chromium.launch(headless=True)
    page = browser.new_page()
    page.goto('https://example.com')
    print(f'Title: {page.title()}')
    browser.close()

    # Firefox
    browser = p.firefox.launch(headless=True)
    page = browser.new_page()
    page.goto('https://example.com')
    print(f'Title: {page.title()}')
    browser.close()
```

### 异步版本

```python
import asyncio
from playwright.async_api import async_playwright

async def main():
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)
        page = await browser.new_page()
        await page.goto('https://example.com')
        print(f'Title: {await page.title()}')
        await browser.close()

asyncio.run(main())
```

---

## 参考资源

- [Playwright 官方文档](https://playwright.dev/python/)
- [Playwright Arch Linux 安装指南](https://yuceltoluyag.github.io/en/playwright-arch-linux-kurulum/)
- [Arch Wiki - Python](https://wiki.archlinux.org/title/Python)
- [PEP 668 - Externally Managed Environments](https://peps.python.org/pep-0668/)

---

## 总结

在 Arch Linux 上安装 Playwright 的关键点：

1. **使用 pipx 或虚拟环境** - 避免系统 Python 环境问题
2. **安装完整系统依赖** - 即使是 headless 模式也需要 GUI 相关库
3. **Chromium 和 Firefox 可正常使用** - 满足大部分测试需求
4. **WebKit 暂不可用** - Ubuntu 特有的 flite 库无法在 Arch 上解决

如果只需要 Web 自动化测试，Chromium 和 Firefox 完全足够。WebKit 的缺失不会影响大多数使用场景。
