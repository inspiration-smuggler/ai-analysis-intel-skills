# 命理排盘脚本（确定性算法层）

本文件内嵌两个可直接保存为 `.py` 运行的脚本。模型绝不心算干支与卦象：排盘/起卦只走脚本，脚本报错或交叉校验不一致就停下说明，不用估算顶替。

## 环境与用法

```bash
pip install lunar-python sxtwl
# 保存下方代码块为 paipan_bazi.py / liuyao.py 后：
python3 paipan_bazi.py --datetime "1990-05-15 14:30" --gender M
python3 liuyao.py --coins 7,8,9,7,8,6 --question "问事由"
```

- 八字：lunar-python 主算 + sxtwl 独立交叉校验四柱，不一致直接报错退出；年柱以立春为界、月柱以节为界；子时默认晚子时派（0:00 换日），`--zishi early` 切早子时派；真太阳时默认不校正，传经度才校正并随输出声明；1986–1991 年中国夏令时期间出生者须先还原标准时，脚本只警告不自动改。
- 六爻：三币法（字=2、背=3，和 6 老阴动、7 少阳、8 少阴、9 老阳动），装卦含八宫、世应、纳甲、六亲、六神、伏神、变卦；`--seed` 随机只供测试/演示，实占由问卦人自摇报数。

## paipan_bazi.py

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
八字排盘脚本（确定性算法层，模型不参与计算）

- 主算：lunar-python（干支历换算、四柱、藏干、十神、纳音、大运）
- 交叉校验：sxtwl（寿星天文历）独立算年月日时四柱，与主算不一致直接报错退出，
  绝不带着错盘进入解读层。
- 口径（写死并随输出声明，可切换项见参数）：
  * 年柱以立春为界、月柱以节为界（历法库内置，与原典规则一致，已核）
  * 子时换日：默认晚子时派（0:00 换日，lunar sect=2）；--zishi early 切早子时派（23:00 换日，sect=1）
  * 起运折算：采用 lunar-python 口径（三日折一年、一日折四月、一时辰折十日）——
    该折算细节在调研中为「单一来源待核」，故在此明确声明采用口径
  * 真太阳时：默认不校正；传 --longitude 才按经度校正（每度 4 分钟），校正后时间随输出声明
  * 夏令时：1986–1991 年中国夏令时期间出生者，调用方须先把钟表时间还原为标准时再传入，
    本脚本在该时段给出警告提示（不自动改，避免误改）

用法：
  python3 paipan_bazi.py --datetime "1990-05-15 14:30" --gender M
  性别：M 男 / F 女（影响大运顺逆，必填）
