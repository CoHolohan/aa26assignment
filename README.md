# aa26assignment

## Name
**Mochi**

## Concept
Mochi is a small, curious blob-like creature with large round eyes that follows the player around and interacts with objects in the environment. The creature behaves autonomously based on simple needs such as curiosity, hunger, and safety. Through emotional sounds, eye movement, and reactive behaviours, Mochi attempts to convince the player that it is alive and has its own personality.

## Personality
- Curious and playful  
- Friendly toward the player  
- Easily startled by sudden movement or loud events  

Mochi communicates emotions through body movement, sounds, and eye expressions.

## Behaviours
The lifeform will perform several autonomous behaviours:

- **Idle** – looks around and makes small movements  
- **Explore** – wanders toward interesting objects in the environment  
- **Follow Player** – approaches the player when they move away  
- **Eat** – interacts with food objects when hungry  
- **Hide** – retreats if it detects danger  

These behaviours will allow the creature to appear independent and responsive to its surroundings.

## AI Architecture
The creature’s behaviour will be controlled using a **Finite State Machine (FSM)**.

Example states:
- Idle  
- Explore  
- Follow Player  
- Eat  
- Hide  

Transitions between states will depend on environmental conditions and internal needs.

## Interaction with Player
The creature will react to the player in several ways:

- Looks at the player using head/eye tracking  
- Makes happy sounds when the player approaches  
- Follows the player when curious or lonely  
- Shows fear and hides if startled  

These interactions aim to create the illusion that the creature has thoughts and emotions.

## Techniques Used
The project will include several AI and animation techniques:

- Finite State Machine (FSM) for behaviour control  
- Steering behaviours for movement  
- Procedural animations for idle motion and reactions  
- Simple emotional feedback through sound and animation  
