# Skills and Secondary Stats

**Status:** Active design specification. Confirmed decisions are recorded as requirements; unresolved details are explicitly marked open.  
**Scope:** Character skills, calculated secondary stats, body condition, survival, injury, medication, and humanity-dependent physiology.

## Documentation maintenance

Two Moons design decisions are recorded in this repository continuously, not only at major milestones. When a decision is confirmed, update the relevant documentation as soon as practical and before moving substantially onward to another topic. Keep confirmed decisions, proposals, and unresolved details distinct. Verify each successful GitHub write; never treat chat history as the sole project record.

## 1. Foundational distinction

### Skills
Skills are trainable capabilities that improve through actions and practice. They represent what a character has learned to do.

### Secondary Stats
Secondary Stats are calculated measurements of a character's capabilities, condition, or limitations. They are not necessarily trained directly. They are influenced by skills, equipment, body modifications, biology, current conditions, and other systems.

There is no separate base-attribute category at this stage.

### Skill versus knowledge
- **Skill** is practical proficiency.
- **Knowledge** is awareness of a particular recipe, design, process, or procedure.
- Many production tasks require both.
- Knowledge can come from blueprints, recipes, documentation, NPCs, discovery, or research.
- High skill does not automatically teach every recipe or process.

Skills should remain independently valuable while interacting through cross-skill synergies. Progression should unlock meaningful capabilities and interactions, not only numerical bonuses.

## 2. Confirmed Skills

The current confirmed list contains **26 skills**. Removed or rejected candidates are listed afterward.

### Physical and combat

#### Strength
Raw physical force: hit strength, lifting strength, and the ability to apply force.
- Increases melee weapon attack force/damage.
- Improves mining effectiveness through physical force.
- Helps with forceful swinging, chopping, breaking, striking, lifting, and moving objects.
- Progressively opens environmental routes by overcoming physical obstructions such as heavy doors, fallen objects, and blocked passages.
- Carry capacity increases at selected Strength progression milestones, not necessarily at every level.
- Has milestones/perks that benefit multiple gameplay aspects.
- Synergizes with Melee, Mining, Forestry, and other force-dependent activities.
- Strength is the ability to produce force, not proficiency with a weapon or trade.

#### Endurance
Sustained physical performance and ability to withstand punishment; it is not additional Health.
- Increases running speed.
- Improves breath-holding capability.
- Provides a damage-soaking buffer against blunt attacks, helping prevent injuries from accumulating.
- Can slow natural blood loss when bleeding.
- The buffer is distinct from injury severity and blood-loss rate.
- Exact buffer regeneration rules (during combat, after combat, and during rest) remain open.

Fistfights should be gradual contests of bruising and injury rather than instantly lethal exchanges. Punches can roll for bruising; repeated hits to the same location worsen existing bruising and can increase internal bleeding. Critical hits may cause immediate body-part damage.

#### Agility
Speed, coordination, and sharp reflexes.
- Increases running speed while making each unit of Stamina more valuable; unlike Endurance, it improves movement speed without proportionally increasing stamina cost.
- Improves swimming speed; swimming is not a major enough feature to need its own skill.
- Improves chances to dodge, parry, and block through reflexes.
- Increases combat-roll distance.
- Improves navigation through tight squeezes, difficult climbing spaces, and dangerous booby traps protecting higher-level areas.
- Opens exploration routes by navigating through or around obstructions and hazards, unlike Strength, which overcomes physical obstructions.

#### Accuracy
Hand-eye coordination, precision, and fine motor control.
- Trained through hand-to-hand combat, melee, ranged combat, and assembling delicate machinery with intricate parts.
- Improves precision of melee/hand-to-hand attacks and targeted strikes.
- In hard-aiming firearm use, affects how close bullets land to the crosshair centre.
- Has a stronger role in assisted/auto-aim shooting, where RNG determines whether a hit lands.
- Governs accurate assembly of intricate devices; complex builds may require sufficient Accuracy.
- Throwing and projectile trajectory can be handled primarily through Accuracy rather than a separate Ranged skill.
- Accuracy is not Intelligence or knowledge.

#### Melee
Independent weapon-proficiency skill, distinct from Strength and Agility.
- Unlocks access to additional melee weapons as it advances.
- Gradually increases base damage across melee weapons.
- Does not make low-level weapons automatically best; weapon statistics and characteristics remain important.
- Heavy weapons can benefit more from Strength; smaller/faster weapons can benefit more from Agility.
- Accuracy also affects precision and placement.

Melee performance has three independent layers:
1. Character proficiency (Melee skill).
2. Physical capabilities (Strength, Agility, Accuracy).
3. Weapon characteristics and equipment progression (damage, speed, reach, weight, handling, etc.).

#### Firearms
Follows the broad proficiency structure of Melee.
- Gradually increases firearm base damage and proficiency.
- Unlocks access to more advanced firearm types.
- Accuracy affects shot placement relative to the crosshair in hard aiming and plays a stronger role in assisted aiming.
- Strength helps handle oversized/heavy weapons such as Gatling guns or rocket launchers.
- Weapon characteristics and upgrades remain independently important.

#### Driving
Independent trainable skill.
- Rewards sustained accident-free driving.
- Awards additional XP for following road laws; safe/legal driving is intentionally rewarded, not merely distance travelled.
- Unlocks access to better and larger vehicles.
- Improves handling across vehicles, including turning, braking responsiveness, and reduced sliding on low-friction surfaces.

#### Stealth
Independent skill focused on remaining undetected around enemies.
- Gains XP by remaining undetected near enemies; sustained stealth contributes to progression.
- Successfully overhearing complete enemy conversations grants a substantial one-time XP reward.
- Eavesdropping can reveal exposition contributing to Deep Thought, side missions, and rare fringe opportunities/rewards.
- Body modifications influence stealth: standard prosthetics make stealth harder; android components can make it easier; other configurations may have different trade-offs.
- Stealth is both an avoidance tool and a way to discover narrative information.

