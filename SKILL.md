---
name: seedance-storyboard
description: Convert user-specified professional script files or a professional script directory into standalone storyboard outputs. Use when Codex is given an input file/input directory and an output directory, should read only needed fragments of `方法论.md` and `references/Seedance_导演思维规则库.md`, and should output a readable storyboard notes Markdown, a separate 17-column director storyboard `.xlsx` table, and a scene-image-use plus shot-asset pre-judgment `.xlsx` workbook for downstream art direction, but without Seedance project setup, stage handoff cards, executable Prompt files, image/art prompt generation, or downstream video Prompt workflow planning. Also use when the user asks for minimal edits to an existing storyboard; in that case locate only the relevant fragment and patch only the target lines.
---

# Seedance Storyboard

## Role

This is a thin standalone entrypoint skill. It turns a professional script into readable storyboard notes and a structured director storyboard table, then saves only those standalone outputs into the user-specified output directory.

Do not duplicate the full methodology inside this skill.
However, enforce the methodology quality gates from the main handbook. If `## 4. 匹配导演思维规则`, `## 5. 反向四遍法`, or `## 6. 四问结案` can be read as generic summary paragraphs, the output is not acceptable; expand them before saving.

## Knowledge Sources

Before doing substantial storyboard work, read only the needed parts of:

```text
方法论.md
references/Seedance_导演思维规则库.md
references/Seedance_2.0_提示词速查.md
```

Use `references/Seedance_导演思维规则库.md` only to match applicable reusable director rules. Use `references/Seedance_2.0_提示词速查.md` only for material-mapping and candidate-batch rules; do not generate executable Prompt files in this skill.

The main storyboard methodology lives in `方法论.md`. Update that file first when rules change. Update this skill only when the entry workflow, references, or output contract changes.

## Project Style Methodology Package

If the user or project handoff provides a `风格方法论目录` / `style methodology directory`, treat it as a project-specific style package. Do not hard-code any one style inside this skill.

For storyboard work, read only the stage-relevant parts of that directory, such as:

```text
<风格方法论目录>\东方装饰废土朋克_美术指导圣经与底层方法论.md
<风格方法论目录>\场景资产规范.md
<风格方法论目录>\载具资产规范.md
<风格方法论目录>\道具与界面规范.md
<风格方法论目录>\Seedance镜头与分镜规范.md
```

Equivalent files with different names are acceptable for other style packages. Use the style package to choose scene logic, class/resource pressure, mechanical or material motifs, action causality, and asset needs. Do not generate art prompts or executable Seedance Prompt files in this skill. Output asset requirements and storyboard constraints for downstream `seedance-art-director` and `seedance-director`.

## Professional Granularity Control

Use professional sufficiency, not maximum detail. A storyboard should be detailed where detail changes audience understanding, dramatic pressure, blocking, camera logic, sound/edit rhythm, continuity, or Seedance execution risk. It should not break continuous cinematic action into disconnected checklist fragments.

- Use scene-level analysis for simple dialogue, reaction, exposition, or emotional beats with stable space and low action complexity.
- Use beat-level analysis when the scene has a power shift, reveal, reversal, multi-character blocking, important silence, prop action, spatial confusion risk, or Seedance continuity risk.
- Use shot-level detail in the 17-column table, but keep `画面内容` as a continuous cinematic paragraph, not a stack of tiny attributes.
- Do not create extra beats just to look thorough. Every beat must change story information, relationship pressure, spatial state, performance, camera/edit logic, or generation requirements.
- If the user asks for "more detailed", first strengthen script evidence, director-rule matching, four-pass judgment, material mapping, and risk notes. Do not invent micro-actions, props, or camera moves without script or director-method reason.
- If the user asks for speed, reduce scope, not standards: process fewer scenes or mark a partial draft, but keep the required reasoning gates for the included scenes.

Use three detail levels:

- L1 diagnosis/revision: targeted finding, local patch, or missing-input report.
- L2 standard professional storyboard: full required notes plus 17-column table and scene-image-use / shot-asset pre-judgment workbook. Default to this level.
- L3 high-risk expansion: use only for action/chase/combat/dance, complex blocking, major reveals, multi-location continuity, dense clues, or scenes that will directly feed Seedance prompt batching.

