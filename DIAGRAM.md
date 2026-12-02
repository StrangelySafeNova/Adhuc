```mermaid
erDiagram
    Mot }o--|| MotAltMot : Contient
    MotAlt |o--|| MotAltMot : Contient
    Mot {
        int id PK
        string mot
        string def
    }
    MotAlt {
        int id PK
        string mot
    }
    MotAltMot {
        int mot_id PK,FK
        int alt_id PK,FK
    }
```
