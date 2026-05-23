# 安全审核 Code 节点

> 方案 A+C：硬脱敏（人名/校名自动替换）+ 违规降级标注（疑似违规标记提示）  
> 4 个维度 LLM 之后各挂一个，输出 `clean_text` 供下游 report_template 使用

## Python 代码

```python
def main(text: str) -> dict:
    violations = []
    clean = text

    # === A: 硬脱敏 - 人名校名自动替换 ===
    import re

    # 匹配 2-4字中文 + 老师/教师/同学/校长 → 替换为"教师"
    name_re = re.compile(r'[\u4e00-\u9fa5]{2,4}(?=\s*(老师|教师|同学|校长))')
    new_t = name_re.sub('教师', clean)
    if new_t != clean:
        violations.append('人名已自动替换为泛称')
        clean = new_t

    # 匹配 XX中学/小学/学校 → 替换为"某校"
    sch_re = re.compile(r'[\u4e00-\u9fa5]{2,4}(中学|小学|学校|幼儿园|附中|附小|实验学校)')
    new_s = sch_re.sub('某校', clean)
    if new_s != clean:
        violations.append('校名已自动替换为泛称')
        clean = new_s

    # === C: 违规降级标注 ===

    # 否定性人格评价关键词
    neg_words = ['缺乏热情', '缺乏激情', '没有热情', '毫无责任心',
                 '能力差', '不认真', '态度差']
    for w in neg_words:
        if w in clean:
            violations.append(f'检测到疑似否定性人格评价(关键词:{w})，建议人工复核')
            break

    # 横向比较关键词
    cmp_words = ['比其他老师', '比别的老师', '不如其他', '落后于', '远不如']
    for w in cmp_words:
        if w in clean:
            violations.append(f'检测到疑似横向比较(关键词:{w})，建议人工复核')
            break

    # 违规汇总警告
    warning = ''
    if violations:
        warning = '\n\n> ⚠️ 自动审核：{}条提醒，详见报告末尾'.format(len(violations))

    return {
        'clean_text': clean + warning,
        'violations': '；'.join(violations) if violations else '无'
    }
```

## 输出说明

| 输出变量 | 类型 | 说明 |
|----------|------|------|
| `clean_text` | string | 脱敏后的文本 + 违规警告（如有） |
| `violations` | string | 违规记录，无违规则返回 `"无"` |

## 设计原则

- **A 硬脱敏**：人名/校名直接替换，不留原文，确保隐私安全
- **C 降级标注**：其他类型违规保留原文但追加 `⚠️ 自动审核` 提示，由人工最终判断
- **不过度拦截**：只标记、不阻断，确保报告始终产出
