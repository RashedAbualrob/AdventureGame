# Requirement Traceability Matrix (RTM)

## Adventure Game Project

| Requirement ID | Requirement Description | Implementation Artifact | Verification Artifact | Status |
| --- | --- | --- | --- | --- |
| AGB-FR-001 | Multiple interconnected rooms | Room.cs, Program.cs | RoomTests | Implemented |
| AGB-FR-002 | Display room descriptions and contents | Program.ShowRoom() | RoomTests, Manual Testing | Implemented |
| AGB-FR-003 | Move through valid exits | Player.TryMove() | PlayerTests | Implemented |
| AGB-FR-004 | Reject invalid movement | Player.TryMove() | PlayerTests | Implemented |
| AGB-FR-005 | Darkness and room visibility | Room.IsLit, HasLight(), ShowRoom() | DarknessStateTests | Implemented |
| AGB-FR-006 | Grue hazard in dark rooms | Program.cs, ICommand Commands | GrueCommandTests | Implemented |
| AGB-FR-007 | Lamp illumination system | Lamp.cs, UseCommand.cs | LampTests | Implemented |
| AGB-FR-008 | Rooms contain collectible items | Room.Items | ItemTests | Implemented |
| AGB-FR-009 | Take items | Player.TryTake() | TakeTests | Implemented |
| AGB-FR-010 | Inventory management | Player.Inventory | TakeTests | Implemented |
| AGB-FR-011 | Drop items | Player.TryDrop() | TakeTests | Implemented |
| AGB-FR-012 | Item interaction through USE command | UseCommand.cs | LampTests, ItemUseTests | Implemented |
| AGB-FR-013 | Specialized item behaviors | Lamp, Potion, Weapon | ItemUseTests | Implemented |
| AGB-FR-014 | Locked doors require keys | Door.cs | DoorTests | Implemented |
| AGB-FR-015 | OPEN object command | OpenCommand.cs | DoorTests | Implemented |
| AGB-FR-016 | Open unlocked objects | Door.TryOpen() | DoorTests | Implemented |
| AGB-FR-017 | Lever interaction enables passage | Lever.cs, InteractCommand.cs | LeverTests | Implemented |
| AGB-FR-018 | Rooms contain Goblins | Room.Goblins, Goblin.cs | GoblinTests | Implemented |
| AGB-FR-019 | Goblin guards an exit | Goblin.cs, Room.FindGuard() | GoblinTests | Implemented |
| AGB-FR-020 | Goblin encounter wounds or defeats player | PlayerHealth.cs, Player.ReceiveGoblinAttack() | GoblinTests | Implemented |
| AGB-FR-021 | Treasure Chest contains Treasure | TreasureChest.cs | TreasureChestTests | Implemented |
| AGB-FR-022 | Treasure released after opening Chest | TreasureChest.TryOpen() | TreasureChestTests | Implemented |
| AGB-FR-023 | Player wins when Treasure is collected | Program.cs victory condition | TreasureChestTests, GrueCommandTests | Implemented |
| AGB-FR-024 | Defeat ends gameplay | Program.cs | GrueCommandTests, GoblinTests | Implemented |
| AGB-FR-025 | Quit ends gameplay | Program.cs | Manual Testing | Implemented |
| AGB-RULE-001 | Items maintain valid locations | Room.cs, Player.cs | ItemTests | Implemented |
| AGB-RULE-002 | Item transfers preserve identity | TryTake(), TryDrop() | TakeTests | Implemented |
| AGB-RULE-003 | Persistent game state | Room, Player, Item, Door, Lever | Automated Tests | Implemented |
| AGB-RULE-004 | Distinct object capabilities | Item hierarchy, Door, Lever, Chest | Automated Tests | Implemented |
| AGB-RULE-005 | Specialized object behaviors | Lamp, Weapon, Potion, TreasureChest | ItemUseTests | Implemented |
| AGB-NFR-001 | Text-based interface | Console Application | Manual Testing | Implemented |
| AGB-NFR-002 | Clear player feedback | Command classes | Automated/Manual Tests | Implemented |
| AGB-NFR-003 | Robust input handling | NormalizeInput(), Validation Logic | InputTests | Implemented |
| AGB-NFR-004 | Repeatable gameplay demonstrations | Automated and Manual Test Scenarios | Test Project | Implemented |
| AGB-NFR-005 | Buildable and testable solution | .NET Solution and Tests | dotnet build / dotnet test | Implemented |
| AGB-NFR-006 | Context-sensitive Grue narration | ICommand implementations | GrueCommandTests | Implemented |

## Repository Evidence

### Source Code
- src/AdventureGame

### Test Project
- tests/AdventureGame.Tests

### Repository Hygiene
- .gitignore
- Incremental lesson commit history
- Branch merge history

### Build Verification

```bash
dotnet restore
dotnet build
dotnet test
dotnet run --project src/AdventureGame