### Social and intellectual

#### Communication
A major progression skill representing the ability to think quickly and speak confidently.
- Unlocks expanded dialogue options and additional questions.
- Can make quests easier through information gathering, alternative solutions, and better understanding.
- Enables negotiation for higher pay and better terms.
- Makes NPC recruitment easier.
- Enables special interactions with different kinds of conversational partners.
- Allows engagement with increasingly charismatic, influential, or difficult people.
- Supports sophisticated endgame conversations that can contribute toward the finale.
- Does not guarantee agreement, persuasion, recruitment, or friendship.
- Does not measure likability. NPCs can dislike, hate, or mistrust a well-spoken character.
- Works alongside NPC-specific relationships, personalities, opinions, preferences, and circumstances.
- Expands what the player can say and do, not the certainty of the outcome.
- Synergizes with Intelligence: Intelligence concerns what the character knows and understands; Communication concerns how effectively they express it.

#### Intelligence
Capacity to learn, reason, analyze information, recognize patterns, and solve complex problems.
- Primarily helps recognize and explain opportunities rather than opening previously inaccessible doors.
- Players who already know where to go or what to do can use their own knowledge to bypass character hints.
- Solving puzzles, riddles, and intellectual quest/world challenges awards Intelligence XP.
- Supports Deep Thought, the main-story thought system. Higher Intelligence develops clearer, more complete thoughts and helps connect information earlier; essential story information should not become inaccessible to low-Intelligence characters.
- Supports research and study of books, manuals, blueprints, documents, and other resources held in settlement or player housing inventory.
- Higher Intelligence can reveal additional recipes and plans from rereading the same source, including higher-tier versions made with mid-tier materials.
- Newly discovered plans are automatically added to the shared knowledge catalogue for other players.
- Previously studied books remain available for rereading; characters can return when Intelligence is higher to discover further plans.
- Intelligence does not automatically grant knowledge; a relevant source, experiment, or discovery is still required.
- Learning-efficiency benefits (such as modestly improved XP gain for other skills) remain under consideration and are not finalized.

### Gathering

#### Mining
Independent trainable gathering skill.
- Identifies ore-bearing rocks and deposits.
- Progressively unlocks harder tiers of ore as Mining reaches milestones.
- Improves extraction proficiency/effectiveness.
- Strength contributes physical force but does not replace Mining proficiency.
- Mining is its own skill and independently benefits the miner.

#### Forestry
Independent trainable gathering skill, progressing similarly to Mining.
- Identifies harvestable trees and timber types.
- Progressively unlocks more difficult/valuable timber opportunities as Forestry advances.
- Improves harvesting proficiency.
- Forestry supplies timber for Carpentry.

#### Fishing
Independent tiered gathering skill with multiple methods and tools.
- Methods include rods, spears, nets, cages, and others.
- Unlike Mining's main-tool tier structure, each Fishing method has its own range of fish/catches and progression.
- Most methods are available at low levels; more dangerous or exotic opportunities require higher levels.
- Supplies varied ingredients for Cooking.

#### Farming
Independent skill that progressively unlocks crops and plants.
- Higher levels provide access to more advanced/demanding agricultural opportunities.
- Includes animal husbandry: raising, breeding, and caring for livestock. Animal Husbandry is not a separate skill.
- Supplies ingredients and resources for Cooking.

#### Foraging
Gathering skill for naturally occurring resources without killing wildlife.
- Collects wild plants, berries, mushrooms, herbs, materials, and seeds.
- Search zones contain naturally occurring growth.
- Seeds can support Farming.
- Progression improves proficiency and access to more valuable or difficult-to-find resources.
- Synergizes with Farming and Cooking.

#### Hunting
Independent gathering skill focused on tracking and harvesting wildlife.
- Supplies meat and animal-derived food ingredients.
- Supplies hides, fur, bones, and other animal resources.
- Includes tracking and following wildlife.
- Progression unlocks more challenging wildlife and opportunities.
- Synergizes with Cooking, Leatherworking, and related production.

#### Salvaging / Scavenging
Independent gathering skill.
- Searches abandoned buildings, ruins, wreckage, discarded objects, dumps, and waste-disposal areas.
- Recovers reusable materials, machinery, components, and supplies.
- Higher levels unlock more valuable, difficult, or specialized salvage opportunities.
- Can support more automated dump scavenging for settlement resource collection.
- Synergizes with Engineering, Mechanics, and related production.

### Production and manufacturing

#### Blacksmithing
Works and shapes metals.
- Produces metal tools, weapons, equipment, and metal components for larger constructions and machines.
- Unlocks increasingly advanced metalworking techniques and products.
- Synergizes with Mining, Tailoring (which supplies some materials), and Engineering.

#### Carpentry
Works wood and constructs wooden structures.
- Produces furniture, tools, equipment, wooden components, houses, buildings, and structural components.
- Unlocks advanced woodworking techniques, materials, and construction possibilities.
- Forestry supplies timber; Carpentry turns it into products and structures.

#### Cooking
Prepares food from gathered and cultivated ingredients.
- Unlocks increasingly elaborate recipes and uses varied ingredients from Fishing, Farming, Foraging, and Hunting.
- Supports settlement food production and NPC cooks.
- Food is a survival requirement, not merely an efficiency bonus: players must eat to avoid starvation.
- NPC nutrition affects productivity, efficiency, and wellbeing; better meals can improve these outcomes.

#### Tailoring
Creates and processes textiles and related materials.
- Produces fabrics/materials from raw fibres and other suitable resources.
- Produces clothing, specialized garments, bags, and textile-based equipment.
- Supplies protective fabrics/materials and inputs for other manufacturing.
- Remains separate from Leatherworking.

