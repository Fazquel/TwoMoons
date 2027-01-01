# Combat and Body Damage

**Status:** Confirmed design direction. Individual tuning values, exact injury probabilities, treatment, recovery, and implementation details remain to be designed.

## Combat modes

Two complementary combat modes are planned.

### Normal combat — directional assisted targeting

- The character faces the direction indicated by movement input (WASD / directional keys).
- Attacks are made in the direction the character is facing.
- The system highlights the enemy selected for the attack.
- The attack resolves through RPG calculations rather than guaranteeing a hit. Relevant factors include character skill, distance, weapon characteristics, and other applicable combat factors.
- Hit or miss, critical results, and the body part struck are determined through probability-based calculations.
- In this mode, body-part selection is randomized according to hit-location probabilities.

### Hard aim — direct manual targeting

- The player deliberately aims the weapon forward.
- Movement becomes strafing while aiming.
- Automatic enemy highlighting/target selection is disabled.
- The player chooses the actual target point.
- The body part under the aim point is the intended hit location.
- A shot that is accurately placed should very likely hit the selected location; this mode emphasizes player aim rather than automatic target and hit-location rolls.

Normal combat prioritizes movement and convenience. Hard aim trades that assistance for direct control and precision.

## Body-part simulation

Damage is tracked on individual body parts rather than being represented only by a single health value. The system applies to the player and human NPCs.

The body model includes independently simulated regions such as:

- Head
- Torso
- Upper arms / biceps
- Forearms
- Hands
- Thighs
- Shins
- Feet

The exact anatomical subdivision and final hit-location table remain to be specified.

## Injury types and severity

Individual body parts can suffer a range of injuries, including:

- Cuts and other wounds
- Bruising and blunt trauma
- Injuries severe enough to impair movement or use
- Broken body parts that become unusable
- Complete loss or tearing-off of a body part

Injuries affect what the character can physically do, not just their available health.

### Functional consequences

Examples of established consequences include:

- Losing one hand prevents normal use of weapons that require that hand. Two-handed weapons become extremely difficult to use.
- Losing both hands prevents normal item use.
- A broken or missing leg forces the character to hop.
- With both legs broken or missing, the character must crawl or drag themselves.
- Crippled limbs impair movement; broken limbs can prevent normal use.
- Severe injury to multiple limbs can leave a character incapacitated, potentially leading to blackout, death, or rescue.

## Head injuries and sensory effects

Head injuries can affect consciousness and produce unusual sensory or visual impairments. Possible effects include:

- Color blindness or complete loss of color perception
- Nearsightedness or farsightedness
- Partial or total blindness
- Face blindness, causing NPC faces to become indistinguishable
- Persistent headache effects represented by an irritating visual/screen effect
- Loss of consciousness in sufficiently severe cases

These effects are intended as meaningful gameplay consequences of injury. The examples are an established design direction; exact injury causes, duration, severity, and recovery rules remain open.

## Other damage and conditions

The broader body simulation also accounts for conditions such as bleeding, poisoning, and disease.

- Blunt damage can reduce maximum available health.
- Shots and cuts can cause ongoing bleeding.
- Severe bleeding is time-sensitive.
- Injury and condition effects can compound with physical impairment.

Exact damage formulas, rates, treatment methods, recovery, and NPC-specific behaviour remain to be designed.


## Previously established damage-resolution details

- For contact-based attacks, character-model contact feeds into the RPG combat resolution; contact does not itself guarantee a successful hit.
- Hit/miss, critical-hit, and hit-location outcomes are separate probability checks in assisted combat.
- Blunt damage can reduce maximum available health.
- Shots and cuts can cause bleeding that continues over time; severe bleeding is time-sensitive.
- The wider body-condition simulation includes bleeding, poisoning, and disease.
- Severe damage across multiple or all limbs can incapacitate a character and may lead to blackout, death, or rescue.

## Design intent

Combat should combine readable action with RPG uncertainty in normal directional combat, while hard aiming rewards direct player precision. Body damage should make combat outcomes tangible: an injury can change movement, equipment use, perception, consciousness, and the player's ability to continue fighting.


