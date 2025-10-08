```mermaid
graph TD
    subgraph sg1 [Application Layer]
        A["App Component (Root)<br>- Theme Provider<br>- Auth Provider<br>- Router Configuration"]
    end

    subgraph sg2 [Routing Layer]
        direction LR
        B[Public Routes]
        C[Protected Routes]
        D[404 Not Found]
    end

    subgraph sg3 [Page Components]
        direction LR
        E[Login Page]
        F[Dashboard Page]
        G[NoteEditor Page]
    end

    subgraph sg4 [Feature Components]
        direction LR
        H[NotesList Component]
        I[NoteEditor Component]
        J[Search Component]
    end

    subgraph sg5 [UI Components]
        direction LR
        K["Button<br>Input"]
        L["Card<br>Badge"]
        M["Modal<br>Dropdown"]
    end

    subgraph sg6 [Services & Utilities]
        direction LR
        N[LocalStorage Service]
        O[Auth Service]
        P["Utils<br>Helpers"]
    end

    sg1 --> sg2 --> sg3 --> sg4 --> sg5 --> sg6
```