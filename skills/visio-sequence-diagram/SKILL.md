---
name: "visio-sequence-diagram"
description: "当用户要画 Visio 风格时序图（黑白灰线框、灰色激活条、自调用回环）时使用；含参考图测量、SVG+PNG 生成与原生 .vsdx 组装流程、可复用脚本与关键坑。"
---

# Visio 风格时序图（SVG / PNG / 原生 VSDX）

把任意业务流程画成参考图那样的 Visio 时序图：白底黑线、左上切角标签页、小人 + 方框参与者、灰色激活条、虚线生命线、自调用回环。默认画布 542×671。

## 何时触发

- 用户说「画一个 Visio 的时序图」「参考这张图片绘制一个 visio 的时序图」「时序图 / 顺序图，风格颜色一致」。
- 用户给出一张 Visio 时序图截图，要求同风格 + 自己设计业务逻辑；或追问「生成 .vsdx 麻烦吗 / 给个能编辑的 Visio 文件」。

## 交付物

- 首选：`<名称>.svg`（矢量，可拖入 Visio / Word / PPT）+ `<名称>.png`（3× 高清，1626×2013，白底）。
- 用户要原生可编辑文件时：`<名称>.vsdx`（原生 Visio 形状，不是嵌入图片）。
- 用中文文件名（如 `灰度发布时序图.svg`），存到用户指定目录或本次输出目录，最后用 `present_files` 呈交。
- 如实说明验证边界：.vsdx 已用 LibreOffice 导入渲染校验；如果环境里没有 Visio 本体，不要声称「在 Visio 里已验证过」。

## 快速流程

1. 有参考图先量图（附录 C）：提取外框、标签页、方框、生命线、激活条、箭头的坐标与颜色。
2. 自拟业务：2 个参与者（用户 + 自动化系统），5 条主消息 + 5 个系统自调用（可增删，但要重排 y 坐标）。
3. 用附录 A 生成 SVG → cairosvg 出 PNG。
4. 若要可编辑文件，用附录 B 组装 .vsdx（模板来自 pip 包 `vsdx` 的 `media/media.vsdx`）。
5. 质检清单通过后呈交。

## 视觉规范（542×671 基准，单位 px）

- 画布：542×671 白底；SVG 设 `width=1084 height=1342 viewBox="0 0 542 671"`。
- 颜色：主线/文字 `#000000`；激活条填充 `#BFBFBF`；系统方框边 `#AAAAAA`；小人图标 `#A9ABAD`；纯白底。
- 字体：`Microsoft YaHei, 'PingFang SC', 'Noto Sans CJK SC', 'Hiragino Sans GB', sans-serif`（SVG 里按此顺序；PNG 渲染时见下）。
- 字号：标签页 12.2；参与者名字 16（系统框文字 15.5）；消息/自调用标签 13。
- 外框：rect x=31 y=20 w=440 h=625.5，线宽 2（覆盖 30..472 × 19..646）。
- 标签页：多边形 `31,20 136,20 136,38.5 128.5,46 31,46`，白填充黑 2px 边；文字左对齐 x=36、基线 y≈38.3。
- 用户方框：x=59 y=122 w=68 h=34，白底黑边 1.7，文字「用户」居中（中心约 93,139.4）。
- 系统方框：x=230 y=103 w=114 h=53，白底 #AAAAAA 1.2 边。框内文字拆两行：第一行 6 个汉字，第二行 1 个字（例如「自动化发布平」/「台」，仿照参考图「自动化验证工」/「具」），两行居中。
- 小人图标：bbox 约 x81..104、y71..117，灰色 #A9ABAD、1.5px：头圆 c(93,75.7) r5.05；肩线 y≈82.7；外侧手臂 x≈81.7 与 104.1 到 y≈103.5；袖口底横线 y≈103.5；躯干/腿侧 x≈85.8 与 99.8（y=95→117.4）；底边 y=117.4；中腿线 x=92.8（y=99→117.4）。SVG 完整 path 见附录 A。
- 生命线：x=93 与 x=287，y=156→610；黑 1.4px，dasharray `10.5 5.5`。
- 主消息箭头（5 条）：y = 202, 283.5, 352, 403, 487；箭杆 x=98.2→270、粗 1.5；箭头三角 tip(281, y)、底边 x=267.6、半高 5.4；标签居中 x=189.5、基线 y−5.8（视觉中心约为 y−10.5）、13px。
- 自调用回环（top,bottom）：(234,257)、(297,325)、(356,382)、(407,433)、(495,514)。顶线 x=291.5→322.5；右侧竖线 x=322.5；底线向右→左箭尖 (298.2,bottom)、箭头底边 x=310.7、半高 5.3；标签左对齐 x=338、13px；单行基线 = cy+3.7；双行基线 = cy−2.3 与 cy+11.5（cy=(top+bottom)/2）。
- 激活条：填充 #BFBFBF，黑边 1.2。
  - 用户长条：x=87.5 y=202 w=10.5 h=382
  - 系统主条：x=281.5 y=201 w=10 h=392
  - 系统小条（x=287.4, w=10.4，y/h 分别为）：247/23、315.5/22.5、372.5/30.5、418/30、513/23。