## Storyboard Quality Gate

Before saving final storyboard outputs, verify both gates:

- Completeness gate: required methodology sections are present; director-rule matching is evidence-based; reverse four-pass analysis is not generic; four-question conclusion is answered per relevant scene/beat; the `.xlsx` table preserves the required columns.
- Proportionality gate: analysis granularity matches scene complexity; no simple beat is over-segmented; no cinematic paragraph has been reduced to disconnected attribute fragments; no unsupported micro-action or shot has been added just to increase detail.

If either gate fails, label the output as `partial draft`, list the failed gate, and revise before presenting it as final.

## Standalone Path Rules

Resolve:

```text
输入文件或输入目录：<user specified professional script path>
输出目录：<user specified storyboard output directory>
```

If the output directory is missing, create it. Do not infer or create a Seedance project root. Treat the input path and output directory as the whole contract.

## Input Resolution

Accept any of these:

- Professional script file path.
- Professional script directory.
- Inline professional script text.

When an input directory is given:

1. List supported `.txt` and `.md` files.
2. Prefer filenames containing `专业剧本`, `剧本原稿`, `剧本`, `第1集`, `第01集`, `episode`, or `script`.
3. Ignore generated storyboard or downstream files whose names contain `分镜`, `Prompt`, `提示词`, `美术`, or `交接`.
4. If there is exactly one candidate, use it.
5. If there are multiple candidates and the user asked to process all, process all.
6. If multiple candidates remain and intent is unclear, list candidates and ask which to use.

## Workflow

1. Resolve source professional script file(s) and output directory.
2. Read `方法论.md` for the current required output structure.
3. If a project style methodology directory is provided, read only the relevant world, scene, action, and asset-need rules from it.
4. Read the relevant `references/Seedance_导演思维规则库.md` fragments and write `## 4. 匹配导演思维规则`.
5. Read only material-mapping and candidate-batch fragments from `references/Seedance_2.0_提示词速查.md`.
6. Generate the professional storyboard notes Markdown, the 17-column director storyboard table, and the scene-image-use / shot-asset pre-judgment workbook from the professional script.
7. Save only the standalone Markdown notes and the two `.xlsx` tables into the specified output directory.
8. If the user asks to revise an existing storyboard, locate only the relevant fragment, patch only the target lines, and do not rewrite the whole file.

## Output Files

Save three files by default:

```text
<输出目录>\<源文件名>_专业分镜脚本说明_vNN.md
<输出目录>\<源文件名>_导演级分镜脚本表_vNN.xlsx
<输出目录>\<源文件名>_镜头资产需求预判表_vNN.xlsx
```

Use the next available version number shared by all files. Do not overwrite existing storyboard outputs unless the user explicitly asks. Generate real `.xlsx` workbooks; do not create Markdown or CSV files and merely rename the extension. The asset pre-judgment workbook keeps the historical filename but must contain at least `场景图使用策略表` and `镜头类型与资产控制预判表` sheets.

## Storyboard Requirements

Follow the current table and section requirements in `方法论.md`.

At minimum the Markdown notes file must include:

- source judgment
- script fact extraction
- dramatic beat breakdown
- `## 4. 匹配导演思维规则`, with a real rule-matching table. Do not list only rule names. Each major scene/beat must connect script evidence -> selected director rule -> local director judgment -> concrete lens/blocking/light/sound/edit decisions -> misuse warning.
- reverse four-pass analysis, with separate observer, director/cinematographer, editor, and sound passes. Each pass must be beat-level or scene-level and must include what the audience knows, what is hidden, where the emotion turns, and how the pass changes the storyboard.
- four-question conclusion, answered per scene/beat rather than as a whole-film summary. Include narrative task, audiovisual means, emotional function, relationship/power start and end state, risk if shot differently, and corresponding shot numbers.
- `## 7. 角色 / 场景 / 声音 / 道具素材映射`
- `## 8A. 场景 S4 输入需求卡`, for every scene that needs S4: dramatic purpose, main axis, entrance/source side, target/main-action side, main spatial anchor, power/visual boundary, fixed elements, no-drift items, style/light, and downstream shot needs. This is design input only; scenes are empty and must not include people, faces, silhouettes, or crowds.
- a `## 9. 导演级分镜脚本表` section that links to the separate `.xlsx` file instead of embedding the 17-column table
- `## 10. 场景图使用与镜头资产需求预判工作簿`, linking to the separate `.xlsx` workbook and explaining that it is for downstream `seedance-art-director`, `s4-scene-prompt`, and `seedance-director`
- `## 11. Seedance 候选批次规划`
- `## 12. 转正式 Prompt 前检查`
- concise shooting/production notes when useful