## Field treatment and consumable medical products

The game includes fictional medical and recreational drugs, including darkly comedic consumable products that can be used during combat or to manage injuries.

A confirmed example is a spray-on wound-sealing foam:

- It is applied as a liquid spray, then rapidly expands or sets into a very hard foam.
- The product effectively cauterizes/seals the wound and stops bleeding.
- It can be used on the stump after a limb has been lost to prevent continued blood loss.
- It does not restore the missing limb; it addresses the immediate wound/bleeding problem.

The product's final name, manufacturer, exact description, balancing, and detailed behaviour are not yet recorded here. The user has an existing catalogue of specific item concepts, names, descriptions, effects, and fictional manufacturers, which should be transcribed from their source material rather than replaced with invented examples.

Treatment options, item classifications, application requirements, duration, and the distinction between emergency field treatment and longer-term medical care remain open for future design.


## Body reconstruction, prosthetics, cybernetics, and android components

Replacing or reconstructing body parts is a major part of Two Moons' identity and character progression. These are not merely emergency accessibility options; body modification is a central theme and a significant avenue for changing the player's capabilities and physical identity.

A player may pursue any of these options after losing a body part, or deliberately remove an existing biological body part to replace it. The options are broadly available through the island's advanced medical and body-modification technology, but availability is constrained by cost. The player decides what they can afford.

### Replacement options and relative cost

The established options form a progression in price and technological sophistication:

- **Medical reconstruction:** A medical facility can print or reconstruct the player's original biological body part using advanced medical machinery. Even this comparatively direct route is expensive.
- **Prosthetics:** The cheapest replacement option. Prosthetic parts provide a functional replacement without the advanced integration or premium presentation of higher-end alternatives.
- **Cybernetics:** More advanced and integrated replacements. They are substantially more expensive than basic prosthetics.
- **Android components:** The luxury option and most expensive tier. Android body parts are designed to preserve a human appearance, concealing their mechanical construction beneath artificial skin.

“Artificial body part” is not currently a separate category. It is a broad descriptive phrase for manufactured replacements; the distinct options are medical reconstruction, prosthetics, cybernetics, and android components.

The exact models, capabilities, compatibility, and mechanical differences within each option remain to be designed.

### Medical costs and payment plans

Reconstruction and replacement are expensive services. Medical providers allow patients to pay over time rather than requiring the full reconstruction or replacement cost upfront.

The player therefore takes on recurring medical payments, such as weekly or monthly installments. Payment amounts vary according to the selected reconstruction or body-modification option. Basic prosthetics are relatively inexpensive, cybernetics cost considerably more, and android components are the premium luxury choice. Biological reconstruction is also expensive.

This makes body modification broadly accessible without making every option equally affordable. The player's financial situation influences which replacements they can realistically choose and maintain.

### Delinquency and debt collection

If the player misses medical installments, the unpaid amount accumulates as outstanding debt. The debt can grow until it reaches a predetermined maximum. Once that threshold is reached, debt collectors begin pursuing the player wherever they are; they are not confined to the medical provider's location or the settlement where the procedure took place.

Debt collectors can become aggressive if provoked. The player may be able to negotiate a reduced settlement through a skill-based interaction: collectors may accept less than the full balance because recovering most of the money is preferable to recovering nothing. The player's relevant skill level influences how much they can haggle the debt down. At low skill, the player is likely to owe and pay most of the original debt, or continue facing frequent interrogations from collectors. Higher skill can improve the negotiation outcome.

The exact skill involved, negotiation formula, minimum settlement, interrogation frequency, collection methods, and escalation rules remain to be designed.

### Body modification, health, and identity

Increasingly synthetic body composition has consequences beyond appearance and equipment statistics. One established example is that the player's maximum health meter can become smaller as more of the body is replaced with android components: less biological body remains to circulate blood.

The user interface and gameplay should subtly reflect this progressive loss of humanity. Body modification can feel powerful and exciting while also raising questions about what is lost as the character becomes increasingly synthetic.

### Consciousness and the nature of the player character

Body modification connects to one of the game's central themes: whether a consciousness remains the same consciousness after extensive synthetic replacement, or whether it becomes an algorithm reproducing something that resembles the original person.