#### Leatherworking
Processes animal hides and manufactures leather goods.
- Processes raw hides into usable leather/materials.
- Produces leather clothing, armour, bags, and equipment.
- Unlocks increasingly advanced techniques/products.
- Synergizes with Hunting and Tailoring for combined textile/leather products.

#### Engineering
Broad technical production skill covering design, development, construction, and implementation of engineered systems.
- Includes mechanical, civil, electrical, software, aerospace, and other engineering disciplines.
- Covers machines, mechanisms, motors, moving components, infrastructure, structural systems, circuits, power systems, wiring, generators, electronic components, software, control systems, automation, programming, and advanced propulsion/space-age technologies.
- Higher levels unlock sophisticated systems that combine multiple engineering disciplines.
- Electronics is not a separate skill; complex electronic systems are part of higher Engineering.
- Intelligence supports research, learning, and discovery of alternate plans; Engineering is practical proficiency in producing engineered components and systems.
- Accuracy can support intricate assembly.
- Mining, Salvaging, Blacksmithing, and Carpentry supply materials/components.
- Uses the shared knowledge catalogue for recipes, plans, and designs.

#### Mechanics
Constructs, maintains, diagnoses, and repairs mechanical systems, especially combustion-powered machinery and older/cheaper technology not involving circuit boards/processors.
- Works with combustion engines, mechanical power systems, vehicles, mechanical equipment, moving components, and metal housings/casings.
- Can manufacture/assemble simpler mechanical machines.
- Repair responsibility depends on the damaged component, not the overall technology level.
- A high-tech machine with a damaged PCB and damaged metal casing can require Engineering for the PCB and Mechanics for the casing.
- Mechanics can repair mechanical portions of high-tech machines; Engineering handles electronics, circuit boards, processors, and advanced electronic components.

### Medical and chemical

#### Medicine
Practical ability to treat injuries and medical conditions.
- Sets broken bones, stitches and dresses wounds, cleans wounds, treats burns, manages bleeding/injuries, diagnoses conditions, performs advanced medical procedures, and administers drugs/remedies safely.
- Useful without Chemistry; many injuries can be treated with basic tools and supplies.
- Higher Medicine can recognize safety warnings on drugs before administering them to self/others.
- Warnings can teach players real medication-use principles and may be disabled if intrusive.
- Medicine proficiency does not make dangerous drugs harmless.
- Pain management can be medical, but suppressing pain does not necessarily heal the underlying injury.

#### Chemistry
Produces, formulates, and manufactures medicines, drugs, chemical remedies, treatments, and supplies.
- Develops stronger and more sophisticated formulations.
- Supports experimentation and discovery of formulations.
- Can supply other production processes.
- Medicine treats conditions; Chemistry creates remedies and drugs.
- Drugs can help substantially while also carrying risks such as adverse effects, side effects, dependency, and overdose.

## 3. Removed or rejected skill candidates

- **Ranged:** Not a standalone skill; throwing/projectile functionality is handled primarily through Accuracy and other relevant skills.
- **Magic:** Not part of the game.
- **Electronics:** Not a separate skill; included in Engineering.
- **Swimming:** Not a separate skill; Agility improves swimming speed and Endurance improves breath-holding.
- **Animal Husbandry:** Included under Farming.
- **Leadership:** Shelved; do not add it as a renamed settlement-management or NPC-coordination skill.
- **Drug Resistance and Pain Resistance:** Secondary Stats, not Skills.
- **Good and Evil:** Not Skills. Morality/reputation is a separate layered system.

## 4. Morality and reputation (separate system)

Good and Evil are not skills or a single global morality meter. The system has several layers:
1. **Historical reputation:** Past actions settle over time and form a general impression among people the character has not met.
2. **Second-hand impressions:** NPCs who have met the character can tell others about them.
3. **First-hand impressions:** NPCs retain their own direct experiences and opinions.
4. **Personal judgement:** NPCs compare what they have heard with the character's current behaviour and decide whether to give them a chance or maintain their prior view.

Reputation influences how people initially approach the character; behaviour influences whether they continue believing what they have heard. NPC personalities, relationships, opinions, preferences, and circumstances remain distinct.

Humanity-dependent restrictions described below affect the character's **recent behaviour measurements**, not the historical reputation record. A heavily modified character may have a severe good/evil history but become increasingly constrained to neutral current behaviour. Historical reputation does not disappear.

## 5. Secondary Stats: foundational rules

Secondary Stats are calculated readouts of current condition, capability, and limitations. They are affected by Skills, body configuration, equipment, drugs, injuries, environment, and other systems. They are not direct progression skills.

### Health and blood

#### Health
Health represents the amount of blood remaining in the character's body and how close they are to bleeding out. It is not a conventional hit-point pool.
- Characters can die from blood loss, whether internal or external.
- Each body part also has its own integrity value; this is separate from total blood volume.

#### Blood Loss
A separate Secondary Stat measuring the current rate of blood loss from internal and external bleeding.
- Health is remaining blood volume.
- Blood Loss is the current rate at which blood is being lost.
- Medicine and injury treatment address the source of blood loss.

### Pain and pain suppression

#### Pain
Pain is a stacking condition/debuff, not a conventional trained stat.
- Pain accumulates into increasingly debilitating levels.
- High pain degrades Skills and other performance, including concentration and the ability to function.
- Pain should interfere with progress until treated or suppressed.
- Suppressing pain does not necessarily heal the underlying injury.

#### Pain Resistance
A Secondary Stat measuring the character's ability to block or suppress pain signals reaching the brain.
- Higher effective Pain Resistance reduces or delays performance penalties from accumulated Pain.
- Pain medication and other medicinal compounds can temporarily increase pain suppression.
- Pain Resistance does not heal injuries, stop bleeding, or restore damaged body parts.
- Repeated use of a pain-suppressing compound builds tolerance to that specific compound, reducing its effectiveness and duration.
- Players may take larger or more frequent doses to maintain suppression, increasing overdose risk.