输出：JSON（结构化盘面，供解读层引用）+ 文本盘（--text 时附加打印）
"""
import argparse
import json
import sys
from datetime import datetime, timedelta

GAN = "甲乙丙丁戊己庚辛壬癸"
ZHI = "子丑寅卯辰巳午未申酉戌亥"
GAN_WUXING = {"甲": "木", "乙": "木", "丙": "火", "丁": "火", "戊": "土",
              "己": "土", "庚": "金", "辛": "金", "壬": "水", "癸": "水"}
ZHI_WUXING = {"子": "水", "丑": "土", "寅": "木", "卯": "木", "辰": "土", "巳": "火",
              "午": "火", "未": "土", "申": "金", "酉": "金", "戌": "土", "亥": "水"}


def shi_shen(day_gan: str, other_gan: str) -> str:
    """按十神定义自算（生克 + 阴阳同异），用于大运/流年干支标注，避免只依赖库的单点接口。"""
    wx = {"木": 0, "火": 1, "土": 2, "金": 3, "水": 4}
    d, o = GAN_WUXING[day_gan], GAN_WUXING[other_gan]
    same_yinyang = (GAN.index(day_gan) % 2) == (GAN.index(other_gan) % 2)
    rel = (wx[o] - wx[d]) % 5
    if rel == 0:   # 同我
        return "比肩" if same_yinyang else "劫财"
    if rel == 1:   # 我生
        return "食神" if same_yinyang else "伤官"
    if rel == 2:   # 我克
        return "偏财" if same_yinyang else "正财"
    if rel == 3:   # 克我
        return "七杀" if same_yinyang else "正官"
    return "偏印" if same_yinyang else "正印"  # 生我


def sxtwl_cross_check(dt: datetime) -> dict:
    """sxtwl 独立排盘，四柱返回用于与 lunar-python 对照。"""
    import sxtwl

    def gz(g):
        return GAN[g.tg] + ZHI[g.dz]

    day = sxtwl.fromSolar(dt.year, dt.month, dt.day)
    return {
        "年柱": gz(day.getYearGZ(True)),   # True = 以立春为界
        "月柱": gz(day.getMonthGZ()),
        "日柱": gz(day.getDayGZ()),
        "时柱": gz(day.getHourGZ(dt.hour)),
    }


def main():
    ap = argparse.ArgumentParser(description="八字排盘（lunar-python 主算 + sxtwl 交叉校验）")
    ap.add_argument("--datetime", required=True, help='出生时间 "YYYY-MM-DD HH:MM"（公历，钟表时间）')
    ap.add_argument("--gender", required=True, choices=["M", "F"], help="M 男 / F 女")
    ap.add_argument("--zishi", choices=["late", "early"], default="late",
                    help="子时口径：late 晚子时派 0:00 换日（默认）；early 早子时派 23:00 换日")
    ap.add_argument("--longitude", type=float, default=None,
                    help="出生地经度（东经为正）；传入则做真太阳时校正")
    ap.add_argument("--text", action="store_true", help="附加打印文本盘")
    args = ap.parse_args()

    try:
        from lunar_python import Solar
    except ImportError:
        print("缺少 lunar-python，请安装 lunar-python 后用 python3 运行", file=sys.stderr)
        sys.exit(2)

    dt = datetime.strptime(args.datetime, "%Y-%m-%d %H:%M")
    warnings = []

    # 夏令时提示（1986–1991，中国夏令时大致为每年 4 月中旬至 9 月中旬，以官方公布为准）
    if 1986 <= dt.year <= 1991:
        warnings.append("出生年处于中国夏令时实行期（1986–1991）：若出生日期落在当年夏令时时段内，"
                        "钟表时间须先减 1 小时还原为标准时再排盘；本脚本未自动还原，请人工确认。")

    # 真太阳时校正（可选，开关与结果必须进声明）
    tst_applied = False
    dt_calc = dt
    if args.longitude is not None:
        offset_min = round((args.longitude - 120.0) * 4)  # 以东经 120° 为标准时中央经线
        dt_calc = dt + timedelta(minutes=offset_min)
        tst_applied = True
        warnings.append(f"已按经度 {args.longitude}° 做真太阳时校正 {offset_min:+d} 分钟，"
                        f"计算用时间 {dt_calc:%Y-%m-%d %H:%M}（未含均时差修正）。")

    solar = Solar.fromYmdHms(dt_calc.year, dt_calc.month, dt_calc.day,
                             dt_calc.hour, dt_calc.minute, 0)
    lunar = solar.getLunar()
    ec = lunar.getEightChar()
    ec.setSect(1 if args.zishi == "early" else 2)

    pillars = {
        "年柱": ec.getYear(), "月柱": ec.getMonth(),
        "日柱": ec.getDay(), "时柱": ec.getTime(),
    }

    # —— 交叉校验：sxtwl 独立结果必须与主算全同，否则停 ——
    # 注意：sxtwl 无子时流派开关，按 0:00 换日；早子时口径下 23:xx 的时/日柱可能不同，此时跳过该两柱校验并声明。
    cross = sxtwl_cross_check(dt_calc)
    check_cols = ["年柱", "月柱", "日柱", "时柱"]
    if args.zishi == "early" and dt_calc.hour == 23:
        check_cols = ["年柱", "月柱"]
        warnings.append("早子时口径且出生于 23 时：日柱/时柱跳过 sxtwl 交叉校验（sxtwl 无此口径）。")
    mismatch = {c: (pillars[c], cross[c]) for c in check_cols if pillars[c] != cross[c]}
    if mismatch:
        print(json.dumps({"error": "交叉校验不一致，拒绝出盘", "mismatch": mismatch},
                         ensure_ascii=False, indent=2))
        sys.exit(1)

    day_gan = ec.getDayGan()

    def pillar_block(gz_str, hide_gan, hide_ss, nayin, dishi, gan_ss):
        return {
            "干支": gz_str,
            "天干": {"字": gz_str[0], "五行": GAN_WUXING[gz_str[0]], "十神": gan_ss},
            "地支": {"字": gz_str[1], "五行": ZHI_WUXING[gz_str[1]],
                     "藏干": [{"字": g, "五行": GAN_WUXING[g], "十神": s}
                              for g, s in zip(hide_gan, hide_ss)]},
            "纳音": nayin, "地势(十二长生)": dishi,
        }

    chart = {
        "口径声明": {
            "历法": "公历输入，干支历换算（年界立春、月界节气）",
            "子时口径": "早子时派（23:00 换日）" if args.zishi == "early" else "晚子时派（0:00 换日）",
            "真太阳时": "已校正（见警告）" if tst_applied else "未校正（用钟表时间）",
            "起运折算": "lunar-python 口径：三日折一年、一日折四月、一时辰折十日（该折算细节为单一来源口径，特此声明）",
            "排盘引擎": "lunar-python 主算 + sxtwl 交叉校验（四柱一致）",
        },
        "出生信息": {
            "公历": f"{dt:%Y-%m-%d %H:%M}", "性别": "男" if args.gender == "M" else "女",
            "农历": f"{lunar.getYear()}年{lunar.getMonth()}月{lunar.getDay()}日",
            "生肖": lunar.getYearShengXiao(),
        },
        "四柱": {
            "年柱": pillar_block(ec.getYear(), ec.getYearHideGan(), ec.getYearShiShenZhi(),
                                 ec.getYearNaYin(), ec.getYearDiShi(), ec.getYearShiShenGan()),
            "月柱": pillar_block(ec.getMonth(), ec.getMonthHideGan(), ec.getMonthShiShenZhi(),
                                 ec.getMonthNaYin(), ec.getMonthDiShi(), ec.getMonthShiShenGan()),
            "日柱": pillar_block(ec.getDay(), ec.getDayHideGan(), ec.getDayShiShenZhi(),
                                 ec.getDayNaYin(), ec.getDayDiShi(), "日主"),
            "时柱": pillar_block(ec.getTime(), ec.getTimeHideGan(), ec.getTimeShiShenZhi(),
                                 ec.getTimeNaYin(), ec.getTimeDiShi(), ec.getTimeShiShenGan()),
        },
        "日主": {"天干": day_gan, "五行": GAN_WUXING[day_gan], "生于": ec.getMonth()[1] + "月"},
        "胎元": ec.getTaiYuan(), "命宫": ec.getMingGong(), "身宫": ec.getShenGong(),
    }

    # 五行计数（天干 + 地支本气，仅作盘面事实，不作旺衰结论）
    counts = {"金": 0, "木": 0, "水": 0, "火": 0, "土": 0}
    for p in chart["四柱"].values():
        counts[p["天干"]["五行"]] += 1
        counts[p["地支"]["五行"]] += 1
    chart["五行计数(干+支本气)"] = counts

    # 大运
    yun = ec.getYun(1 if args.gender == "M" else 0)
    dayun = []
    for dy in yun.getDaYun():
        gz = dy.getGanZhi()
        if not gz:
            continue  # 起运前的空步只记起运信息，不列入
        dayun.append({
            "干支": gz, "十神": shi_shen(day_gan, gz[0]),
            "起岁": dy.getStartAge(), "止岁": dy.getEndAge(),
            "起年": dy.getStartYear(), "止年": dy.getEndYear(),
        })
    chart["大运"] = {
        "顺逆": "顺排" if yun.isForward() else "逆排",
        "起运": f"{yun.getStartYear()}年{yun.getStartMonth()}月{yun.getStartDay()}天后起运"
                f"（{yun.getStartSolar().toYmd()} 起）",
        "步运": dayun,
    }
    if warnings:
        chart["警告"] = warnings

    print(json.dumps(chart, ensure_ascii=False, indent=2))

    if args.text:
        c = chart
        print("\n—— 文本盘 ——")
        print(f"口径：{c['口径声明']['子时口径']}；真太阳时{c['口径声明']['真太阳时']}")
        print(f"公历 {c['出生信息']['公历']}（{c['出生信息']['性别']}） 农历 {c['出生信息']['农历']} 属{c['出生信息']['生肖']}")
        for name in ["年柱", "月柱", "日柱", "时柱"]:
            p = c["四柱"][name]
            hide = "、".join(f"{h['字']}({h['十神']})" for h in p["地支"]["藏干"])
            print(f"{name} {p['干支']}  干十神:{p['天干']['十神']}  藏干:{hide}  纳音:{p['纳音']}  长生:{p['地势(十二长生)']}")
        print(f"日主 {day_gan}{GAN_WUXING[day_gan]}；大运{c['大运']['顺逆']}，{c['大运']['起运']}")
        print("大运：" + "  ".join(f"{d['干支']}({d['起岁']}-{d['止岁']}岁)" for d in dayun))


if __name__ == "__main__":
    main()
```

## liuyao.py

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
六爻起卦装卦脚本（确定性算法层）

实现范围（规则来源：已核框架——京房纳甲源流、《增删卜易》《卜筮正宗》装卦通则，
多源一致部分；断语不在本脚本内，解读层另行引用原典卦爻辞）：
- 三币法起卦：每爻三枚铜钱，字=2、背=3，和 6=老阴(动) 7=少阳 8=少阴 9=老阳(动)
- 定卦宫：八宫卦序（本宫/一世/二世/三世/四世/五世/游魂/归魂）由纯卦逐爻翻变生成
- 世应：本宫世在六爻、一世至五世世随爻位、游魂世四、归魂世三；应 = 世隔两位
- 纳甲：八卦纳干支（内卦/外卦分纳，通行表）
- 六亲：以卦宫五行为「我」——生我父母、我生子孙、克我官鬼、我克妻财、同类兄弟
- 六神：按占日日干起（甲乙青龙、丙丁朱雀、戊勾陈、己螣蛇、庚辛白虎、壬癸玄武），初爻起顺排
- 伏神：本卦缺某六亲时，取本宫纯卦同位爻为伏神（飞神为本卦同位爻）
- 变卦：动爻阴阳翻转

用法：
  python3 liuyao.py --coins 7,8,9,7,8,6 --question "问事由" [--date "2026-01-01 10:00"]
  或 --seed 42 随机起卦（种子可复现，仅供测试/演示；实占应由问卦人自摇报数）
输出：JSON 结构化卦盘。
"""
import argparse
import json
import random
import sys

