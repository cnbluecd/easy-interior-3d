# zx4 Interior Style Presets & Furniture / Appliance / Electrical Catalog

Use this reference to translate a user's natural-language interior style + per-room furniture/appliance/electrical descriptions into cohesive PBR materials, lighting, and accurately placed 3D objects in one pass.

## 1. Curated Interior Style Presets (`STYLE_PRESETS`)

Select the closest preset (or blend/customize fields if the user asks for a hybrid style such as "侘寂奶油风" or "原木极简风") and inject it as `STYLE_CONFIG`:

| Style Key | Chinese Name | Wall / Ceiling | Floor Defaults (Living / Bed / Kitchen / Bath) | Wood / Cabinet | Hardware / Metal | Fabric Accent | Lighting (Kelvin / Feel) |
|---|---|---|---|---|---|---|---|
| `cream` | 奶油风 / 法式奶油 | `#f5efe6` / `#fbf8f3` | `wood` (浅橡木) / `wood` / `tile800` / `terrazzo` | `#d8c3a5` (暖白橡) | `#c9a96e` (哑光浅金) | `#ebe3d5`, `#d9c5b2` | 3200K warm soft bounce |
| `wabi` | 侘寂风 / 微水泥 | `#dcd4c8` / `#e8e2d8` | `microcement` / `microcement` / `microcement` / `antislip` | `#8c735b` (风化老木) | `#3a3632` (做旧黑铁) | `#bfb5a4`, `#9e9283` | 3000K moody gallery wash |
| `minimal` | 现代极简 / 意式极简 | `#efefef` / `#f8f8f8` | `tile800` (暖灰大砖) / `walnut` / `tile800` / `tile600` | `#5a4638` (烟熏胡桃) | `#222428` (哑光黑) | `#4a4e54`, `#c8c4bc` | 3800K crisp linear track |
| `japandi` | 日式原木 / Japandi | `#f4f1ea` / `#faf8f4` | `wood` (自然白橡) / `wood` / `tile600` / `antislip` | `#c79f70` (樱桃/白橡) | `#2f2d2a` (黑胡桃/黑铁) | `#e2dcd0`, `#8c9684` | 3300K airy daylight + warm fill |
| `french_vintage` | 复古法式 / 中古风 | `#f2ece1` / `#f9f6f0` (石膏线) | `walnut` (人字拼) / `walnut` / `marble` / `marble` | `#6d4c35` (中古樱桃木) | `#b89352` (做旧黄铜) | `#5c6f5e`, `#8a4b3c` | 3000K warm chandelier glow |
| `new_chinese` | 新中式 / 宋式美学 | `#f0ece2` / `#f7f4ed` | `marble` / `walnut` / `tile800` / `antislip` | `#593e2e` (胡桃/黑檀) | `#a68854` (古铜) | `#c9bfa9`, `#556b63` | 3200K serene ambient |
| `light_luxury` | 现代轻奢 | `#eceae6` / `#f6f5f2` | `marble` (爵士白/灰岩) / `wood` / `marble` / `marble` | `#6e5a49` (深木饰面) | `#c5a059` (拉丝香槟金) | `#6b7280`, `#d6cfc4` | 3600K bright accent spots |
| `industrial` | 工业风 / Loft | `#b8b6b2` (清水混凝土) / `#d0ceca` | `microcement` / `walnut` / `microcement` / `antislip` | `#6b4c35` (复古松木) | `#1f2022` (黑钢) | `#7a442d` (焦糖皮), `#3b3f45` | 3200K warm track + Edison |
| `nordic` | 北欧清新 | `#f6f7f5` / `#ffffff` | `wood` (浅枫木) / `wood` / `terrazzo` / `tile600` | `#d4b58c` (原木) | `#30343a` (哑光黑) | `#7c9082`, `#d8a48f` | 4000K bright airy Scandinavian |

## 2. Expanded Furniture, Appliance & Electrical Catalog

Every item uses millimeter dimensions `(w, d, h)` and mounting elevation `elevM` (meters above floor; `0` = floor-standing).

### A. Living Room & Foyer (客厅 / 玄关)