- 绘制层级（先画在下）：外框 → 标签页 → 标签文字 → 生命线 → 消息箭头及标签 → 回环及标签 → 激活条 → 小人 → 方框 → 文字。
- 内容变体：若消息/回环数量不同，在 y≈200..590 区间重新均匀排布；每个回环顶端在一条主消息之后约 30px，箭头 y 与用户动作一一对应即可。

## 业务内容设计

- 两个参与者：`用户` + 6 字的自动化系统（如「自动化发布平台」「自动化验证工具」「自动审核引擎」）。
- 5 条用户→系统主消息（4–6 个汉字）+ 5 个系统自调用（4–7 个汉字，允许其中 1 个是两行标签）。
- 示例（已用）：灰度发布 —— 主消息：新建发布单 / 编辑发布单 / 调整灰度比例 / 配置监控指标 / 启动灰度发布；自调用：创建空白发布单 / 更新发布单内容 / 生成流量规则（+ 并校验配额）/ 指标绑定 / 分批执行发布。
- 标签太长会出框：标签宽度按 13px/字 估算，自调用标签起点 x=338，右边界须 < 471。

## SVG → PNG 细节

- 缺 cairosvg 时：`pip install cairosvg --break-system-packages -q`。
- cairo 的 toy font API 不会为 `Microsoft YaHei` 做中文回退（会显示方框）：SVG 保留 Windows 字体栈用于交付，**渲染 PNG 时把 font-family 整串替换为 `Noto Sans CJK SC, sans-serif` 再喂给 cairosvg**。
- `cairosvg.svg2png(bytestring=..., write_to=..., output_width=542*3, output_height=671*3, background_color="#FFFFFF")`。
- 渲染后 Read 预览图并核对：文字在框内居中/左对齐、虚线生命线、箭头、回环、灰色激活条。

## 原生 .vsdx 组装（用户要可编辑文件时）

1. `pip install vsdx --break-system-packages -q`，模板路径 = `os.path.join(os.path.dirname(vsdx.__file__), "media", "media.vsdx")`（A4 单页空白包）。完整工作脚本见附录 B。
2. 用 zipfile 读出模板全部条目，只替换 `visio/pages/page1.xml`；修改 `visio/pages/pages.xml` 的 PageWidth / PageHeight 为 `542/96 = 5.645833`、`671/96 = 6.989583`（可选把页名改成「时序图」）；可顺手把 `docProps/core.xml` 的 title/creator 改掉；其余条目（Content_Types、rels、document.xml、styles 等）原样保留后按原顺序 ZIP_DEFLATED 写回。
3. 坐标：`x_in = px/96`，`y_in = (671 − py)/96`（Visio 原点在左下，需翻转 y）；PinX/PinY = 图形 bbox 中心；LocPin = 宽高的一半。
4. 所有图元都用 `Shape ... LineStyle='0' FillStyle='0' TextStyle='0'` + 直接 Cell 控制：LineWeight（px/96，单位英寸）、LineColor、LinePattern(0/1)、FillForegnd、FillPattern(0/1)。矩形/多边形用 Geometry 段的 `RelMoveTo` / `RelLineTo`（0..1 相对坐标），圆用 `Ellipse` 行。每条实线/虚线都可用「细长填充矩形」充当（线条形状省事且渲染稳定）；每个箭头是填充黑色的三角形多边形。
5. **关键坑（实测）**：Paragraph 段的 `SpLine` 必须写负数（`-1.2` 表示 120% 行距）。若写成正数 `1.2`，会被当成 1.2 英寸行距，文字整块下移约 46px（LibreOffice 中实测）。
6. 文字：
   - 在 Shape 内加 `<Section N='Character'><Row IX='0'>`：`Font`/`AsianFont` = `Microsoft YaHei`、`Color`=`#000000`、`Size` = `字号px/96`（英寸）、`LangID`=`zh-CN`。
   - 再加 `<Section N='Paragraph'><Row IX='0'>`：`HorzAlign` 0=左 1=中 2=右、`SpLine`=`-1.2`。
   - `VerticalAlign`=1、四边 margins=0。方框里的名字/文字建议做成独立的透明文本 Shape（`FillPattern=0`、`LinePattern=0`，bbox 宽高给够，如 13px 字给 20px 高、宽约 132），居中或左对齐；每行文字一个 Shape 最稳（两行标签就放两个）。文本内容放 `<Text>…</Text>`（XML 转义）。