# 三爻卦：爻序自下而上，1=阳 0=阴
TRIGRAMS = {
    "乾": (1, 1, 1), "兑": (1, 1, 0), "离": (1, 0, 1), "震": (1, 0, 0),
    "巽": (0, 1, 1), "坎": (0, 1, 0), "艮": (0, 0, 1), "坤": (0, 0, 0),
}
TRI_BY_LINES = {v: k for k, v in TRIGRAMS.items()}
TRI_WUXING = {"乾": "金", "兑": "金", "离": "火", "震": "木",
              "巽": "木", "坎": "水", "艮": "土", "坤": "土"}

# 64 卦名：[上卦][下卦]
GUA_NAMES = {
    "乾": {"乾": "乾为天", "坤": "天地否", "震": "天雷无妄", "巽": "天风姤", "坎": "天水讼", "艮": "天山遁", "离": "天火同人", "兑": "天泽履"},
    "坤": {"乾": "地天泰", "坤": "坤为地", "震": "地雷复", "巽": "地风升", "坎": "地水师", "艮": "地山谦", "离": "地火明夷", "兑": "地泽临"},
    "震": {"乾": "雷天大壮", "坤": "雷地豫", "震": "震为雷", "巽": "雷风恒", "坎": "雷水解", "离": "雷火丰", "艮": "雷山小过", "兑": "雷泽归妹"},
    "巽": {"乾": "风天小畜", "坤": "风地观", "震": "风雷益", "巽": "巽为风", "坎": "风水涣", "离": "风火家人", "艮": "风山渐", "兑": "风泽中孚"},
    "坎": {"乾": "水天需", "坤": "水地比", "震": "水雷屯", "巽": "水风井", "坎": "坎为水", "离": "水火既济", "艮": "水山蹇", "兑": "水泽节"},
    "离": {"乾": "火天大有", "坤": "火地晋", "震": "火雷噬嗑", "巽": "火风鼎", "坎": "火水未济", "离": "离为火", "艮": "火山旅", "兑": "火泽睽"},
    "艮": {"乾": "山天大畜", "坤": "山地剥", "震": "山雷颐", "巽": "山风蛊", "坎": "山水蒙", "离": "山火贲", "艮": "艮为山", "兑": "山泽损"},
    "兑": {"乾": "泽天夬", "坤": "泽地萃", "震": "泽雷随", "巽": "泽风大过", "坎": "泽水困", "离": "泽火革", "艮": "泽山咸", "兑": "兑为泽"},
}