The separate `.xlsx` storyboard table must preserve the full 17-column structure from `方法论.md`, including:

- `时长依据` next to `时间/批次`; every shot must justify duration by dialogue character count / speech rate / pauses / reaction / tail buffer, or by non-dialogue spatial/action-chain/camera/tail-state needs. Do not average time ranges mechanically.
- real character names in `出现人物`
- exact dialogue / VO / screen text in its own column
- `镜头功能` as a lightweight director-facing function label, not a full Seedance technical type or ShotRef requirement; ShotRef is only an asset-control decision when text plus spatial anchors cannot reliably control the image
- shot task / director strategy in its own column
- detailed `画面内容`: write as one continuous cinematic paragraph, not as multi-attribute field fragments. It must still include subject, action sequence, facial/hand detail, prop state, spatial relationship, start/end state, and continuity anchors; do not leave it as a short plot summary
- sound design separated from dialogue text
- full cell borders, bold header row, wrapped text, vertical top alignment, readable column widths, and frozen header row when possible
- multi-attribute cells must use in-cell line breaks. Split groups such as `角色形象`, `角色声音`, `场景参考`, `道具参考`; split `空间光影` and `环境 FX`; split `动态交互` and `剪辑转场`; split `环境声`, `拟音`, `静默`, and `转场声`. Do not compress many attributes into a single semicolon-heavy line. Exception: `画面内容（剧情描写，提示词级别）` must remain a single continuous cinematic paragraph, while preserving full prompt-level detail.

The asset pre-judgment `.xlsx` workbook must contain at least:

- `场景图使用策略表`: one row per scene, deciding the base scene-image strategy: `单角度场景图`, `S4/四视图`, `单角度场景图 + 文字空间锚点`, or `文字推导临时锚点`. It must explain continuity risk, involved shots, whether an S4 input card is needed, whether a single-angle scene image is needed, spatial-anchor requirements, and downstream notes.
- `镜头类型与资产控制预判表`: one row per shot, inheriting the scene strategy and judging shot function, control strength, `AI 动作自由度`, `后期挑片段策略`, whether text control is enough, ShotRef need, first/tail frame need, video-reference need, role/prop/action assets, batch suggestion, and downstream notes.
- Optional `高风险参考资产清单`: use when many ShotRef, video-reference, first/tail-frame, or key prop/action references need separate tracking.

Keep levels separate: S4 and single-angle scene images are scene-level decisions; ShotRef, first/tail frames, and video references are shot-level control decisions. ShotRef is only justified by text-control failure, not by “key shot” status alone.

## Revision Mode

When the user asks to modify an existing storyboard:

1. Locate the target file and the smallest relevant section.
2. Read only nearby lines needed to understand the requested change.
3. Patch only the target lines.
4. Do not regenerate or rewrite the whole storyboard.
5. Do not output the full file after editing; summarize the changed lines or provide a concise diff.

## Boundary

This skill stops at the professional storyboard script manuscript and scene-image-use / shot-asset pre-judgment.

Do not create or update Seedance project folders, `00_项目管理`, stage handoff cards, new-conversation prompts, Prompt handoff checklists, executable Seedance Prompts, image-generation prompts, or images unless the user explicitly asks for a separate downstream workflow. The storyboard notes may include scene S4 input need cards and the asset pre-judgment workbook may specify scene-image strategy, role, scene, prop, action, ShotRef, first/tail-frame, and video-reference needs, but these are planning inputs only. S4 scenes must be empty of people, and ShotRef must be justified by text-control failure, not by “key shot” status alone; `seedance-art-director` writes the actual asset prompts.
