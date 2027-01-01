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


## Prosthetic, cybernetic, artificial, and android body parts

Replacing lost or damaged body parts with prosthetic, artificial, cybernetic, and android components is a major part of Two Moons' identity and character progression. These are not merely emergency accessibility options; body modification is a central theme and a significant avenue for changing the player's capabilities and physical identity.

The player can replace missing limbs and other body parts with different forms of synthetic components. The precise categories, upgrade paths, functionality, trade-offs, and acquisition methods remain to be documented from the broader design discussions and the user's existing source material.

### Body modification, health, and identity

Increasingly synthetic body composition has consequences beyond appearance and equipment statistics. One established example is that the player's maximum health meter can become smaller as more of the body is replaced with android components: less biological body remains to circulate blood.

The user interface and gameplay should subtly reflect this progressive loss of humanity. Body modification can feel powerful and exciting while also raising questions about what is lost as the character becomes increasingly synthetic.

### Consciousness and the nature of the player character

Body modification connects to one of the game's central themes: whether a consciousness remains the same consciousness after extensive synthetic replacement, or whether it becomes an algorithm reproducing something that resembles the original person.

This question is reinforced by the player's own origin: the character is unknowingly a 3D-printed copy of themselves on Earth, not the original person who made the journey. Their identity and continuity are already uncertain before any voluntary body modification begins. Missions, narrative, interface details, and mechanics can explore the tension between increased capability and the possible hollowness or loss of humanity that accompanies becoming synthetic.

This section records the confirmed thematic direction. Specific prosthetic models, body-part compatibility, mechanical effects, health calculations, and progression details are not yet specified here.