7. 校验：
   - `zipfile.testzip()` + 用 `ET.fromstring` 解析所有 .xml/.rels；
   - `soffice --headless --convert-to pdf --outdir <dir> file.vsdx` → `pdftoppm -jpeg -r 110` 逐页 Read，和 SVG/PNG 对照（用 `pdftotext -bbox` 可查文字是否居中/在框内）；
   - 无 Visio 本体时，LibreOffice 导入只是代理验证，交付时讲明这一点。
8. 规模参考：本样式 5 消息 + 5 回环约 124 个 Shape（每条虚线一个细矩形），VSdx 约 18KB，完全可以接受。

## 质检清单

- [ ] 外框、切角标签页与标签文字、小人、两个方框、两条虚线生命线、5 条消息箭头、5 个回环、激活条 + 小条齐全。
- [ ] 每个标签都在外框内（右边界 < 471），消息标签居中于 x=189.5，左对齐标签起于 x=338。
- [ ] 回环箭头尖落在小激活条上（x≈298.2）；回环的顶部/底部/竖线与激活条无错位。
- [ ] PNG 1626×2013 白底，中文字形正常（无 tofu 方框）。
- [ ] VSDX 里文字在框内居中，经过 LO 渲染与 SVG 一致；zip/XML 校验通过。
- [ ] 文件名、present_files 呈交；提示「如需 A4 版面/分组/其他业务名可再调」。

## 附录 A — SVG/PNG 生成脚本（工作版本，改顶部内容即可）