### Drug Resistance and tolerance

Drug Resistance is a Secondary Stat category with distinct compound-specific tolerance and antibiotic-resistance behaviour.

#### Compound-specific tolerance
- Each drug compound has its own tolerance progression.
- Repeated use builds tolerance to that particular compound.
- Increasing tolerance reduces effectiveness and/or duration.
- Most tolerance gradually recovers with time away from the compound.
- Recovery rates differ: some compounds recover relatively quickly; others take much longer; some may be extremely persistent or nearly permanent.
- Combined compounds build tolerance to every constituent compound at the same time.
- Example: repeatedly taking a combined pain suppressant/stimulant increases tolerance to both constituent compounds.
- Increased tolerance can encourage higher dosing and increase overdose risk.

#### Antibiotic resistance
- Repeated antibiotic exposure can contribute to resistant infections.
- Resistance is tracked as a problem affecting the character and is included under Drug Resistance, even though the biological resistance mechanism belongs to infectious organisms within the body.
- Resistant infections become harder to treat; previously effective antibiotics may become less effective or stop working.
- Alternative or more advanced treatments may be required.
- Resistance may persist beyond the original infection depending on the resistant microorganisms involved.

General ability to withstand poisoning or harmful chemical exposure may relate more to Endurance; do not assume every toxic exposure belongs under Drug Resistance.

### Respiratory systems

#### Lung Capacity
Measures respiratory capacity and ability to maintain oxygen supply.
- Determines breath-holding duration and tolerance of oxygen-deprived environments.
- Endurance improves breath-holding capability.
- Smoking and respiratory disease affect Lung Capacity while the character continues smoking or has the disease; these are not automatically permanent reductions.
- Biological lungs remain relevant to humans and body configurations retaining them.

#### Oxygen Capacity
A separate stat for androids using oxygen compressors rather than conventional lungs.
- Compressors store oxygen and use it over time to sustain remaining biological components.
- Oxygen Capacity measures stored oxygen capacity.
- Oxygen must be replenished through suitable equipment/facilities.
- Fully robotic characters without biological components do not require biological oxygen support.

### Hydration and Nutrition

#### Hydration
A progressive dehydration condition, with increasingly severe stages and physical penalties; it can become life-threatening.
- Recovery comes from drinking and potentially appropriate medical treatment.
- Requirements depend on remaining biological components and installed technology.
- Humans retain ordinary hydration requirements.
- Cybernetic/android replacement of major biological components changes water requirements.
- Some cybernetic products/components require proprietary consumables supplied by their manufacturer to remain functional/powered.

#### Nutrition
A survival requirement, not merely an efficiency modifier.
- Players must eat to avoid progressive starvation and worsening physical/mental performance.
- Food variety and nutritional quality matter.
- NPC nutrition affects needs, productivity, efficiency, and wellbeing; better meals can improve these outcomes.
- Requirements change as biological components are replaced.
- Some cybernetic systems may require specialized food or manufacturer-specific products.
- Some manufacturers may deliberately make products dependent on proprietary consumables.

### Rest

Rest is a progressive sleep-deprivation condition, not simply a regenerating meter.
- Deteriorating Rest causes physical/mental performance and concentration penalties.
- Extreme deprivation can cause hallucinations, passing out, and death.
- Sleep is the primary recovery method.
- The amount of biological tissue determines conventional rest requirements.
- More replacement of human parts means less conventional rest is required.
- If the head/brain is replaced with an artificial system, the biological brain no longer needs sleep; simple reboots can clear errors.
- Remaining biological components still require rest and maintenance.

Neglecting biological maintenance in an android can cause biological tissue to degrade, rot, detach, or be lost. If a full biological limb deteriorates and is lost, consequences can include death. A fully robotic character has no biological rest requirement.

### Temperature

Temperature measures body temperature and physiological consequences of heat/cold exposure.
- Environmental exposure changes body temperature.
- Cold can cause hypothermia; heat can cause hyperthermia.
- Both progress through increasingly dangerous stages, impairing performance and potentially causing unconsciousness or death.
- Clothing, shelter, and environmental protection affect temperature regulation.
- Cybernetic/android characters retaining biological tissue still require temperature regulation through circulating blood.
- Temperature requirements remain broadly similar through most modification progression.
- Endgame technology may provide internal blood-rewarming to improve circulation and heat distribution, particularly in cold environments.

### Stamina

Stamina is an exertion meter depleted by demanding activity and replenished through rest/reduced exertion.
- Running, fighting, climbing, and other demanding actions consume Stamina.
- Endurance improves sustained physical performance.
- Agility improves movement speed without proportionally increasing stamina cost, making each unit of Stamina more valuable.
- Biological limbs individually consume Stamina when performing demanding actions.
- Replacing individual biological limbs with cybernetic/android parts means those limbs no longer consume conventional biological Stamina.
- Remaining biological limbs continue to consume Stamina.
- Artificial limbs may have separate power consumption or mechanical limitations; those belong to equipment/system design, not biological Stamina.

### Sanity

Sanity measures the character's overall psychological wellbeing and ability to function mentally and socially.
- Sanity can deteriorate through psychologically damaging experiences and circumstances.
- Sleep deprivation can damage Sanity; hallucinations are a consequence of Sanity deterioration rather than necessarily a direct sleep-deprivation effect.
- Other influences can include trauma, violence, exposure to disturbing events, and actions the character is forced to commit, whether good or bad.
- In favourable circumstances, Sanity recovers very slowly over time.
- Deliberate activities, experiences, and interactions can accelerate recovery.
- Harmful circumstances can prevent recovery or continue deterioration.
- Declining Sanity can impair social functioning and contribute to psychological disturbances and hallucinations.
- Sanity is not a morality meter. A character's psychological response to actions depends on their personality and circumstances, not an automatic good/evil judgement.

### Emotional Capacity

