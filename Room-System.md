```mermaid
flowchart TD
  User((User)) --> TryToCreateHome  & TryToFillRooms & TryToFillAllRooms & DeleteAllHomes & PrintHomes & ValidateAllHomes 
  TryToCreateHome --> IsPartOfAHome & IsValidRoomForAHome & CreateNewRoom & AttemptToAnnexRooms
  AttemptToAnnexRooms --> IsPartOfAHome & IsValidRoomForAHome & NoOverlappingCells & AddRoomToHome & AttemptToAnnexRooms
  DeleteAndRegenerateRooms --> AttemptToAnnexRooms
  AddRoomToHome --> IsPartOfAHome & IsRelatedTo & IsOccupoantOf & AssignPawnToRoom & CreateNewRoom
  CreateNewRoom
  IsPartOfAHome
  NoOverlappingCells --> DeleteAndRegenerateRooms
  DeleteAllHomes
  ValidateAllHomes --> ValidateRooms
  ValidateRooms
  PrintHomes
  IsValidRoomForAHome
  TryToFillRooms --> GetPawnHomeId & AssignPawnToRoom
  TryToFillAllRooms --> TryToFillRooms 
```

```mermaid
flowchart TD
  tba
```