```python
# visio_seq_svg.py — 输出 <name>.svg 与 <name>.png（3x）
import os
from xml.sax.saxutils import escape

W, H = 542, 671
INK = "#000000"
BAR_FILL = "#BFBFBF"
TOOL_BORDER = "#AAAAAA"
ICON_STROKE = "#A9ABAD"
FONT = "Microsoft YaHei, 'PingFang SC', 'Noto Sans CJK SC', 'Hiragino Sans GB', sans-serif"

TAB_TEXT = "灰度发布功能"
ACTOR_NAME = "用户"
TOOL_LINES = ["自动化发布平", "台"]

MESSAGES = [
    (202.0, "新建发布单"),
    (283.5, "编辑发布单"),
    (352.0, "调整灰度比例"),
    (403.0, "配置监控指标"),
    (487.0, "启动灰度发布"),
]
LOOPS = [
    (234.0, 257.0, ["创建空白发布单"]),
    (297.0, 325.0, ["更新发布单内容"]),
    (356.0, 382.0, ["生成流量规则", "并校验配额"]),
    (407.0, 433.0, ["指标绑定"]),
    (495.0, 514.0, ["分批执行发布"]),
]
BARS = [(87.5, 202.0, 10.5, 382.0), (281.5, 201.0, 10.0, 392.0)]
SMALL_BARS = [
    (287.4, 247.0, 10.4, 23.0), (287.4, 315.5, 10.4, 22.5),
    (287.4, 372.5, 10.4, 30.5), (287.4, 418.0, 10.4, 30.0),
    (287.4, 513.0, 10.4, 23.0),
]
USER_X, TOOL_X = 93.0, 287.0


def t(x, y, s, size, anchor="start", fill=INK):
    return (f'<text x="{x}" y="{y}" font-family="{FONT}" font-size="{size}" '
            f'text-anchor="{anchor}" fill="{fill}">{escape(s)}</text>')


def build_svg():
    p = [f'<svg xmlns="http://www.w3.org/2000/svg" width="1084" height="1342" '
         f'viewBox="0 0 542 671" role="img" aria-labelledby="t d">',
         '<title id="t">灰度发布功能 · 时序图</title>',
         '<desc id="d">用户与自动化发布平台的时序图。</desc>',
         f'<rect x="0" y="0" width="{W}" height="{H}" fill="#FFFFFF"/>',
         f'<rect x="31" y="20" width="440" height="625.5" fill="none" stroke="{INK}" stroke-width="2"/>',
         f'<polygon points="31,20 136,20 136,38.5 128.5,46 31,46" fill="#FFFFFF" '
         f'stroke="{INK}" stroke-width="2" stroke-linejoin="miter"/>',
         t(36, 38.3, TAB_TEXT, 12.2)]
    for x in (USER_X, TOOL_X):
        p.append(f'<line x1="{x}" y1="156" x2="{x}" y2="610" stroke="{INK}" '
                 f'stroke-width="1.4" stroke-dasharray="10.5 5.5"/>')
    for y, label in MESSAGES:
        p.append(f'<line x1="98.2" y1="{y}" x2="270.0" y2="{y}" stroke="{INK}" stroke-width="1.5"/>')
        p.append(f'<polygon points="281.0,{y} 267.6,{y - 5.4} 267.6,{y + 5.4}" fill="{INK}"/>')
        p.append(t(189.5, y - 5.8, label, 13, anchor="middle"))
    for top, bottom, labels in LOOPS:
        p.append(f'<path d="M 291.5 {top} L 322.5 {top} L 322.5 {bottom} L 310.7 {bottom}" '
                 f'fill="none" stroke="{INK}" stroke-width="1.5"/>')
        p.append(f'<polygon points="298.2,{bottom} 310.7,{bottom - 5.3} 310.7,{bottom + 5.3}" fill="{INK}"/>')
        cy = (top + bottom) / 2.0
        if len(labels) == 1:
            p.append(t(338, cy + 3.7, labels[0], 13))
        else:
            p.append(t(338, cy - 2.3, labels[0], 13))
            p.append(t(338, cy + 11.5, labels[1], 13))
    for x, y, w, h in BARS + SMALL_BARS:
        p.append(f'<rect x="{x}" y="{y}" width="{w}" height="{h}" fill="{BAR_FILL}" '
                 f'stroke="{INK}" stroke-width="1.2"/>')
    ic = (f'fill="none" stroke="{ICON_STROKE}" stroke-width="1.5" '
          f'stroke-linecap="round" stroke-linejoin="round"')
    p.append(f'<circle cx="93" cy="75.7" r="5.05" {ic}/>')
    p.append(f'<path d="M 81.7 103.5 L 81.7 86.2 Q 81.7 82.7 85.2 82.7 L 100.5 82.7 '
             f'Q 104.1 82.7 104.1 86.2 L 104.1 103.5" {ic}/>')
    p.append(f'<path d="M 81.7 103.5 L 85.8 103.5 M 104.1 103.5 L 99.8 103.5" {ic}/>')
    p.append(f'<path d="M 85.8 95 L 85.8 117.4 M 99.8 95 L 99.8 117.4" {ic}/>')
    p.append(f'<path d="M 85.8 117.4 L 99.8 117.4 M 92.8 99 L 92.8 117.4" {ic}/>')
    p.append(f'<rect x="59" y="122" width="68" height="34" fill="#FFFFFF" stroke="{INK}" stroke-width="1.7"/>')
    p.append(t(93, 144.8, ACTOR_NAME, 16, anchor="middle"))
    p.append(f'<rect x="230" y="103" width="114" height="53" fill="#FFFFFF" '
             f'stroke="{TOOL_BORDER}" stroke-width="1.2"/>')
    p.append(t(287, 122.6, TOOL_LINES[0], 15.5, anchor="middle"))
    p.append(t(287, 145.2, TOOL_LINES[1], 15.5, anchor="middle"))
    p.append("</svg>")
    return "\n".join(p)


if __name__ == "__main__":
    svg = build_svg()
    out_svg = "灰度发布时序图.svg"
    open(out_svg, "w", encoding="utf-8").write(svg)
    try:
        import cairosvg
        cairosvg.svg2png(bytestring=svg.replace(FONT, "Noto Sans CJK SC, sans-serif").encode("utf-8"),
                         write_to="灰度发布时序图.png", output_width=W * 3, output_height=H * 3,
                         background_color="#FFFFFF")
    except Exception as e:
        print("cairosvg missing or failed:", e)
```

