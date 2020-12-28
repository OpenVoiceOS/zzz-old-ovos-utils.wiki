### Mycroft Patches

adds `òvos_utils.waiting_for_mycroft` which includes monkey patched alternative imports for mycroft-core

`MycroftSkill` and `FallbackSkill` patches:
- patch `MycroftSkill.voc_match` https://github.com/MycroftAI/mycroft-core/pull/2675
- patch `MycroftSkill.gui` to use patched `SkillGUI` (see bellow)

```python
from ovos_utils.waiting_for_mycroft.base_skill import MycroftSkill
from ovos_utils.waiting_for_mycroft.base_skill import FallbackSkill
```

`SkillGUI` patches:
- add `SkillGUI.play_video` from https://github.com/MycroftAI/mycroft-core/pull/2683
- add `SettingsGuiGenerator`from https://github.com/MycroftAI/mycroft-core/pull/2698
- add `SkillGUI.register_settings` from https://github.com/MycroftAI/mycroft-core/pull/2698
- add `SkillGUI.show_settings`from https://github.com/MycroftAI/mycroft-core/pull/2698
- patch `SkillGUI.show_pages` to use `ovos_utils.resolve_ovos_resource_file`
- patch `SkillGUI.remove_pages` to use `ovos_utils.resolve_ovos_resource_file`

```python
from ovos_utils.waiting_for_mycroft.skil_gui import SkillGUI
```

`CommonPlaySkill` patches:
- add `CPSMatchType` from https://github.com/MycroftAI/mycroft-core/pull/2660
- patch `CommonPlaySkill.__init__`
- patch `CommonPlaySkill.__handle_play_query`
- patch `CommonPlaySkill.__handle_play_start`
- patch `CommonPlaySkill.CPS_match_query_phrase`
```python
from ovos_utils.waiting_for_mycroft.common_play import CPSMatchType
from ovos_utils.waiting_for_mycroft.common_play import CommonPlaySkill
```
