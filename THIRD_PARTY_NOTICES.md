# Third-Party Notices

## Matt Pocock's skills (MIT)

Portions of this repository are derived from
<https://github.com/mattpocock/skills> (tag v1.3.2), licensed under the MIT
License:

> Copyright (c) 2026 Matt Pocock
>
> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.

Covered (modified: overrides baked in, paths hardcoded to `.tmfv/`, renamed
with the `tmfv-` prefix, harness-specific tool and sub-agent names replaced by
capabilities with fallbacks):

- `skills/tmfv-to-spec/`
- `skills/tmfv-to-tickets/`
- `skills/tmfv-implement/`
- `skills/tmfv-implement-spec/`
- `skills/tmfv-grill-with-docs/`
- `skills/tmfv-grilling/`
- `skills/tmfv-domain-modeling/`
- `skills/tmfv-code-review/`
- `skills/tmfv-tdd/`
- `skills/tmfv-research/`
- `skills/tmfv-retro/`
- `skills/tmfv-handoff/`
- `skills/tmfv-pr/` — upstream `pr` skill is itself credited by Matt Pocock to
  Dex Horthy / Humanlayer's `show-me` skill
  (<https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md>);
- `skills/tmfv-writing-for-agents/` — vendored from upstream `main` (not tag
  v1.3.2); includes `SKILL-MECHANICS.md`

## ChatPush/agent-skills (no license)

`skills/tmfv-code-review/references/expert/` and the Quality axis of
`skills/tmfv-code-review/SKILL.md` (its severity scale, diff-scope and
closed-trace rules, next-steps options) are derived from the former
`tmfv-code-review-expert` skill, vendored from
<https://github.com/ChatPush/agent-skills>, which had **no LICENSE file** at
the time of vendoring. Reuse permission has been granted by the upstream
author; if that permission is ever revoked, delete
`skills/tmfv-code-review/references/expert/` and the Quality axis before
distributing the repository.

## Original work

`skills/tmfv-review-fix-loop/`, `skills/tmfv-qa-guide/`, `skills/tmfv-console-script/`,
`skills/tmfv-add-skill/` and all baked-in overrides are original work, covered
by this repository's MIT license.
