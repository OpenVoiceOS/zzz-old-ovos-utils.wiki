## Active Skill

`converse` method is always called

https://github.com/OpenVoiceOS/ovos_utils/blob/alpha/0.0.8/ovos_utils/skills/templates/active.py

## Passive Skill

Listen to all utterances (other skills still trigger)

```python
from ovos_utils.skills.templates.passive import PassiveSkill

class MySkill(PassiveSkill):

    def handle_utterance(self, utterances, lang="en-us"):
        """ Listen to all utterances passively, eg, take metrics """
```
https://github.com/OpenVoiceOS/ovos_utils/blob/alpha/0.0.8/ovos_utils/skills/templates/passive.py

## Better Common Play Skill

https://github.com/OpenVoiceOS/ovos_utils/blob/alpha/0.0.8/ovos_utils/skills/templates/common_play.py

## Auto Translatable Skill

https://github.com/OpenVoiceOS/ovos_utils/blob/alpha/0.0.8/ovos_utils/skills/templates/auto_translatable.py

## Intent Provider Skill

https://github.com/OpenVoiceOS/ovos_utils/blob/alpha/0.0.8/ovos_utils/skills/templates/intent_provider.py

## Video Collection Skill

https://github.com/OpenVoiceOS/ovos_utils/blob/alpha/0.0.8/ovos_utils/skills/templates/video_collection.py