This question is reinforced by the player's own origin: the character is unknowingly a 3D-printed copy of themselves on Earth, not the original person who made the journey. Their identity and continuity are already uncertain before any voluntary body modification begins. Missions, narrative, interface details, and mechanics can explore the tension between increased capability and the possible hollowness or loss of humanity that accompanies becoming synthetic.

### Social distrust of cyborgs and androids

Becoming a cyborg or a fully mechanical android carries immediate social consequences. Many people are uncomfortable around, distrustful of, or openly hostile toward people with cybernetic or android bodies. This distrust is rooted in the actions of an established faction that has been infiltrating communities, subverting people, and working to gain control of the region.

A player who becomes a cyborg or android inherits the suspicion and resentment that the faction's past actions have created. NPCs may judge the player by their body and associate them with the faction, regardless of the player's actual loyalties or behaviour. This is a broad social consequence of body modification, not proof that the player belongs to or supports that faction. However, distrust is not universal; reactions vary substantially between communities and individuals.

The faction associated with traditional body modification—including cosmetic and enhancement procedures such as breast augmentation, and more extreme but safely achievable changes to facial shape, tongues, noses, and eye colour—is generally accepting of people who modify their bodies. A player with a good reputation can generally find acceptance there, although some members remain wary because of the wider android threat and its history.

There are also a small number of communities whose purpose is to serve as cultural mixing pots: places where people with different backgrounds and body types can live or gather without being judged for them. Some are isolated, while others are more accessible and integrated into the wider region. These are not simply refuges where the player is tolerated despite being different; they represent a distinct culture in which body modification and social diversity are accepted parts of life. A player who faces prejudice elsewhere may find genuine belonging among these people. The communities provide occasional places to rest and connect without making the player feel that every settlement or available area treats them as an outsider.

The exact number, locations, membership, and degree of openness of these communities remain to be designed. Reactions elsewhere should continue to vary by local culture, history, reputation, and individual attitudes rather than applying a universal response to all NPCs.

### Earning personal trust despite prejudice

The player can overcome much of the distrust directed at cyborgs and androids, but this is earned through personal reputation rather than by changing everyone's broader beliefs about body modification. Completing the peaceful, settlement-based main-story missions has a particularly important effect. These actions resolve local problems and inadvertently improve life for a large portion of each settlement in meaningful ways.

As a result, the majority of people in settlements the player helps can come to trust the player as an individual, even if they continue to distrust androids, cyborgs, or the faction associated with them in general. The player becomes an exception to their prejudice: they may still hold negative views about that category of people, but they know and trust this particular person because of what the player has done for them.

The peaceful settlement missions act as decisive trust triggers for the NPCs affected by each settlement's resolution: an NPC either comes to trust the player because of the meaningful improvements the player brought about, or does not. The majority will consider the player's actions noble enough to make an exception to their distrust. This personal trust is important for securing the cooperation of the majority of NPCs required to complete the main story.

Some NPCs will never come around to the player, but these individuals are not essential mission gatekeepers and do not block main-story completion. Instead, they can be involved in alternate approaches, optional routes, or other situational opportunities. Their willingness to interact may depend on the player's body type, identity, reputation, or chosen methods. Different NPCs can therefore become useful allies for different kinds of players and different approaches to a situation. They are interchangeable sources of alternate opportunities, not mandatory allies that every player must win over.

This section records the confirmed thematic direction. Specific replacement models, body-part compatibility, mechanical effects, health calculations, payment amounts, and progression details are not yet specified here.


## Sleep deprivation and synthetic-body needs

Sleep deprivation is intended to have graduated gameplay effects based on the amount of time the character has remained awake. The design is informed by research into the stages and effects of prolonged human sleep deprivation, with effects extending to approximately 128 hours awake. The specific stage thresholds, symptoms, severity, and recovery rules have not yet been transcribed or finalized; they should follow the user's research rather than being invented as generic penalties.

Body modification can change or remove ordinary biological requirements, but this does not necessarily make the character independent of external supplies.

### Cybernetic food dependency