Emotional Capacity measures the character's ability to experience and express emotional responses, including empathy, affection, grief, excitement, anger, and other emotions.
- It interacts with Communication: Communication is the learned skill of expressing thoughts and navigating conversations; Emotional Capacity concerns the character's ability to experience and express emotional responses to emotionally charged interactions.
- A highly skilled communicator may know what to say but lack the emotional capacity to genuinely feel or express an appropriate response.
- Emotional Capacity is distinct from Sanity: it concerns emotional capability, while Sanity concerns current psychological wellbeing.

Social Responsiveness was considered but removed as a separate stat because its proposed functionality overlaps with Emotional Capacity and Communication.

## 6. Humanity, body modification, and psychological range

Body modifications change the character's humanity and can alter the ranges or applicability of Secondary Stats.

### Humanity and Sanity
- As humanity decreases through cybernetic/android modification, the available range of conventional Sanity narrows.
- The character gradually loses the ability to reach extreme sane or insane states, becoming increasingly neutral by design.
- At full robotic conversion, conventional Sanity no longer applies; the character occupies a cold, calculating middle ground.
- Sanity recovery and deterioration are not simply disabled at every intermediate stage; the available range narrows progressively.

### Humanity and recent moral behaviour
- The existing layered reputation system remains intact.
- Historical reputation remains based on past behaviour and does not get erased by modification.
- Humanity-dependent programming narrows the extremes available to the character's recent good/evil behaviour measurements.
- A character with a historically good or evil reputation may behave increasingly neutrally after extensive conversion.
- People can still know the character's history while observing that their current behaviour is unusually neutral.

### Permanent trade-off
The loss of humanity is a deliberate, permanent player choice. Players weigh increased capability against sacrificing humanity. Programming restrictions are immutable; players cannot later install an upgrade that restores all lost human emotional/moral capabilities while retaining the full mechanical benefits.

### Emotional Capacity
- Humanity directly restricts Emotional Capacity.
- Social Responsiveness is not a separate stat.
- Communication remains independently trainable.
- A fully android character may logically understand another person's distress yet struggle to offer human reassurance, friendship, or subjective advice because its programming avoids uncertain or potentially harmful recommendations.
- This restricts both extremes: extreme harmful behaviour may be prevented, but spontaneous extreme kindness, empathy, and emotional support can also become difficult.

## 7. Body condition and injury system

Individual injuries are tracked within the injury system, not as Secondary Stats.

### Body-part integrity
Every damageable body part has its own integrity/condition value indicating how close it is to injury, breaking, complete severing, or being lost. This is separate from overall Health/blood volume.

### Injury records
- Each body part maintains a list of all current injuries affecting it.
- Selecting a body part in the body-condition interface displays its integrity, all current injuries, injury details/severity, bleeding, functional consequences, and treatment options.
- Multiple injuries can coexist on one body part (for example, a fracture, deep laceration, and bruising).
- Treating one injury does not automatically resolve other injuries.

### Body-condition interface
The player can select/highlight each damageable body part on a body representation.
The selected part displays:
- Current body-part integrity and proximity to being lost.
- Complete list of current injuries.
- How badly the part is hurt and in what ways.
- Relevant bleeding and functional consequences.
- Available treatment information.

The interface also provides quick-use treatment interactions for bandages, drugs, and other medical supplies/tools.

### Injury recovery
Minor injuries can resolve naturally:
- Bruises heal over time.
- Small cuts heal over time.
- Minor bleeding can stop naturally.

Serious injuries require intervention before proper healing can begin:
- Large cuts require treatment to stop bleeding.
- Internal bleeding requires intervention to stop the source of bleeding.
- Stopping bleeding and healing the wound are separate stages. A treated wound can stop bleeding while remaining damaged and requiring time to heal.

### Deterioration and complications
Untreated injuries can worsen over time:
- Continued blood loss can cause death.
- Infection can develop.
- Tissue can deteriorate.
- Permanent impairment can result.
- A body part can become irreversibly damaged or lost.

### Infection
- Infection uses a general severity/progression model.
- Infection is not inherently more severe because of the body part's location; outcomes can differ according to the affected part.
- Examples: severe leg infection can lead to leg loss; eye infection can lead to eye loss.
- Untreated infection can progress from localized infection to systemic infection, threatening the whole character and potentially causing death.
- Timely treatment or removal of irreversibly infected tissue can prevent further spread.
- Infection severity and eventual body-part-specific consequences are distinct.

## 8. Medical printers and recovery after death

Medical printers clone/print a replacement character when the player dies or becomes too sick.
- Death is not necessarily permanent, but recovery has a cost.
- The replacement retains established character progression while potentially restoring physical condition.
- Cancer is removed when the character respawns at the medical printer.
- The printer allows recovery from most conditions at a cost, so many biological diseases/conditions are survivable through printing rather than permanent character loss.
- Cancer is a progressive condition that deteriorates the character over time until treated or death.

### Luck

Luck is a Secondary Stat representing a character's accumulated positive fortune and its influence on favourable RNG outcomes.
- Luck begins at **1**.
- The value can increase through qualifying actions, discoveries, or collected objects that grant luck.
- Some luck sources are conditional on possession. For example, a lucky rabbit's foot increases Luck while it remains in the character's inventory; removing or losing the item removes that item's contribution.
- Higher Luck gradually biases favourable RNG outcomes in the character's favour. It influences probability rather than guaranteeing success.
- Unfavourable or bad-luck outcomes are possible, but should be relatively uncommon.
- Certain objects carry negative Luck bonuses/modifiers, reducing the character's Luck while their effect applies.
- The intended item distribution is approximately **18–19 positive-Luck items for every 1–2 negative-Luck items**. Negative-Luck items are deliberately uncommon.
- Negative-Luck items should be tempting to use because of their otherwise desirable qualities or utility. Their negative Luck creates a trade-off: the player accepts the bad-luck effect and must overcome it for the item to become worthwhile and function normally in practice.
- Luck can improve the chance of winning a gamble.
- Luck can improve the chance of landing a hit when using assisted/auto-aim.
- Luck can provide a chance to succeed in a social interaction when Communication is not high enough to guarantee success: the character may get lucky and phrase something well enough to succeed.
- Luck supplements relevant skills and circumstances; it does not replace them or make every uncertain action succeed.