# 纳甲：{卦: (内卦干, 内卦三支自下而上, 外卦干, 外卦三支自下而上)}
NAJIA = {
    "乾": ("甲", ("子", "寅", "辰"), "壬", ("午", "申", "戌")),
    "坤": ("乙", ("未", "巳", "卯"), "癸", ("丑", "亥", "酉")),
    "震": ("庚", ("子", "寅", "辰"), "庚", ("午", "申", "戌")),
    "巽": ("辛", ("丑", "亥", "酉"), "辛", ("未", "巳", "卯")),
    "坎": ("戊", ("寅", "辰", "午"), "戊", ("申", "戌", "子")),
    "离": ("己", ("卯", "丑", "亥"), "己", ("酉", "未", "巳")),
    "艮": ("丙", ("辰", "午", "申"), "丙", ("戌", "子", "寅")),
    "兑": ("丁", ("巳", "卯", "丑"), "丁", ("亥", "酉", "未")),
}
ZHI_WUXING = {"子": "水", "丑": "土", "寅": "木", "卯": "木", "辰": "土", "巳": "火",
              "午": "火", "未": "土", "申": "金", "酉": "金", "戌": "土", "亥": "水"}
WX_IDX = {"木": 0, "火": 1, "土": 2, "金": 3, "水": 4}

