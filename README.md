# Dasheng Muse Skills

A small collection of Muse skills built and tested in real daily work by Aiden （大圣， [@U9gjt](https://x.com/U9gjt) on X): AI video production, turning good posts into working skills, and routing bulk text work to free APIs.

一套在真实日常工作里做出来、实测过的 Muse 技能：AI 视频制作、把好帖子变成能用的技能、把批量文本活路由到免费 API。

## Skills

| Skill | What it does |
|---|---|
| [`video_remake_1to1`](skills/video_remake_1to1/SKILL.md) | Remake a viral reference video 1:1: measure hard numbers first (duration, cut points, coordinates, beats) with the included `inspect_video.py`, then write prompts by shot tier. |
| [`long_prompt_cinematic_video`](skills/long_prompt_cinematic_video/SKILL.md) | Cinematic slow close-ups via an ultra-detailed eight-section prompt: director's storyboard plus physics-continuity spec. |
| [`fixed_character_segmented_video`](skills/fixed_character_segmented_video/SKILL.md) | Keep one fixed character consistent across 10-second segments, continue from snapshots, stitch and verify. |
| [`post_to_skill`](skills/post_to_skill/SKILL.md) | Pipeline: collect good X posts → adopt → distill the method into your own skill (with source credit) → write your own viewpoint post. |
| [`free_api_second_brain`](skills/free_api_second_brain/SKILL.md) | Route bulk text work (batch copy, translation, second opinions) to free external APIs like Groq to save main-model tokens. Includes tested pitfalls. |

## Install

Copy this to your Muse:

> Clone this repo, review each SKILL.md, and install the skills I pick into my custom skills directory. Don't run any third-party code without showing me first.

Or manually copy a skill folder into your Muse custom-skills directory.

## Notes

- No API keys or credentials are included. Free-API setup requires your own key, entered through Muse's secure entry.
- Methods are rewritten in our own words from real use. Sources credited in each skill: `video_remake_1to1` builds on Eric @LiEvancool's tutorial; `long_prompt_cinematic_video` builds on bobolv @bobolv235824's post.
- Third-party skills we merely use (not ours) are intentionally not included here.

## License

To be decided by the maintainer before first publish (MIT recommended).