## 9. Open details (not yet finalized)

The following details should remain open until explicitly decided:
- Exact numerical formulas, thresholds, and progression rates for Secondary Stats.
- Endurance-buffer regeneration rules.
- Exact relationship between pain accumulation, Pain Resistance, and individual drug effects.
- Exact tolerance and recovery curves for each compound.
- Which compounds have exceptionally persistent or near-permanent tolerance.
- Specific antibiotic-resistance progression and treatment rules.
- Exact medical procedures and treatment requirements for each injury.
- Infection progression rates, treatments, and systemic infection details.
- Detailed cancer types, symptoms, treatments, and progression.
- Exact biological maintenance requirements for each body configuration.
- Exact Stamina accounting and non-biological power consumption for artificial limbs.
- Exact Humanity thresholds and how each body modification changes Emotional Capacity, Sanity range, and recent moral-behaviour limits.
- Exact Luck scaling, probability weighting, upper bounds, and how Luck interacts with skill-based success chances.
- Which actions, discoveries, and collected objects grant permanent or conditional positive or negative Luck modifiers, how they stack, and when their effects apply or are lost.
- Exact frequency and probability rules for uncommon bad-luck outcomes.
- Specific design and balancing rules for negative-Luck items, including what makes each item tempting and how players overcome its drawback.
- Whether any additional Secondary Stats are needed after reviewing all gameplay systems.

Do not silently convert proposals or examples into confirmed mechanics. Keep confirmed requirements distinct from open implementation details.


## 10. Confirmed system review — 2027-01-01

This section records the latest explicit review and approval of the initial Skills and Secondary Stats rosters. **Where earlier sections of this document conflict with the canonical rosters or rules below, this section takes precedence until the design is deliberately revised.** Older material is retained as historical context and may contain decisions that need reconciliation.

### Canonical initial Skills roster

The initial roster currently contains **23 Skills**.

#### Character capabilities
1. **Strength** — Raw physical force: striking, lifting, applying force, overcoming physical obstructions, and contributing force to activities such as mining.
2. **Endurance** — Sustained physical performance and ability to withstand punishment; distinct from Health and Stamina.
3. **Agility** — Speed, coordination, reflexes, evasion, and navigating through or around obstacles and hazards.
4. **Accuracy** — Hand-eye coordination, precision, and fine motor control; contributes to precise attacks, firearm shot placement, throwing, and intricate assembly.
5. **Communication** — Ability to think quickly and express oneself effectively; expands dialogue, questions, negotiation, recruitment, and social interaction options without guaranteeing favourable outcomes.
6. **Intelligence** — Education, understanding, and general knowledge; supports knowledgeable/technical dialogue and determines general capability for increasingly advanced technological work. It does not automatically grant specific recipes, designs, or processes.
7. **Melee** — Independent melee weapon proficiency; unlocks more advanced weapon types and improves proficiency across melee weapons.
8. **Firearms** — Independent firearm proficiency; unlocks more advanced firearm types and improves proficiency across firearms.

#### Gathering
9. **Mining** — Identifies and extracts increasingly advanced ore and mineral resources.
10. **Forestry** — Identifies and harvests increasingly advanced timber.
11. **Farming** — Cultivates increasingly difficult and exotic plants and unlocks a wider variety of animals to raise.
12. **Foraging** — Finds increasingly valuable wild foods and seeds, including resources in more difficult/higher-tier areas. Supplies seeds for advanced Farming and remains a source of wild food.
13. **Hunting** — Unlocks increasingly challenging and exotic animal species and higher-tier hunting areas.
14. **Fishing** — Unlocks increasingly difficult fish species and higher-tier fishing locations.
15. **Salvaging/Scavenging** — Recovers resources and items from scavenging locations, including the three established dump-site types.

#### Crafting and production
16. **Blacksmithing** — Works metals and unlocks increasingly advanced metalworking and products.
17. **Carpentry** — Handles general woodworking and wooden creations.
18. **Construction** — Handles larger-scale or more complex building projects using a broader range of materials.
19. **Cooking** — Prepares increasingly sophisticated dishes and food products using ingredients from gathering and farming.
20. **Tailoring** — Produces increasingly advanced fabrics, clothing, protective garments, and other textile products.
21. **Engineering** — Produces increasingly sophisticated devices, electronics, machinery, and technological components.
22. **Mechanics** — Handles increasingly advanced mechanical systems, vehicle components, engines, machinery assembly, maintenance, and repairs.
23. **Electronics** — Handles increasingly sophisticated circuits, computing components, electrical systems, sensors, and electronic devices.

### Universal gathering and crafting progression

All gathering and crafting Skills use tiered progression. As a Skill improves, it unlocks the ability to find or produce increasingly sophisticated, advanced, rare, or exotic resources and items. Each profession has its own tiers, materials, activities, and challenges; the shared rule does not make the professions interchangeable.

- Gathering progression unlocks increasingly sophisticated or valuable resources and the ability to access more demanding resource opportunities and locations.
- Crafting progression unlocks increasingly advanced materials, recipes, designs, and finished products.
- Specific knowledge remains distinct from practical Skill. A high Skill level does not automatically grant every recipe, blueprint, or process.
- Skills remain independently valuable and may synergize with other Skills.

### Salvaging/Scavenging: dump-site progression and discovery

There are **three distinct dump-site types**, each of which can appear at different levels according to the zone.

