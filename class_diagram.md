---
title: Streamy Video Store
---

classDiagram
    Title "1..0" -- "0..1" Genre: is associated with
    Title "1" *-- "0..*" Season: contains
    Title "1" *-- "0..*" Review: has
    Title "0..*" o-- "1..*" Actor: features
    TV Show --|> Title: implements
    Short --|> Title: implements
    Film --|> Title: implements

    Viewer "0..*" --> "0..*" Title: watches

    Season "1" *-- "1..*" Episode: contains
    Season "1" *-- "0..*" Review: has
    Episode "1" *-- "0..*" Review: has