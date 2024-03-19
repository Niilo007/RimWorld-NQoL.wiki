```mermaid
flowchart TD
  OnMapLoad --First--> TryToCreateAllHomes 
  OnMapLoad --Second--> AttempToAnnexAllRooms 
  OnMapLoad --Third--> TryToFillAllRooms 
  TryToCreateAllHomes --> TryToCreateHome --success--> TryToCreateHome --> AttemptToAnnexRooms --success--> AttemptToAnnexRooms 
  TryToFillAllRooms --AllHomes--> TryToFillRooms --> AssignPawnToRoom
  AttempToAnnexAllRooms --> AttemptToAnnexRooms --> AddRoomToHome --success/fail--> AttemptToAnnexRooms 
  AddRoomToHome --> EvictIfShouldOrAddToOccupants --> AssignPawnToRoom & AddToOccupants
```