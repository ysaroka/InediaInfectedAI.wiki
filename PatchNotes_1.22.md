### ☑️ 1) *
*

### ☑️ *) Fixes:
- Fixed an issue where disease agents (parameter _Zombies.DiseasesToPlayerAgents_) were not affecting players with deep wound bleeding (Inedia Pain System) when the _AddOnlyIfBleeding_ flag was active. However, now, in the case of deep wound bleeding, this logic will only trigger if a direct hit lands on the bleeding limb. If the limb is bandaged, it is not considered bleeding, however, if the bandage starts leaking, it will be treated as bleeding, and this logic will trigger.
- Fixed a compatibility issue with "TerjeSkills" related to the method `InediaInfectedAI_SyberiaCompatibility.GetSyberiaFractureChanceMultiplier()`, which occasionally caused errors.
- Added a delay for clearing Inedia-debuffs upon player spawn. This may help resolve the issue where players sometimes spawn with debuffs, which is likely caused by a conflict with one of the mods.
- The minimum damage threshold required to sustain deep wounds/gunshot wounds/internal bleeding has been significantly reduced for firearm damage. This should eliminate situations where a character did not receive a deep wound when armor was penetrated due to post-penetration damage reduction. It also prevented bots with reduced damage from causing injuries due to this threshold.
