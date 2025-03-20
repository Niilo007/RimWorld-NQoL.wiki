# Feature Relations

* [Home](.)



```mermaid
flowchart TD
  DSS[Disease Spread System]
  BBD[Better Bio Diversity]
  TLP[Tech Level Progression]  
  NMQBTL[No Mech Quests Below Tech Level]
  LDEIP[Limit Disease Event Initial Pawns]
  EADE[Edit Allowed Disease Events]
  WACM[Wild Animals Can Mate]
  AMaMP[Adaptive Mass And Minification]
  DSoWaD[Disable Stealing Of Walls And Doors]

  WACM --Should also enable --> BBD
  BBD --Uses for culling over population--> DSS
  NMQBTL --Should also enable--> TLP
  DSS --Should also enable--> LDEIP & EADE
  AMaMP --Should also enable-->DSoWaD
```