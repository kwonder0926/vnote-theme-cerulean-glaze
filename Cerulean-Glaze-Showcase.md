# 晴空釉彩 · Cerulean Glaze 主题演示

**Cerulean Glaze** 是一款专为 [VNote 4](https://github.com/vnotex/vnote) 打造的现代化亮色护眼主题。采用纯白无滤镜基底与和谐多色语义配色，在保持长时间阅读舒适度的同时，确保 **加粗强调**、*斜体注释*、~~废弃内容~~、==重点高亮== 以及 `inline_code` 在编辑与阅读模式下都一目了然。

> **设计原则**：界面退居幕后，让内容结构与代码逻辑成为视觉焦点。纯白画布搭配柔和石青、松柏绿、鸢尾紫与朱砂玫瑰，色彩只落在真正需要区分层级的地方。

---

## 一、核心排版与语义层级

### 1. 列表与任务清单

有序列表（石青序号）与无序列表（朱砂圆点）自带清晰缩进层级：

1. **视觉护眼**：告别发灰发黄的旧式滤镜，用低饱和冷灰侧栏衬托高对比正文。
2. **代码高亮**：关键词、函数、字符串、数字与注释采用高区分度护眼色盘。
3. **细节打磨**：
   - 全套重绘双色 SVG 图标，线条比例统一；
   - 代码块右上角毛玻璃悬浮工具栏，支持一键复制与折叠；
   - 紧凑型侧边栏与悬浮圆角大纲卡片，窄屏同样舒展。

当前版本发布检查清单：

- [x] 修复 Qt 6 样式表变量解析并重构全局 QSS
- [x] 补全阅读模式 Prism 代码块行号与悬浮工具栏
- [x] 统一设置页、弹窗与侧边栏主次按钮视觉风格
- [ ] 上传实装预览截图并发布首个 GitHub Release

#### 四级标题：色板对照参考

##### 五级标题：核心语义色值速查

| 语义角色     | 十六进制色值    | 适用元素                    | 视觉定位      |
|:-------- |:--------- |:----------------------- |:--------- |
| **石青主色** | `#2563EB` | `H1` / `H2` / 主按钮 / 选中态 | 焦点引导与主交互  |
| **鸢尾绛紫** | `#7C3AED` | `H3` / 大纲 / 代码关键字       | 结构层级与语法核心 |
| **松柏纯绿** | `#15803D` | 引用块 / 字符串 / 校验成功        | 自然缓冲与正向反馈 |
| **朱砂玫瑰** | `#E11D48` | `行内代码` / 列表圆点 / 运算符     | 高辨识度微焦点   |
| **琥珀琉璃** | `#D97706` | 文件夹 / 搜索 / 数字常量         | 轻量提示与数据值  |

---

## 二、高对比度护眼代码高亮

### 1. Python 异步并发示例（多行可折叠）

```python
import asyncio
from dataclasses import dataclass
from typing import List


@dataclass
class NoteChunk:
    doc_id: str
    score: float
    content: str


async def hybrid_retrieve(
    query: str,
    whitelist: List[str],
    top_k: int = 5,
) -> dict:
    """结合向量语义与关键词检索，返回精排后的 Top-K 片段"""
    semaphore = asyncio.Semaphore(8)

    async with semaphore:
        candidates = [
            NoteChunk(doc_id=f"doc-{i}", score=0.98 - i * 0.04, content=query)
            for i in range(top_k)
        ]

    filtered = [c for c in candidates if c.score >= 0.85]
    return {
        "status": "ok",
        "whitelist_count": len(whitelist),
        "matches": len(filtered),
    }
```

### 2. YAML 配置与 Shell 命令

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: knowledge-gateway
  namespace: production
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
  template:
    spec:
      containers:
        - name: gateway
          image: ghcr.io/example/gateway:v2.4.0
          ports:
            - containerPort: 8080
```

```bash
# 克隆主题仓库并验证目录结构
git clone [https://github.com/example/vnote-theme-cerulean-glaze.git](https://github.com/example/vnote-theme-cerulean-glaze.git)
ls -la vnote-theme-cerulean-glaze/cerulean-glaze/
```

---

## 三、公式渲染与阅读节奏

支持行内公式 $f(x) = \frac{1}{\sigma\sqrt{2\pi}} e^{-\frac{(x-\mu)^2}{2\sigma^2}}$ 与独立公式块：

$$
\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

> 如果你在阅读或编辑长文档时发现任何对比度或细节问题，欢迎提交 Issue 或 Pull Request 一起完善这套主题。