- The same general dump-site type can appear in a low-level zone and a high-level zone.
- A low-level example (such as a level 1 site) provides basic materials and common items.
- A higher-level version (for example, a level 50 site) requires the corresponding Scavenging Skill level and provides more of the useful basic materials, as well as an expanded drop table with rarer and more exotic items.
- Higher-level zones contain more valuable junk and higher-level versions of the dump-site types.

Players may choose to focus a dump-site search on one material/item rather than collect a general assortment, but **a material can only be selected as a focus after it has been discovered at least once**.

- Every material in the game is intended to appear in the dump-site focus list.
- Undiscovered materials are visible but greyed out and cannot be selected.
- Discovery can occur through a random scavenging result or exploration-based discovery.
- Discovery by the player or any of their NPCs unlocks that material as a focus option.
- Targeted scavenging remains distinct from general/random scavenging.

### Canonical Secondary Stats roster

The initial Secondary Stats roster contains **11 entries**:

1. **Health** — The blood remaining in the body, specifically the blood still circulating correctly. Health is not a generic measure of all forms of survival or damage.
2. **Bleed Out** — The current rate of blood loss, measured in millilitres per second (**mL/s**). It includes both external and internal bleeding.
3. **Hydration** — Current body-water condition/percentage. Optimal hydration is the goal; falling below the optimal range causes increasingly severe negative effects.
4. **Nutrition** — Nutritional value/condition. It depletes over time, like Hydration but at a different rate. Falling below the optimal range causes increasingly severe negative effects.
5. **Lung Capacity** — Respiratory capacity and ability to take in, hold, and use oxygen; relevant to breath-holding and oxygen-dependent activities, including underwater survival.
6. **Temperature** — Internal body temperature, influenced by environmental conditions, clothing, shelter, and activity. Moving outside the optimal range causes increasingly severe effects.
7. **Rest** — Accumulated fatigue/sleep need. Sleep restores the character up to a Well Rested condition; continued wakefulness then causes progressive deterioration and increasing recovery needs. Exact awake-hour milestone effects are pending the user's existing notes and must not be invented.
8. **Sanity** — Psychological condition that shifts in response to what the character does and experiences. Low Sanity can cause psychological damage. It interacts with the separate Good/Evil systems and their past/present layers to influence character presentation and how NPCs perceive the character. Examples include a good but psychologically damaged/depressed presentation, an evil but psychologically damaged/psychotic presentation, an evil but highly sane/high-functioning sociopath presentation, and a good, highly sane/model-citizen presentation. These are possible expressions, not fixed classes. Sanity is not itself a morality measure.
9. **Stamina** — Immediately available physical energy for exertion. It is consumed by activities such as running, fighting, swimming, and climbing, and regenerates during recovery.
10. **Drug Resistance** — A calculated measure of resistance to drugs and chemical substances, potentially influenced by biology, exposure, and body modifications. It is not a directly trained Skill.
11. **Pain Resistance** — A calculated measure of how effectively the character tolerates and functions through pain; it can be influenced by injuries and biological or cybernetic body modifications. It is not a directly trained Skill.

### Health, Bleed Out, and the Health-bar display

Health and Bleed Out are separate measurements:

- Health is the remaining/effectively circulating blood.
- Bleed Out is the current rate of blood loss in mL/s, including internal and external bleeding.
- Blood loss reduces the Health value over time. The filled red portion of the Health bar shrinks in the conventional way as Health decreases.
- If a body part is suddenly lost, the character immediately loses the corresponding percentage of their total blood.
- Losing a body part also reduces the character's maximum blood capacity: the overall Health bar becomes physically shorter because there is less body to contain blood.
- Therefore, ordinary blood loss reduces the filled portion of the bar, while body-part loss reduces the bar's overall length. These effects should be visually distinguishable.
- A character can die with their blood intact from other causes, including (for humans) prolonged wakefulness, starvation, dehydration, or drowning. Health is not a universal survival meter.

### Body Part Conditions: separate injury system

**Body Part Conditions are not Health and are not part of the Secondary Stats roster.** Each body part has its own physical condition and injury severity.

The three severity tiers are:

| Tier | Conditions |
|---|---|
| Tier 1 — Minor | Cuts and bruises; these occupy the same low severity tier. |
| Tier 2 — Serious | Sprains and breaks. |
| Tier 3 — Critical | Partial or complete loss of the body part. |

Injuries can accumulate and overlap on a body part, potentially progressing toward more severe conditions. The severity tiers help the player gauge how close a body part is to severe injury and when treatment is needed. This body-part condition system operates separately from Health/blood.

### Cross-stat distinctions retained

- **Endurance vs. Stamina:** Endurance concerns sustained physical performance; Stamina is the immediately available energy pool.
- **Endurance vs. Lung Capacity:** Endurance can improve breath-holding performance; Lung Capacity represents respiratory capability.
- **Agility vs. Endurance for movement:** Both can improve running speed, but Agility improves speed without proportionally increasing Stamina cost.
- **Health vs. Body Part Conditions:** Health tracks circulating blood; Body Part Conditions track local physical injuries and severity.
- **Health vs. Bleed Out:** Health is remaining blood; Bleed Out is the rate at which blood is being lost.
- **Sanity vs. Good/Evil:** Sanity is psychological condition; Good/Evil history and present behaviour are separate moral/reputation layers that interact with psychological presentation.

## 11. Body Modification System — confirmed decisions (2027-01-01)

### Modification categories

Body modifications have five broad categories, progressing in capability and technological sophistication:

1. **Minor body modifications** — Do not require loss or replacement of a limb/body part. They provide relatively small enhancements and can be visibly gruesome or physically intrusive.
2. **Prosthetic parts** — Replace lost biological parts and primarily restore basic functionality; they are a functional crutch rather than an upgrade.
3. **Robotic upgrades** — Home-built or modified robotic replacements that add specialized capabilities beyond basic prosthetics. Examples include a loaded leg that propels the character into higher jumps, or spiked feet that add bleeding damage to kicks/melee combos.
4. **Cybernetics** — Advanced superhuman replacement parts.
5. **Android parts** — Cybernetic-level replacement technology using biological-looking materials/tissues to conceal the machinery and make the character appear human to an uninitiated observer.

