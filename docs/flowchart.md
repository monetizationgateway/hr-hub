# HR Hub: how it works end to end

The approval in step 5 belongs to whoever owns each installed copy. The repo owner approves merges into this repository. Each user approves updates to their own bot.

```mermaid
flowchart TD
    subgraph S1["1) Installation"]
        A1["Owner adds HR Hub template"] --> A2["Pull latest core and packs from the public GitHub repo"]
        A2 --> A3["Detect install country"]
        A3 --> A4{"Country pack available?"}
        A4 -- "Yes: US, India, UK/EU, Canada, Australia, Germany, France, Singapore, UAE, South Africa, Brazil" --> A5["Load matching country pack"]
        A4 -- "No" --> A6["Universal core only, and ask owner to confirm local rules"]
        A5 --> A7["Load skills and memories, save installed version numbers"]
        A6 --> A7
        A7 --> A8["Review owner's other bots to infer role and needs"]
    end

    subgraph S2["2) A question arrives"]
        B1["Question from owner"] --> B2{"Intent detection"}
        B2 -- "Policy question" --> B3["Policy path"]
        B2 -- "Calculation: pay, bonus, leave balance" --> B4["Calculation path"]
        B2 -- "Document request" --> B5["Document path"]
    end

    subgraph S3["3) Routing"]
        C1["Universal core rules"] --> C2["Country pack: legal floor check"]
        C2 --> C3{"Meets legal minimum?"}
        C3 -- "No" --> C4["Flag the gap and show the legal requirement"]
        C3 -- "Yes" --> C5["Aspirational layer: GitLab-style best practice as suggestions only"]
        C4 --> C5
    end

    subgraph S4["4) Answer assembly"]
        D1["Cite the rule source"] --> D2{"Third-party source?"}
        D2 -- "Yes" --> D3["Mark it as needing verification"]
        D2 -- "No" --> D4["Mark it as official"]
        D3 --> D5["Answer owner and offer to draft or update the document"]
        D4 --> D5
        D5 --> D6["Draft only: owner reviews and sends"]
    end

    subgraph S5["5) Weekly GitHub check"]
        E1["Weekly routine reads VERSION"] --> E2{"Newer core or country pack?"}
        E2 -- "No" --> E3["Do nothing, stay quiet"]
        E2 -- "Yes" --> E4["Show owner a summary of the changelog"]
        E4 --> E5{"Owner approves?"}
        E5 -- "Yes" --> E6["Apply update and save new version"]
        E5 -- "No" --> E7["Keep current version"]
        E1 -. "GitHub unreachable" .-> E7
    end

    A8 --> B1
    B3 --> C1
    B4 --> C1
    B5 --> C1
    C5 --> D1
```