| Type | Chinese Keywords | Default `(w, d, h)` mm | `elevM` (m) | Cat |
|---|---|---|---|---|
| `sofa` | 三人沙发 / 弧形沙发 / 直排沙发 | `2400, 950, 820` | `0` | `furniture` |
| `cornersofa` | L型沙发 / 转角沙发 / 贵妃位沙发 | `2900, 1650, 820` | `0` | `furniture` |
| `armchair` | 单人沙发 / 休闲椅 / 毛毛虫沙发 | `820, 820, 780` | `0` | `furniture` |
| `coffeetable` | 茶几 / 圆形茶几 / 岩板茶几 | `1200, 650, 420` | `0` | `furniture` |
| `sidetable` | 边几 / 小圆几 | `480, 480, 550` | `0` | `furniture` |
| `tvstand` | 电视柜 / 悬空电视柜 | `2200, 420, 420` | `0` (悬空 `0.25`) | `furniture` |
| `tv` | 电视 / 75寸电视 / 85寸电视 / 壁挂电视 | `1680, 60, 960` | `1.10` | `appliance` |
| `projector_screen` | 投影幕布 / 激光电视幕布 | `2200, 50, 1250` | `1.15` | `appliance` |
| `rug` | 地毯 | `2400, 1700, 15` | `0` | `decor` |
| `shoecab` | 玄关柜 / 鞋柜 / 满墙鞋柜 | `1600, 380, 2400` | `0` | `furniture` |
| `entry_bench` | 换鞋凳 | `900, 380, 450` | `0` | `furniture` |
| `display_cab` | 展示柜 / 手办柜 / 玻璃餐边柜 | `1200, 400, 2200` | `0` | `furniture` |
| `fireplace` | 雾化壁炉 / 电子壁炉 | `1400, 320, 600` | `0.35` | `appliance` |
| `floorlamp` | 落地灯 / 钓鱼灯 | `420, 420, 1680` | `0` | `lighting` |
| `plant` | 绿植 / 琴叶榕 / 天堂鸟 / 龟背竹 | `480, 480, 1450` | `0` | `decor` |

### B. Dining & Kitchen (餐厅 / 厨房)

| Type | Chinese Keywords | Default `(w, d, h)` mm | `elevM` (m) | Cat |
|---|---|---|---|---|
| `table` | 餐桌 / 长方形餐桌 / 岩板餐桌 | `1600, 850, 750` | `0` | `furniture` |
| `roundtable` | 圆餐桌 | `1300, 1300, 750` | `0` | `furniture` |
| `island` | 中岛台 / 岛台 / 吧台 | `2000, 850, 880` | `0` | `furniture` |
| `barstool` | 吧台椅 / 高脚凳 | `420, 420, 680` | `0` | `furniture` |
| `counter` | 橱柜地柜 / 操作台 | `1800, 600, 850` | `0` | `furniture` |
| `upper_cab` | 橱柜吊柜 | `1800, 350, 750` | `1.55` | `furniture` |
| `stove` | 燃气灶 / 电磁炉 / 集成灶 | `780, 460, 850` | `0` | `appliance` |
| `hood` | 油烟机 / 顶吸油烟机 / 侧吸油烟机 | `900, 480, 520` | `1.58` | `appliance` |
| `ksink` | 厨房水槽 / 大单槽 | `820, 520, 850` | `0` | `appliance` |
| `fridge` | 冰箱 / 零嵌冰箱 / 双开门冰箱 | `910, 680, 1900` | `0` | `appliance` |
| `dishwasher` | 洗碗机 / 嵌入式洗碗机 | `600, 600, 820` | `0` | `appliance` |
| `ovencol` | 蒸烤一体机 / 电器高柜 | `650, 600, 2200` | `0` | `appliance` |
| `water_dispenser` | 管线机 / 净饮机 / 咖啡角 | `380, 280, 460` | `1.20` | `appliance` |
| `cabinet` | 餐边柜 / 水吧柜 | `1600, 420, 2200` | `0` | `furniture` |

### C. Bedroom, Study & Balcony (卧室 / 书房 / 阳台)

| Type | Chinese Keywords | Default `(w, d, h)` mm | `elevM` (m) | Cat |
|---|---|---|---|---|
| `bed` | 双人床 / 1.8米床 / 1.5米床 / 悬浮床 | `1800, 2100, 1050` | `0` | `furniture` |
| `nightstand` | 床头柜 | `500, 420, 520` | `0` | `furniture` |
| `wardrobe` | 衣柜 / 一门到顶衣柜 | `2000, 600, 2500` | `0` | `furniture` |
| `glass_wardrobe` | 玻璃门衣柜 / 步入式衣帽柜 | `2000, 600, 2500` | `0` | `furniture` |
| `dresser` | 梳妆台 | `1000, 450, 760` | `0` | `furniture` |
| `desk` | 书桌 / 电竞桌 / 双人长书桌 | `1500, 650, 750` | `0` | `furniture` |
| `officechair` | 人体工学椅 / 书椅 | `620, 620, 1050` | `0` | `furniture` |
| `bookshelf` | 书柜 / 满墙书柜 | `1600, 350, 2400` | `0` | `furniture` |
| `baycushion` | 飘窗垫 | `1800, 650, 80` | `0.45` | `decor` |
| `crib` | 婴儿床 | `1250, 700, 950` | `0` | `furniture` |
| `piano` | 钢琴 / 电钢琴 | `1450, 550, 1150` | `0` | `furniture` |
| `treadmill` | 跑步机 / 健身器材 | `1650, 780, 1280` | `0` | `appliance` |