These are distinct categories, not merely quality labels.

### Modular body-part coverage

Modifications can replace or augment individual parts, including:
- Left and right hands independently.
- Left and right feet independently.
- Left and right arms independently.
- Left and right legs independently.
- Torso.
- Left and right eyes independently.
- Left and right ears independently.
- Entire head.

Parts are modular: a character can have different technologies or qualities on different sides or body regions. An individual hand or foot can be replaced separately from its arm or leg.

### Quality, paired performance, and compatibility

- Individual modifications/components can have different quality levels within their category.
- For paired limbs, a weaker counterpart can limit the combined performance of the pair.
- For running performance, the two legs' relevant capabilities are averaged. Example: a 90% capable leg paired with a 50% capable leg gives 70% combined running capability.
- This averaging rule is established for paired-leg running performance; do not automatically apply it to every function without design review.
- Some high-end components require other components of a sufficiently high technological tier or quality.
- Low-tier components may be unable to operate an advanced system correctly. Depending on the combination, they may reduce performance or be incompatible altogether.

### Maintenance, removal, replacement, and transfer

- Modifications require maintenance; requirements differ by technology and component.
- Advanced modifications may require specialized tools, parts, technicians, or facilities.
- Modifications can generally be removed, replaced, upgraded, and transferred between characters.
- Permanent installations are exceptionally rare, not the normal rule.
- Neglect, faults, and damage can affect modification performance; exact deterioration and failure mechanics remain open.

### Rare hostile/permanent exception

A rare installed part may contain a hostile intelligence or malicious software that prevents removal and takes control of the character. Example: an apparently functional android replacement head contains a virus/personality construct created by its original user. It can alter the player's dialogue options and refuse uninstalling. If the player transfers to another synthetic body, the hostile intelligence can take control of that body and trigger a mission to track it down and recover the body. Resolving the encounter removes the virus and normalizes the head. This is a rare narrative exception, not a routine installation restriction.

### Facility and acquisition requirements

- **Biological part removal** requires a medical facility.
- **Prosthetic replacement parts** and **robotic upgrade parts** are store-bought items.
- **Cybernetic installation** requires a specialized facility.
- **Cybernetic removal** is performed at a technical facility.
- **Installing or repairing parts** requires an appropriate technical facility.
- **Android parts** require a more advanced medical-technological center capable of connecting synthetic machinery with biological-looking skin/tissues.
- If a cybernetic part is removed and the character wants the biological limb restored, a medical machine/facility is required for that restoration.
- Facilities have their own technology tiers and can only perform procedures supported by their capabilities. Exact facility tiers, service lists, costs, and access requirements remain open.

### Open implementation details

- Exact quality grades and performance calculations for each modification category.
- Which paired-part functions use averaging beyond the confirmed running example.
- Exact maintenance intervals, failure states, repair costs, and required components.
- Exact compatibility rules and component-tier thresholds.
- Exact medical/technical facility tiers and procedures.
- Exact biological restoration process and limitations.
- Whether specific minor modifications require medical, technical, or both kinds of installation service.

## 12. Biological requirements and Pillager Company — confirmed decisions (2027-01-01)

### Android biological maintenance

Android parts use biological-looking skin/tissues connected to mechanical structures. Their biological side must remain alive and properly maintained.

- Android configurations require small amounts of **Nutrition**, **Hydration**, and **Rest** to sustain their biological components.
- These requirements are lower than those of a fully biological human, but they are not zero.
- If the character does not adequately maintain these needs, the biological side can deteriorate.
- The exact consumption rates, deterioration stages, symptoms, and repair/restoration procedures remain open.

### Fully cybernetic characters

- A character whose body is entirely cybernetic ordinarily does not need food or water for biological survival.
- They do not need biological sleep for survival.
- They still require appropriate mechanical/technical maintenance and any established non-biological power or component upkeep.
- This ordinary independence from food and water has a deliberate manufacturer exception described below.

### Pillager Company and its cyborg line

**Pillager Company** is a fictional corporate umbrella run by **Mr. Pillager**. He owns and manages hundreds of smaller businesses, creating a one-stop commercial network for most goods and services a person could want.

- Pillager Company provides a very broad range of goods and services, but at a cost.
- Its full commercial presence is concentrated in the **human capital city**, the government's hub on the island.
- The company controls the local economy to the point that people paid by Pillager are generally only able to spend their wages at Pillager-owned shops.
- Currency may sometimes be traded with outsiders who have access to Pillager shops, but this is uncommon because Pillager outlets are scarce elsewhere on the island. This makes the currency's usefulness outside the company's network limited.
- Pillager's business model and economic position embody human greed and corruption within the fiction.

### Pillager cyborg exception

Pillager deliberately removed the usual food-and-water independence from its line of otherwise fully cybernetic cyborgs.

- Unlike ordinary fully cybernetic characters, these Pillager cyborgs still need to consume food and drink.
- This is a deliberate design/manufacturing decision by Mr. Pillager, intended to preserve recurring demand for food and beverages and keep customers dependent on his commercial network.
- It is not a general requirement of cybernetic technology and must not be applied to all cyborgs.

### Open details

- Exact Nutrition, Hydration, and Rest requirements for Android biological tissues.
- Exact deterioration and recovery rules when Android biological needs are neglected.
- Exact reason/implementation of the Pillager cyborg line's retained biological consumption requirements beyond the established deliberate commercial motive.
- The precise wage, currency, shop-access, outsider-trading, and economic-control mechanics.
- The detailed catalogue and geographic reach of Pillager's subsidiaries and services.