Some cybernetic systems can eliminate the need to eat ordinary food. However, the most publicly available cybernetics are manufactured by a dominant corporation whose CEO has arranged a deliberately exploitative dependency:

- The corporation's relevant cybernetic systems require a special, indigestible ingredient for energy.
- Humans cannot process this ingredient through ordinary digestion.
- The corporation's android skin/system can filter the ingredient out of normal human food and use it as sustenance/energy.
- This makes the corporation's food products the required charging source for users of these cybernetics.
- The corporation sells its cybernetics at a loss, deliberately using the low hardware price to get people to convert. It expects to recover the subsidy and make substantial profit through recurring food sales to converted customers.
- Competing cybernetic manufacturers do not impose this food restriction. Their systems are independent of the corporation's proprietary food supply, but their cybernetics are substantially more expensive.
- Purchasing the dominant corporation's widely available cybernetic components therefore creates an ongoing dependency on its food supply, effectively binding customers to its products.
- The corporation could theoretically exploit this dependency by restricting food availability or manipulating prices. This is a looming vulnerability and part of what makes the arrangement frightening, but it is not currently planned as an active plotline or gameplay system.

The exact ingredient, food products, corporate identity, CEO, pricing, and which specific product lines share this dependency remain to be specified.

### Breathing and artificial respiration

Synthetic replacement may also remove the need for biological breathing, depending on which body systems are replaced. Replacing the head or the torso/lung system are possibilities under consideration. An artificial system might generate breathable air or store compressed air and supply it over time. This is an exploratory concept, not yet a finalized rule; the body components required, air source, storage capacity, and operating limits remain open.


## Complete android conversion and remote bodies

Complete android conversion is a distinct state beyond replacing individual limbs or organs with cybernetics. The player's body becomes entirely mechanical and no longer has biological needs. The player's brain is preserved remotely in a storage container and controls the mechanical body.

### Conversion consequences

- Complete conversion eliminates biological needs.
- The player suffers a reduction to Charisma through a “No Humanity” effect, reflecting the social and personal consequences of becoming fully mechanical.
- Conventional medical facilities cannot treat the fully converted player.
- The player's retained DNA makes reversal possible through cloning.

### Multiple bodies and remote switching

The player can own multiple android bodies and leave them at different places in the world, including owned houses. The player can remotely switch control to another body without travelling to it.

When control switches, the previously controlled body shuts down in its current location. It remains physically present in the world, inactive and vulnerable. Secure locations such as the player's own houses are therefore preferable places to leave inactive bodies.

### Inactive-body monitoring and alerts

Inactive bodies independently monitor their surroundings and can send the player warnings about:
- Intrusion or approaching threats
- Attempts to steal the body
- Vandalism
- Unauthorized movement or transport of the body

This monitoring does not give the player remote access to the body's vision or sensors. Player control and vision are paired: to see through a body's sensors, the player must switch control to that body. Inactive bodies can detect and report threats, but cannot physically defend themselves.

### Theft, black-market handling, and recovery window

Inactive bodies can be stolen, vandalized, or dismantled for scrap. Criminals may sell stolen bodies to black-market operators. A thief generally cannot operate a stolen body without access to the brain-storage and remote-control infrastructure.

If the player reconnects to an inactive body before it is decommissioned, control can return almost immediately, potentially allowing the player to escape the theft or attempted dismantling.

The remote brain remains safe even if a body is lost. A replacement body can be produced using available materials or a spare body. If the player cannot immediately provide a replacement, a time-skip can serve as the recovery penalty.

If an inactive body is left unprotected and criminals steal it, the body must remain a persistent, recoverable object in the world rather than being automatically scrapped or deleted off-screen. The player can track down the thief or thieves and reclaim the stolen body, if they choose. The game should provide enough clues or prompts to communicate that recovery is possible, while preserving the satisfaction of discovering and retrieving the body in the world rather than simply presenting an automatic recovery quest. This is a significant loss to prevent: even the cheapest artificial body represents a substantial investment.