### D. Bathroom & Laundry (卫生间 / 家政阳台)

| Type | Chinese Keywords | Default `(w, d, h)` mm | `elevM` (m) | Cat |
|---|---|---|---|---|
| `toilet` | 马桶 / 智能马桶 / 壁挂马桶 | `420, 680, 760` | `0` | `appliance` |
| `vanity` | 浴室柜 / 悬空洗手台 / 双台盆 | `1000, 500, 820` | `0` | `furniture` |
| `mirror_cab` | 镜柜 / 智能灯带镜柜 | `1000, 160, 750` | `1.30` | `appliance` |
| `shower` | 淋浴房 / 玻璃隔断 / 花洒 | `1000, 1000, 2100` | `0` | `furniture` |
| `bathtub` | 浴缸 / 独立浴缸 | `1650, 780, 580` | `0` | `furniture` |
| `towel_warmer` | 电热毛巾架 | `550, 110, 780` | `1.25` | `appliance` |
| `washer` | 洗衣机 | `600, 600, 850` | `0` | `appliance` |
| `dryer` | 烘干机 | `600, 600, 850` | `0` (叠放 `0.86`) | `appliance` |
| `washer_dryer_stack` | 洗烘套装 / 洗烘一体高柜 | `650, 640, 1750` | `0` | `appliance` |
| `laundry_sink` | 洗衣池 / 阳台家政柜 | `1100, 600, 860` | `0` | `furniture` |
| `waterheater` | 燃气热水器 / 电热水器 | `380, 220, 580` | `1.60` | `appliance` |

### E. HVAC, Lighting & Smart Home Electrical (暖通 / 灯光 / 电气设备)

| Type | Chinese Keywords | Default `(w, d, h)` mm | `elevM` (m) | Cat |
|---|---|---|---|---|
| `ac_central` | 中央空调 / 风管机风口 | `1100, 200, 120` | `2.58` | `appliance` |
| `ac_cabinet` | 立式空调 / 柜机空调 / 圆柱空调 | `420, 420, 1820` | `0` | `appliance` |
| `ac_wall` | 壁挂空调 / 挂机空调 | `880, 220, 300` | `2.25` | `appliance` |
| `fresh_air` | 新风系统 / 新风风口 | `320, 320, 60` | `2.74` | `appliance` |
| `purifier` | 空气净化器 / 加湿器 | `320, 320, 680` | `0` | `appliance` |
| `robot_vac` | 扫地机器人 / 扫拖机器人基站 | `440, 460, 520` | `0` | `appliance` |
| `chandelier` | 主吊灯 / 分子灯 / 水晶灯 / 法式吊灯 | `780, 780, 420` | `2.25` | `lighting` |
| `pendant` | 餐厅吊灯 / 吧台吊灯 / 长条吊灯 | `1100, 180, 360` | `2.05` | `lighting` |
| `linear_light` | 无主灯 / 磁吸轨道灯 / 线性灯 | `2400, 80, 45` | `2.74` | `lighting` |
| `wall_sconce` | 壁灯 / 床头壁灯 | `140, 160, 280` | `1.55` | `lighting` |
| `panel_switch` | 智能中控屏 / 开关面板 | `160, 25, 110` | `1.35` | `appliance` |

## 3. Room-by-Room Text Brief Parsing Rules

When the user supplies a room-by-room text list (e.g., `客厅：... 卧室：... 厨房：...`):

1. **Preserve Explicit Size Hints**: If the user says `2米床`, `85寸电视`, `1.8米长餐桌`, or `双台盆1.4米浴室柜`, override the default `(w, d, h)` to match the stated dimension.
2. **Preserve Explicit Placement Hints**: If the user says `靠南墙`, `靠窗`, `嵌入鞋柜下方`, `叠放`, or `悬空`, position `(cx, cy, rot, elevM)` accordingly while respecting wall-back conventions and clearance rules.
3. **Custom / Non-Standard Objects**: For any item not listed above (e.g., `猫爬架`, `鱼缸`, `茶海`, `麻将机`, `酒柜`, `钢琴`), use `type: 'custom'` with a clear `name`, realistic `(w, d, h, elevM)`, and a tailored multi-box/cylinder composite procedural builder in the HTML engine, and optionally register hero pieces in `CUSTOM_SLOTS`.
4. **Automatic Complementary Essentials**: If the user only lists headline items for a room (e.g., only mentions a dining table and pendant), add logical essentials like chairs around the table while marking user-specified items clearly in the room manifest.
