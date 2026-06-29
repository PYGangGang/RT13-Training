---
name: climbing-training
description: Generate weekly bouldering training plan with max finger strength, contact strength, and recovery scheduling. Asks climbing days, checks memory for strength data and training history, recommends deload when needed. Triggers include "训练计划", "training plan", "这周怎么练", "安排训练", "周计划".
---

## Activation

When triggered, respond with:
> 🧗 **Training Planner** — Let me check your current state and build this week's plan.

## Step 1: Gather Context from Memory

Check semantic memory and lessons for:
1. **Finger strength baseline** — look for no-hang repeater data, max hang numbers, single-hand max
2. **Recent training history** — look for weeks of consistent training, last deload date
3. **Injury status** — any active finger/pulley issues
4. **Previous training parameters** — edge sizes, added weight, grip types used

If any critical data is missing, ask the user directly:
- "你目前的最大指力数据是什么？（悬挂边缘大小、负重、单手/双手）"
- "上一次 deload 是什么时候？"
- "手指目前有没有任何不适？"

## Step 2: Ask This Week's Schedule

Ask:
> 这周哪几天爬？哪天是月板日（指力负担大的session）？

Wait for answer. Do NOT assume days.

## Step 3: Deload Assessment

Check if deload is recommended. Criteria (any ONE triggers recommendation):
- ≥4 consecutive weeks of finger strength training without deload
- User reports persistent finger stiffness/soreness
- Performance plateau noted in recent sessions
- Accumulation phase complete (end of 4-6 week block)

If deload recommended, say so with rationale and offer:
> 建议这周做 deload：去掉所有指力专项，只攀爬+康复。
> 要执行 deload 周还是继续正常训练？
> [OPTIONS: Deload 周 | 继续正常训练]

## Step 4: Generate Plan

Build the weekly table following these rules:

### Scheduling Rules
1. **Max Hangs** — place on rest days BEFORE climbing days (potentiation effect, 24h recovery sufficient)
2. **Contact Strength** — place on rest days, ≥48h from moonboard/high-load days
3. **Never add finger work on moonboard day** — the session IS the finger stimulus
4. **Daily rehab on all non-climbing days** — rubber band extensions, rice bucket, tendon glides

### Load Prescription (based on memory data)

**Max Hangs:**
- Edge: start at 18-20mm, progress to 15mm over weeks
- Duration: 7s hang × 4 sets, 3-5min rest
- Intensity: RPE 8-9 (near max but no failure)
- Grip: half crimp primary, open hand secondary
- If user's baseline is known, prescribe specific weight (e.g., "20mm +Xkg" or "15mm bodyweight")

**Contact Strength:**
- Edge: 12-14mm (near-limit size)
- Protocol: release-and-re-engage × 5 reps × 3 sets, 3min rest
- Focus: quality of each catch, not fatigue accumulation
- Optional: deadhang catches if finger health allows

**Daily Rehab (10min):**
- Rubber band finger extensions 3×15
- Rice bucket 2min
- Wrist flexor/extensor stretch 30s × 2
- Tendon glide sequence × 10

### Output Format

Present as a clean weekly table:

```
| 日 | 主训练 | 指力专项 | 康复 |
|---|---|---|---|
| 周X | 🧗 攀爬 / 休息 | Max Hangs / Contact / ❌ | 具体内容 |
```

Follow with:
- 具体负荷参数（边缘、重量、组数）
- 本周重点提示（1-2句）
- 调节规则（什么情况下改计划）

## Step 5: Save Context

After generating the plan, update semantic memory with the current training week:
- Week number in current block
- Prescribed loads
- Any adjustments made

This enables deload tracking across sessions.

## Progression Logic (for multi-week use)

- Week 1-2: 80% intensity adaptation (especially post-injury)
- Week 3-4: push to RPE 9
- Week 5: test/assessment or deload
- After deload: increase load parameter (either +weight or -edge size)

## Language

Respond in Chinese (matching user preference) unless user switches to English.