## 附录 B — .vsdx 生成脚本（工作版本）

```python
# visio_seq_vsdx.py — 生成原生形状的 .vsdx；模板来自 pip 包 vsdx
import os, re, zipfile
from xml.sax.saxutils import escape

OUT = "灰度发布时序图.vsdx"
W, H, IN = 542.0, 671.0, 96.0
INK, BAR, TOOL_BORDER, ICON, FONT = "#000000", "#BFBFBF", "#AAAAAA", "#A9ABAD", "Microsoft YaHei"
TAB_TEXT = "灰度发布功能"
MESSAGES = [(202.0, "新建发布单"), (283.5, "编辑发布单"), (352.0, "调整灰度比例"),
            (403.0, "配置监控指标"), (487.0, "启动灰度发布")]
LOOPS = [(234.0, 257.0, ["创建空白发布单"]), (297.0, 325.0, ["更新发布单内容"]),
         (356.0, 382.0, ["生成流量规则", "并校验配额"]), (407.0, 433.0, ["指标绑定"]),
         (495.0, 514.0, ["分批执行发布"])]
BARS = [(87.5, 202.0, 10.5, 382.0), (281.5, 201.0, 10.0, 392.0)]
SMALL_BARS = [(287.4, 247.0, 10.4, 23.0), (287.4, 315.5, 10.4, 22.5),
              (287.4, 372.5, 10.4, 30.5), (287.4, 418.0, 10.4, 30.0),
              (287.4, 513.0, 10.4, 23.0)]
_shapes, _sid = [], 0


def vx(x): return x / IN
def vy(y): return (H - y) / IN
def cell(n, v, f=None):
    return f"<Cell N='{n}' V='{v}'" + (f" F='{f}'" if f else "") + "/>"


def poly_rows(pts):
    out = []
    for i, (x, y) in enumerate(pts):
        t = "RelMoveTo" if i == 0 else "RelLineTo"
        out.append(f"<Row T='{t}' IX='{i + 1}'><Cell N='X' V='{x:.5f}'/><Cell N='Y' V='{y:.5f}'/></Row>")
    if pts[0] != pts[-1]:
        x, y = pts[0]
        out.append(f"<Row T='RelLineTo' IX='{len(out) + 1}'><Cell N='X' V='{x:.5f}'/><Cell N='Y' V='{y:.5f}'/></Row>")
    return "".join(out)


def add(geom, x, y, w, h, *, fill=None, line=None, lw=1.5, poly=None, text=None, fs=13.0, align="center"):
    global _sid
    _sid += 1
    sid = _sid
    cx, cy, wi, he = vx(x + w / 2.0), vy(y + h / 2.0), vx(w), vx(h)
    c = [cell("PinX", f"{cx:.6f}"), cell("PinY", f"{cy:.6f}"),
         cell("Width", f"{wi:.6f}"), cell("Height", f"{he:.6f}"),
         cell("LocPinX", f"{wi / 2:.6f}", "Width*0.5"), cell("LocPinY", f"{he / 2:.6f}", "Height*0.5"),
         cell("Angle", "0"), cell("FlipX", "0"), cell("FlipY", "0"), cell("ResizeMode", "0"), cell("ObjType", "1"),
         cell("LineWeight", f"{lw / IN:.6f}"), cell("LineColor", line or "#000000"),
         cell("LinePattern", "1" if line else "0"),
         cell("FillForegnd", fill or "#ffffff"), cell("FillPattern", "1" if fill else "0")]
    if text is not None:
        c += [cell("VerticalAlign", "1"), cell("LeftMargin", "0"), cell("RightMargin", "0"),
              cell("TopMargin", "0"), cell("BottomMargin", "0")]
    s = f"<Shape ID='{sid}' Type='Shape' LineStyle='0' FillStyle='0' TextStyle='0'>" + "".join(c)
    if text is not None:
        halign = {"left": 0, "center": 1, "right": 2}[align]
        s += ("<Section N='Character'><Row IX='0'>"
              f"<Cell N='Font' V='{FONT}'/><Cell N='AsianFont' V='{FONT}'/><Cell N='Color' V='#000000'/>"
              f"<Cell N='Size' V='{fs / IN:.6f}'/><Cell N='LangID' V='zh-CN'/></Row></Section>")
        s += ("<Section N='Paragraph'><Row IX='0'>"
              f"<Cell N='HorzAlign' V='{halign}'/><Cell N='SpLine' V='-1.2'/></Row></Section>")
    s += ("<Section N='Geometry' IX='0'><Cell N='NoFill' V='0'/><Cell N='NoLine' V='0'/>"
          "<Cell N='NoShow' V='0'/><Cell N='NoSnap' V='0'/><Cell N='NoQuickDrag' V='0'/>")
    if geom == "rect":
        s += poly_rows([(0, 0), (1, 0), (1, 1), (0, 1)])
    elif geom == "poly":
        s += poly_rows(poly)
    elif geom == "ellipse":
        s += ("<Row T='Ellipse' IX='1'>"
              f"<Cell N='X' V='{wi / 2:.6f}' F='Width*0.5'/><Cell N='Y' V='{he / 2:.6f}' F='Height*0.5'/>"
              f"<Cell N='A' V='{wi:.6f}' F='Width*1'/><Cell N='B' V='{he / 2:.6f}' F='Height*0.5'/>"
              f"<Cell N='C' V='{wi / 2:.6f}' F='Width*0.5'/><Cell N='D' V='{he:.6f}' F='Height*1'/></Row>")
    s += "</Section>"
    if text is not None:
        s += f"<Text>{escape(text)}</Text>"
    _shapes.append(s + "</Shape>")


def build_page():
    def rect(x, y, w, h, **kw): add("rect", x, y, w, h, **kw)
    rect(31, 20, 440, 625.5, line=INK, lw=2)
    add("poly", 31, 20, 105, 26, fill="#FFFFFF", line=INK, lw=2,
        poly=[(0, 1), (1, 1), (1, (46 - 38.5) / 26.0), ((128.5 - 31) / 105.0, 0), (0, 0)])
    rect(36, 24.4, 95, 18, text=TAB_TEXT, fs=12.2, align="left")
    for lx in (93.0, 287.0):
        y = 156.0
        while y < 609.99:
            hh = min(10.5, 610.0 - y)
            rect(lx - 0.7, y, 1.4, hh, fill=INK)
            y += 16.0
    for y, label in MESSAGES:
        rect(98.2, y - 0.75, 171.8, 1.5, fill=INK)
        add("poly", 267.6, y - 5.4, 13.4, 10.8, fill=INK, poly=[(1.0, 0.5), (0.0, 0.0), (0.0, 1.0)])
        rect(104.5, y - 20.5, 170, 20, text=label, fs=13.0, align="center")
    for top, bottom, labels in LOOPS:
        cyc = (top + bottom) / 2.0
        rect(291.5, top - 0.75, 31.0, 1.5, fill=INK)
        rect(321.75, top, 1.5, bottom - top + 0.75, fill=INK)
        rect(310.7, bottom - 0.75, 11.8, 1.5, fill=INK)
        add("poly", 298.2, bottom - 5.3, 12.5, 10.6, fill=INK,
            poly=[(0.0, 0.5), (1.0, 0.0), (1.0, 1.0)])
        if len(labels) == 1:
            rect(338, cyc - 11.0, 132, 20, text=labels[0], fs=13.0, align="left")
        else:
            rect(338, cyc - 17.0, 132, 20, text=labels[0], fs=13.0, align="left")
            rect(338, cyc - 3.2, 132, 20, text=labels[1], fs=13.0, align="left")
    for x, y, w, h in BARS + SMALL_BARS:
        rect(x, y, w, h, fill=BAR, line=INK, lw=1.2)
    rect(59, 122, 68, 34, fill="#FFFFFF", line=INK, lw=1.7)
    rect(230, 103, 114, 53, fill="#FFFFFF", line=TOOL_BORDER, lw=1.2)
    rect(93 - 40, 139.2 - 12, 80, 24, text="用户", fs=16.0, align="center")
    rect(287 - 60, 117.0 - 12, 120, 24, text="自动化发布平", fs=15.5, align="center")
    rect(287 - 60, 139.2 - 12, 120, 24, text="台", fs=15.5, align="center")
    add("ellipse", 87.95, 70.65, 10.1, 10.1, line=ICON, lw=1.5)
    for (x, y, w, h) in [(82.3, 82.25, 21.5, 1.5), (81.3, 82.25, 1.5, 21.7),
                         (103.3, 82.25, 1.5, 21.7), (81.3, 103.2, 4.7, 1.5),
                         (99.0, 103.2, 5.8, 1.5), (85.3, 95.0, 1.5, 22.9),
                         (99.2, 95.0, 1.5, 22.9), (85.3, 116.4, 15.4, 1.5),
                         (92.3, 99.0, 1.5, 18.9)]:
        rect(x, y, w, h, fill=ICON)


def main():
    import vsdx
    tpl = os.path.join(os.path.dirname(vsdx.__file__), "media", "media.vsdx")
    zin = zipfile.ZipFile(tpl)
    files = {n: zin.read(n) for n in zin.namelist()}
    build_page()
    page = ('<?xml version="1.0" encoding="utf-8" ?>'
            '<PageContents xmlns="http://schemas.microsoft.com/office/visio/2012/main" '
            'xmlns:r="http://schemas.openxmlformats.org/officeDocument/2006/relationships" '
            'xml:space="preserve"><Shapes>' + "".join(_shapes) + "</Shapes></PageContents>")
    files["visio/pages/page1.xml"] = page.encode("utf-8")
    pages = files["visio/pages/pages.xml"].decode("utf-8")
    pages = re.sub(r"<Cell N='PageWidth' V='[^']*'/>", f"<Cell N='PageWidth' V='{W / IN:.6f}'/>", pages)
    pages = re.sub(r"<Cell N='PageHeight' V='[^']*'/>", f"<Cell N='PageHeight' V='{H / IN:.6f}'/>", pages)
    pages = pages.replace("NameU='Page-1' Name='Page-1'", "NameU='时序图' Name='时序图'")
    files["visio/pages/pages.xml"] = pages.encode("utf-8")
    core = files.get("docProps/core.xml", b"").decode("utf-8", "ignore")
    core = core.replace("<dc:title></dc:title>", "<dc:title>灰度发布功能 · 时序图</dc:title>")
    core = core.replace("<dc:creator>Dave Howard</dc:creator>", "<dc:creator>Claude</dc:creator>")
    files["docProps/core.xml"] = core.encode("utf-8")
    if os.path.exists(OUT):
        os.remove(OUT)
    with zipfile.ZipFile(OUT, "w", zipfile.ZIP_DEFLATED) as z:
        for n in zin.namelist():
            z.writestr(n, files[n])
    print("wrote", OUT, os.path.getsize(OUT), "bytes;", _sid, "shapes")


if __name__ == "__main__":
    main()
```

