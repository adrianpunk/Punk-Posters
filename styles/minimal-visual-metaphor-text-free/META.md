# 极简视觉隐喻风 · 纯图版

```yaml
id: minimal-visual-metaphor-text-free
name: 极简视觉隐喻风 · 纯图版
variant_of: minimal-visual-metaphor
text_policy: none
input_modes: [text]
subjects: [concept, business, technology, system, object, person, scene]
outputs: [cover, poster]
default_ratio: "5:2"
required_fields: [主题, 画幅比例]
optional_fields: [核心观点, 情绪, 用途]
source: styles/minimal-visual-metaphor-text-free/STYLE.md
style_anchors:
  - "暖白背景、石墨黑哑光器件和一处半透墨绿磨砂玻璃。用一个可观察的物理动作表达变化，保留接触阴影及材料质感。"
cover_shape_adaptation:
  - "横幅让动作沿水平方向显现，竖幅将器件和动作叠入纵向空间，强调运动前后的差别。"
must_preserve:
  - "单一隐喻，无字画面，保留原风格的用色和材质。"
avoid_when_applying_to_cover:
  - "可读文字、伪文字、字标、编号、水印、标题占位框。"
```
