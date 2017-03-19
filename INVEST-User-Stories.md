1) As a Developer (or technical manager), I want concise and well organized code so that I can perform maintenance and updates without having to disentangle poorly organized structures and spaghetti code.
* Conversation: We've been pretty meticulous in maintaining code structure, so we might not actually need to perform heavy refactoring or organization. One of this sprint's assignments is to generate our last formal UML Class Diagram as well, so we should have things organized and done.
* Confirmation: All team members will perform code analysis while going through commits/accepting pull requests. Hard to have a solid benchmark for code refactoring, but when we reach a consensus we can consider it complete.


2) As a Developer, I want the game code to have 90% test coverage or greater so that I can be sure of the previous code's reliability and debug the code base more efficiently.
* Conversation: All team members will ensure that code has 90% test coverage before committing and pushing changes (team members should cover their own lines, essentially).
* Confirmation: Test coverage in IntelliJ IDEA should always have 90% between pushes. Final push should display 90%+ test coverage when checked with IDEA.


3) As a player, I want to be able to choose either an AI 'easy' or 'hard' difficulty, so that I can tailor the game to my own preferences and skill level.
* Conversation: We'll need a flag of some kind, probably within the BattleShipModel class. This will also need to be able to be serialized and changed through front end buttons (so we need a slight UI change and maybe a different server call too).
* Confirmation: We can check the JSON to see if the buttons work correctly, and we can check the AI firing and behavior through printing the JSON to the server (in IntelliJ IDEA) as well by checking the list of CPU shots. If the CPU is following the easy behavior, it will pick random spaces to shoot. If it is following the hard behavior, it will follow a pattern to shoot at the ships.


4) As a player, I want the AI to change how it places ships based on whether the difficulty is 'easy' or 'hard', so that the game is more tailored to my preferences and skill level.
* Conversation: Check the flag in the placeShip function - if the flag for hard mode is on, then use the current behavior. If the flag is set for easy, then place the ships in a predefined set of locations.
* Confirmation: Similar to the previous user story, we can print the JSON to IntelliJ idea and check to make sure that the ship placements are either static or randomized.


OPTIONAL:

5) As a player, I want an 'additional turn' feature when I land a shot on an enemy ship, so that I can be rewarded when I land a shot and earn a slight advantage over the AI (or speed up the game).
* Conversation: Check if shot hits, if shot hits then continue inside of a loop. If shot misses, then exit loop and let the CPU take their turn.
* Confirmation: Print outs between shots and on loop exits would make it easy to tell whether or not the continued turn was working correctly. Another option would just be watching whether or not the AI is allowed to take a shot after a player lands a shot.