If the player fails to recover the stolen body and it is eventually irretrievably destroyed or scrapped, the body and all inventory it carried are lost. The remotely preserved mind is the only thing retained, and the player must obtain or produce another body before physically resuming play. Thieves may keep the body, attempt to sell it, or transport it to a black-market dismantling operation; these are all valid possible theft outcomes. However, the game must never force the player into a scenario where the body is irretrievably scrapped before the player has had a meaningful opportunity to discover what happened and attempt recovery. The body must remain recoverable long enough for the player to act on the clues provided. Permanent loss can occur only after that recovery opportunity has been presented and the player has failed or chosen not to pursue it. ### Tracking and timed recovery mission

The player's mind remains technically connected to the stolen body even when the thieves have prevented the player from activating or controlling it. That connection can continue transmitting GPS coordinates or an equivalent tracking signal. Once the theft is detected, the player receives a mission with a map blip that tracks the stolen body's location. The tracking information also helps reveal how the body was stolen and what the thieves are currently doing with it—for example, whether they are hiding it, transporting it, trying to sell it, or taking it toward a black-market operation.

The theft creates a timed recovery mission. Its countdown represents the time remaining before the thieves modify or otherwise alter the body enough to break the connection or tracking capability, making the body impossible to locate through this method. The timer should be generous: the player must have time to finish what they are doing and decide when to pursue the recovery, rather than being forced to abandon all other activities immediately. The mission and countdown clearly communicate that the body is still traceable and recoverable, and what the approaching deadline means.

The exact length of the timer, tracking technology, signal limitations, and the specific modifications that sever the connection remain to be designed. The central rule is that the player gets a substantial, clearly communicated opportunity to follow the signal and recover the body before it can become permanently lost.

### Recovering the stolen body

When the player reaches the stolen body, recovery should support multiple approaches. The player can attempt to steal it back quietly, avoiding or bypassing whoever currently has it, or directly confront the thieves or new owners and take it back by force. The encounter should allow the player to choose an approach rather than forcing every recovery into combat.

Rare, special recovery encounters can introduce unusual complications. One example is a group that hacks into the stolen android body and turns it against its original owner. The player must then fight their own body to reclaim it. This is an occasional set-piece encounter, not the standard outcome of every theft. Other distinctive recovery scenarios may be designed later.

### Condition of a recovered body

The condition and contents of a recovered body depend on what happened while it was stolen:

- **Damage:** If the body has been damaged, the player must repair it or arrange for a technician to do the repairs.
- **Removed equipment:** If thieves strip equipment from the body, the player must recover that equipment or replace it. Removed equipment should be left somewhere in the surrounding area, giving the player a fair opportunity to find and reclaim it rather than having it disappear without recourse.
- **Modifications:** Thieves or new owners may modify the body. In some cases, the player will recover it with a different component installed. These changes should generally be designed as interesting, potentially beneficial additions or upgrades rather than arbitrary punishments. The player may end up with a new part they would not otherwise have acquired.

The exact repair costs, equipment-search clues, and possible modifications remain to be designed.


## Skills and installed physical enhancements

Physical capability is intended to come from both developed character skills and installed body modifications. Strength is one example of a physical skill or capability the player can improve through substantial practice and use; its exact place in the overall skill/attribute structure remains to be defined.

Cybernetic and android components can provide an immediate increase in physical capability without requiring the player to level the corresponding skill. However, synthetic hardware does not naturally grow or develop through exercise. Its performance is therefore effectively fixed at the level of the installed component: it may initially outperform the player's current trained ability, while continued skill development can eventually surpass that component's capabilities.

This makes body modification an alternative progression route rather than an automatic shortcut to the ultimate possible capability. A sufficiently advanced, potentially endgame component could still exceed even an endgame level of naturally developed skill. The relative ceilings depend on the component tier and remain to be balanced.

The same general interaction can apply to enhancements beyond strength. Cybernetic or android eyes, arms, legs, and other components can alter perception, movement, physical interaction, combat performance, and other gameplay capabilities. These changes can also affect how NPCs respond to the player: modifications may influence conversation and social judgement as well as what the player can do in combat and ordinary gameplay.

The precise skill list, progression rates, enhancement statistics, capability ceilings, and NPC response rules remain to be designed.