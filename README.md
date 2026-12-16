# 巴菲特致股东的信 · 原文档案馆（SLP 风格）

**Berkshire Hathaway Letters Archive · 1957–2026**

> 站点（自有子域）：<https://buffett.qingjianqu.cn/>　·　镜像：<https://qingjianquwenhua.github.io/berkshire-hathaway-letters/>
> 仓库：<https://github.com/Qingjianquwenhua/berkshire-hathaway-letters>

---

## 一、收录内容

| 类别 | 数量 | 年份 | 说明 |
|---|---|---|---|
| 巴菲特合伙基金致合伙人信 | 29 | 1957–1970 | 合伙时期（Partnership Letters），含年中报告与专题信 |
| 伯克希尔·哈撒韦致股东信 | 57 | 1971–2026 | 1977–2024 附伯克希尔官网原件（HTML/PDF）；2025–2026 为公开信 |
| **合计** | **86** | **1957–2026** | 英文原文，全部可在站内在线阅读与下载 |
| 年度报告（Annual Reports） | 31 | 1995–2025 | 伯克希尔·哈撒韦官网原件；1995–1997 为 HTML，1998 年起为 PDF |
| 逝世公告与悼念（In Memoriam） | 1 | 2026-12-01 | Berkshire Hathaway 官方公告《Announcement of the Passing of Warren E. Buffett》＋Greg Abel 悼文《Warren Buffett, The Great American》（官网原件 dec0126.pdf） |

> **收录界限（绝版收官）**：巴菲特本人 1957—2026 年信件至此全部收齐，不再有新增；此后继任者 Greg Abel 发布的致股东信不在本档收录范围，请见伯克希尔官网。

## 二、目录结构

```
index.html                     SLP / MSDN 风格档案馆首页（纯静态 SSR，分类大表格）
read/<年份>.html                每封信独立静态阅读页（点开即读、可下载）
search.html                    全文检索页
data/letters.js                86 封信的元数据与全文（供站内检索）
data/reports.js                年度报告索引
letters/<年份>.md              致股东信英文原文（Markdown，可下载）
letters/original/              伯克希尔官网原件（1977–2003 HTML、2004–2024 PDF）
reports/<年份>ar.pdf           年度报告（1998–2025）
reports/1995ar.html            1995 年度报告（官网 HTML 原件）
reports/1996ar.html、1997ar/   1996、1997 年度报告（官网 HTML 分章）
downloads/berkshire-letters.zip 全部信件（MD + 官网原件）打包下载
```

## 三、下载方式

- **单封**：站内每行有「MD」（Markdown 原文）与「原件」（伯克希尔官网 PDF/HTML）两个下载按钮。
- **全部信件**：[`downloads/berkshire-letters.zip`](downloads/berkshire-letters.zip)（约 8 MB）。
- **年度报告**：`reports/` 目录下逐份下载，站内「年度报告」表格亦可直点。
- **整仓**：`git clone https://github.com/Qingjianquwenhua/berkshire-hathaway-letters.git`

## 四、功能

- 全文检索（86 封信英文原文，实时命中并显示片段）
- 分类筛选：全部 / 合伙时期 1957–1970 / 年度信 1971–2024 / 特别公开信 2025–2026 / 中期·专题信
- 站内阅读器：Markdown 简易渲染（标题、段落、表格、加粗），上一篇/下一篇
- 年度报告（财务报表）专区：1995–2025 逐年下载 + 官网原页链接
- 纯静态、零外部依赖（无 CDN、无字体外链、无脚本外链），离线可读

## 五、数据来源

- 伯克希尔·哈撒韦官网信函目录：<https://www.berkshirehathaway.com/letters/letters.html>
- 伯克希尔·哈撒韦官网年度报告：<https://www.berkshirehathaway.com/reports.html>
- 1957–1976 年合伙人信与早期信、2025–2026 公开信：公开整理本（英文原文）
- 参考站点：<https://tonylin231011.github.io/buffett-letters/>、<https://buffett-letters.com/en/>

## 六、风格

SLP 风格（黑白书意）：宋体正文、黑白两色、双线页眉页脚、黑色单线表格、无圆角无渐变；全静态单页、零外部资源依赖。

## 七、版权声明

全部信件与年度报告的著作权归 **Warren E. Buffett** 与 **Berkshire Hathaway Inc.** 所有。
本仓库仅为学习、研究用途的公开资料汇编，不主张任何权利，不作商业用途；如有侵权请通知删除。