# 八宫生成：(阶段名, 相对纯卦翻转的爻位集合, 世爻位)
PALACE_STAGES = [
    ("本宫", frozenset(), 6),
    ("一世", frozenset({0}), 1),
    ("二世", frozenset({0, 1}), 2),
    ("三世", frozenset({0, 1, 2}), 3),
    ("四世", frozenset({0, 1, 2, 3}), 4),
    ("五世", frozenset({0, 1, 2, 3, 4}), 5),
    ("游魂", frozenset({0, 1, 2, 4}), 4),
    ("归魂", frozenset({4}), 3),
]
LIUSHEN = ["青龙", "朱雀", "勾陈", "螣蛇", "白虎", "玄武"]
LIUSHEN_START = {"甲": 0, "乙": 0, "丙": 1, "丁": 1, "戊": 2,
                 "己": 3, "庚": 4, "辛": 4, "壬": 5, "癸": 5}


def lines_of(upper: str, lower: str):
    return TRIGRAMS[lower] + TRIGRAMS[upper]


def name_of(lines) -> str:
    lower = TRI_BY_LINES[tuple(lines[0:3])]
    upper = TRI_BY_LINES[tuple(lines[3:6])]
    return GUA_NAMES[upper][lower]


def find_palace(lines):
    """返回 (宫名, 阶段, 世爻位)。"""
    for palace in TRIGRAMS:
        pure = lines_of(palace, palace)
        for stage, flips, shi in PALACE_STAGES:
            cand = tuple((1 - pure[i]) if i in flips else pure[i] for i in range(6))
            if cand == tuple(lines):
                return palace, stage, shi
    raise ValueError("卦象不在八宫表中（不应发生）")


def najia_of(lines):
    """返回六爻纳甲干支列表（自下而上）：[(干, 支), ...]"""
    lower = TRI_BY_LINES[tuple(lines[0:3])]
    upper = TRI_BY_LINES[tuple(lines[3:6])]
    ig, iz, og, oz = NAJIA[lower][0], NAJIA[lower][1], NAJIA[upper][2], NAJIA[upper][3]
    return [(ig, iz[0]), (ig, iz[1]), (ig, iz[2]), (og, oz[0]), (og, oz[1]), (og, oz[2])]


def liuqin(palace_wx: str, yao_wx: str) -> str:
    rel = (WX_IDX[yao_wx] - WX_IDX[palace_wx]) % 5
    return {0: "兄弟", 1: "子孙", 2: "妻财", 3: "官鬼", 4: "父母"}[rel]


