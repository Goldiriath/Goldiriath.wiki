Active Skills [A] are for the alpha, while we will wait a bit with implementing Passive Skills [P].
Skills have checkboxes, if the box is checked then that skill is implemented.

Skills

Bow:
- DPS
  - [ ] Bleeding Arrows [A]:
    - All Bow damage skills deal bleed damage equal to 0.3 times normal damage, over 1 second. (basic attacks included)
    - 10 secconds duration.
    - Costs 15 mana.
    - 15 second cool down.
    - Requires none.

  - [ ] Power shot [A]:
    - Shoots one arrow dealing 1.7 times normal damage ignoring 30% of the enemy's armour.
    - Costs 30 mana.
    - 15 second cool down.
    - Requires one Bow skill.

  - [ ] Punch shot [A]:
    - Shoots one arrow with significant knock back dealing normal damage and slowing (slowness 1 for 4 seconds).
    - Costs 20 mana.
    - 25 second cool down.
    - Requires two Bow skills.

  - [ ] Spread shot [A]:
    - Shoots 7 arrows in a cone dealing 0.7 damage each and slowing (slowness 2 for 6 seconds).
    - Costs 25 mana.
    - 20 second cool down.
    - Requires two Bow skills.

  - [ ] Strong Grip [P]:
    - While a bow is equiped the arrows of the player will have its flight speed increased by 10%
    - Requires tree Bow skills.

Wand
- DPS
  - [ ] Ward [A]:
    - Gives the player an elemental protective ward (you can chose between 4 elements).
      - Gives the player a shield equal to 2 times the damage of the wand of that player.
      - Fire, Water, Wind, Earth.
      - While the shield is intact the element of that shield empowers the users other spells.
    - Costs 20 mana.
    - 10 second cool down.
    - Requires none.

  - [ ] Elemental Blast [A]:
    - Deals normal damage with added effects for each element,
      - Fire: also burn the target for 0.4 times normal damage over 6 seconds.
      - Water: slow the target 30% for 8 seconds.
      - Wind: has a 50% reduction in mana cost
      - Earth: apply a weak knock back.
    - Cost 20 mana
    - 10 second cool down.
    - Requires one Wand skill.

  - [ ] Elemental Wave [A]:
    - The effects is based on the users element.
      - Fire: sets a cone area in front of the player ablaze dealing 0.5 times normal damage each second to every enemy caught in the wave (lasts for 6 seconds)
      - Water: summons a wave of water dealing 2 times normal damage to enemy’s caught in the wave and also stunning them for 2 seconds
      - Earth: summons a wall of earth knocking back everyone at it hits (lasts 6 seconds)
      - Wind: a wave of wind dealing 1.8 times normal damage, knocking back enemy’s hit and returning 5 mana per hit enemy.
    - 10 second cool down.
    - Costs 50 mana.
    - Requires two Wand skills.

  - [ ] Draw Power [A]:
    - Drains 12% of the users maximum health (can kill the user) while empowering the user.
      - Gives 25 mana.
      - Gives 5% extra damage for 10 seconds.
    - 5 second cool down.
    - Costs 12% maximun health (no damage reduction aplied).
    - Requires three Wand skill.

  - [ ] Increasing Power [P]:
    - While wielding a wand the maximun mana of the player is increased by 10, and his/her spells deal 3% more damage.
    - Requires three Wand skills.


Sword
- Tanky
  - [ ] Holy Slam[A]:
    - The player slams the enemy with its blade imbued with holy energy. This deals high dammage to undead enemy's
      - Deals 1.2 times the swords base dammage with 80% bonus dammage against undead.
    - Costs 10 mana.
    - 10 second cool down.
    - Requires none.

  - [ ] protective formation [A]:
    - The player goes into a defencive stance absorbing 50% of dammage taken for 5 secconds and gaining all absorbed dammage as a shield that lasts for 10 secconds (shield is gained after the dammage absorbsion ends).
      - Gives the player a shield equal to 50% dammage taken over 4 secconds.
      - shield expires after 30 seconds.
      - the players agro is increased by 50% while the damage reduction is active.
    - Costs 50% current mana. (current mana as in 50% of the mana the player currently has, minimal cost is 10 mana)
    - 60 second cool down.
    - Requires one Sword skill.

  - [ ] Blessing [A]:
    - The player says a quick prayer that heals the player for 5% maximum health + 10% missing health.
    - Costs 20 mana.
    - 30 second cool down.
    - Requires two Sword skills.

  - [ ] Divine Light [A]:
    - The player trows a ball of holy energy to an ally healing said ally.
      - heal the target for 8% max health + 16% missing health over 8 seconds.
    - Costs 15 mana.
    - 10 second cool down.
    - Requires two Sword skills.

  - [ ] Hidden blessing [P]:
    - While wielding a sword increase incomming and outgoing healing by 15%.
    - Requires 3 Sword skills.

Knife
- Burst
  - [ ] Stealth[A]:
    - The player can go in and out of stealth costing some mana each second the player is in stealth.
      - While in stealth the agro of the player is multiplied by 0.1 (mobs will be less likely to attack the player)
      - Stealth will be broken if the player recieves dammage.
      - Steath wil also be broken if the player attacks, this attack will deal 50% more dammage.
      - The player cannot go into stealth while in combat (he/she has recieved dammage in the last (TDB) seconds).
      - stealth will be broken if the player sprints
    - Costs 2 mana per second
    - One second cooldown
    - Requires none.

  - [ ] Backstab [A]:
    - The player backstabs a nearby enemy dealing high dammage and ignoring armor if the it was cast from stealth.
      - deals 1.5 times normal damage
      - if cast from stealth will ignore 70% armor
    - Costs 20 mana.
    - 30 second cool down.
    - Requires one knife skills.

  - [ ] Execute [A]:
    - The player attacks the enemy to fataly wound it.
      - deals normal damage and bleeds the target for 50% of its missing health over 5 seconds.
      - the player gains speed 1 for 5 seconds and 30 mana if the target is killed while the bleed is active.
    - Costs 20 mana.
    - 40 second cool down.
    - Requires two knife skills.

  - [ ] Shank [A]:
    - The player shanks an enemy, this deals moderate damage and can be cast often.
      - deals 0.8 times normal damage
      - bleeds for 0.5 times normal damage over 5 seconds
      - slows the target for 3 seconds (slowness 1?)
    - Costs 10 mana.
    - 6 second cool down.
    - Requires two knife skills.

  - [ ] Razor Sharp [P]:
    - While wielding a knife, all your bleeds will deal 10% more damage.
    - Requires 3 knife skills.