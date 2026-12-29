# EMBERKEEP

## Hero progression (v0.22.0, save version 11)
- Lyra (Archer) and Eldric (Apprentice Mage) level from 1 to 10. Other heroes still cap at 30.
- Defeated enemies give XP; gold can also buy a level. XP to the next level: 80 × 1.5^(level − 1).
- Per level: +35% base attack, +20% base HP, +2 defense. Lyra also gains +3% attack speed, Eldric +3% skill power.
- Level 10 unlocks a permanent class: Lyra becomes Ranger or Sniper, Eldric becomes Archmage or Summoner. Class stats and skills are in `CLASSES`; the choice is saved as `heroes[id].evolution`.
- Version 9 saves with Lyra or Eldric above 10 are set to 10 and refunded the gold price of the extra levels. The old save is kept as `ikd.save.v9`.