def build_plate(lines, moving, day_gan: str):
    palace, stage, shi = find_palace(lines)
    ying = shi + 3 if shi <= 3 else shi - 3
    palace_wx = TRI_WUXING[palace]
    najia = najia_of(lines)
    start = LIUSHEN_START[day_gan]
    yaos = []
    present = set()
    for i in range(6):
        gan, zhi = najia[i]
        wx = ZHI_WUXING[zhi]
        qin = liuqin(palace_wx, wx)
        present.add(qin)
        yaos.append({
            "位": i + 1,
            "爻象": "阳" if lines[i] == 1 else "阴",
            "纳甲": gan + zhi,
            "五行": wx,
            "六亲": qin,
            "六神": LIUSHEN[(start + i) % 6],
            "世应": "世" if i + 1 == shi else ("应" if i + 1 == ying else ""),
            "动": (i + 1) in moving,
        })
    # 伏神：缺失六亲取本宫纯卦同位
    fushen = []
    missing = {"父母", "兄弟", "子孙", "妻财", "官鬼"} - present
    if missing:
        pure_lines = lines_of(palace, palace)
        pure_najia = najia_of(pure_lines)
        for i in range(6):
            gan, zhi = pure_najia[i]
            qin = liuqin(palace_wx, ZHI_WUXING[zhi])
            if qin in missing:
                fushen.append({"六亲": qin, "纳甲": gan + zhi, "伏于": i + 1,
                               "飞神": yaos[i]["六亲"]})
    plate = {
        "卦名": name_of(lines),
        "卦宫": palace + "宫",
        "宫位阶段": stage,
        "世爻": shi, "应爻": ying,
        "六爻": yaos,
    }
    if fushen:
        plate["伏神"] = fushen
    return plate


def main():
    ap = argparse.ArgumentParser(description="六爻起卦装卦（三币法）")
    ap.add_argument("--coins", help='六爻三币和，自下而上逗号分隔，如 "7,8,9,7,8,6"（6/9 为动爻）')
    ap.add_argument("--seed", type=int, help="随机起卦种子（可复现；仅测试/演示用）")
    ap.add_argument("--question", default="", help="所问之事（一事一卦，原文记录）")
    ap.add_argument("--date", default=None, help='占时 "YYYY-MM-DD HH:MM"，默认当下；用于日干（起六神）与月建日辰')
    args = ap.parse_args()

    if args.coins:
        sums = [int(x) for x in args.coins.split(",")]
        if len(sums) != 6 or any(s not in (6, 7, 8, 9) for s in sums):
            print("错误：--coins 须为 6 个 6/7/8/9，自下而上", file=sys.stderr)
            sys.exit(2)
        cast_mode = "铜钱报数"
    elif args.seed is not None:
        rng = random.Random(args.seed)
        sums = [sum(rng.choice((2, 3)) for _ in range(3)) for _ in range(6)]
        cast_mode = f"程序随机（种子 {args.seed}，仅测试/演示）"
    else:
        print("错误：须提供 --coins 或 --seed", file=sys.stderr)
        sys.exit(2)

    lines = [1 if s in (7, 9) else 0 for s in sums]
    moving = [i + 1 for i, s in enumerate(sums) if s in (6, 9)]

    # 占时干支（lunar-python 确定性换算）
    from datetime import datetime
    from lunar_python import Solar
    if args.date:
        dt = datetime.strptime(args.date, "%Y-%m-%d %H:%M")
    else:
        dt = datetime.now()
    solar = Solar.fromYmdHms(dt.year, dt.month, dt.day, dt.hour, dt.minute, 0)
    ec = solar.getLunar().getEightChar()
    day_gan = ec.getDay()[0]

    result = {
        "所问之事": args.question,
        "起卦方式": cast_mode,
        "占时": f"{dt:%Y-%m-%d %H:%M}",
        "占时干支": {"年": ec.getYear(), "月": ec.getMonth(), "日": ec.getDay(), "时": ec.getTime()},
        "三币和(自下而上)": sums,
        "动爻": moving,
        "本卦": build_plate(lines, moving, day_gan),
    }
    if moving:
        changed = list(lines)
        for m in moving:
            changed[m - 1] = 1 - changed[m - 1]
        # 变爻六亲仍以本卦卦宫五行为「我」（通行装卦法），纳甲按变卦本身装
        ben_palace_wx = TRI_WUXING[result["本卦"]["卦宫"][0]]
        ch_najia = najia_of(changed)
        result["变卦"] = {"卦名": name_of(changed),
                          "说明": "六亲以本卦宫五行为准",
                          "六爻纳甲六亲": [
                              {"位": i + 1,
                               "纳甲": ch_najia[i][0] + ch_najia[i][1],
                               "六亲": liuqin(ben_palace_wx, ZHI_WUXING[ch_najia[i][1]])}
                              for i in range(6)]}
    else:
        result["变卦"] = None
    print(json.dumps(result, ensure_ascii=False, indent=2))


if __name__ == "__main__":
    main()
```