## 附录 C — 从参考图量坐标的起步代码

```python
from PIL import Image
import numpy as np

im = Image.open("ref.png").convert("RGB")
a = np.array(im); H, W = a.shape[:2]
dark = a.max(axis=2) < 110

def runs(idx):
    if len(idx) == 0:
        return []
    out, s, p = [], idx[0], idx[0]
    for i in idx[1:]:
        if i > p + 1:
            out.append((int(s), int(p))); s = i
        p = i
    out.append((int(s), int(p)))
    return out

# 找长横线：for y in range(H): print(y, [r for r in runs(np.where(dark[y])[0]) if r[1]-r[0] > 35])
# 找长竖线：for x in range(W): print(x, [r for r in runs(np.where(dark[:, x])[0]) if r[1]-r[0] > 35])
# 找激活条：m = (abs(a[...,0].astype(int)-191)<6) & (…==191 for G/B) → 连通域 bbox
# 文字 bbox：dark[y0:y1, x0:x1] 的 np.where 范围；箭头行 = 横跨 x≈100..280 的暗像素多行。
```

## 备注

- 生成 .vsdx 属于手工组装 OOXML：先跑附录 B 的脚本并用 LibreOffice 渲染核对，再交付；不要过度承诺 Visio 本体的验证结果。
- 所有形状保持独立（未分组）；用户若要「每个回环一组」或改成 A4 版面，可在此模板上调整 shape 分组（`<Section N='Group'>` 或另建 group shape）或按比例缩放坐标。
- 完整样式/内容样例：灰度发布（用户 ↔ 自动化发布平台）即脚本默认值，可直接换文案复用。

