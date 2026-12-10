```mermaid
flowchart TD
    A([Start]) --> B[Create empty queue]
    B --> C[/Display menu/]
    C --> D[/Input choice/]
    D --> E{Choice?}

    E -->|1 Register| F[/Input name, age, temperature, bleeding, breathing/]
    F --> G{Data valid?}

    G -->|No| H[Display invalid data]
    G -->|Yes| I[Calculate urgency score]

    I --> J{Score 8 or more?}
    J -->|Yes| K[Level = Emergency]
    J -->|No| L{Score 4 or more?}

    L -->|Yes| M[Level = Urgent]
    L -->|No| N[Level = Normal]

    K --> O[Insert patient in queue by score]
    M --> O
    N --> O

    O --> P[Display patient registered]

    E -->|2 Call Next| Q{Queue empty?}
    Q -->|Yes| R[Display no patients waiting]
    Q -->|No| S[Remove first patient and display]

    E -->|3 View Queue| T[Display all patients in queue]
    E -->|4 Exit| U([End])

    H --> C
    P --> C
    R --> C
    S --> C
    T --> C
```
 
