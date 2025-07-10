# Performance Test Plan

## Single Node Tests
|Scenario|Test Profile| Scenarios Included |Ticket Details| Status | Comments|
|---|---|---|---|---|---|
|Baseline | 3 mins, for Contast 24 vusers | User registration, role assignement, login, create interaction and deletion|     [AT-145](https://dandilion.atlassian.net/browse/AT-145) | Complete | Scaled upto: 1; 100% APIs successful; 100% CPU; 54% Memory |  |
|Baseline + generate citations| 3 mins, for Contast 1 vusers | User registration, role assignement, login, create interaction, generate citations and deletion|     [AT-146](https://dandilion.atlassian.net/browse/AT-146) | Complete |  Task: 1; 100% API Success; CPU: 2%: Memory: 55%|  |
|Previous + generate response| 3 mins, for Contast 1 vusers | User registration, role assignement, login, create interaction, generate citations, generate response and deletion|     [AT-147](https://dandilion.atlassian.net/browse/AT-147) | Complete |  Task: 1; 100% API Success; CPU: 2%: Memory: 55%|  |
|Previous | 5 mins, for Contast 4 vusers | User registration, role assignement, login, create interaction, generate citations, generate response and deletion|     [AT-148](https://dandilion.atlassian.net/browse/AT-148) | Complete |  Task: 1; 100% API Success; CPU: 8%: Memory: 56%|  |
|Previous + reduced DB pool size in code | 3 mins, for Contast 4 vusers | User registration, role assignement, login, create interaction, generate citations, generate response and deletion|     [AT-149](https://dandilion.atlassian.net/browse/AT-149) | Complete | Workers: 4; Task: 1; 100% API Success; 7% CPU; 50% Mem |  |
|Previous + reduced DB pool size in code | 3 mins, for Contast 4 vusers | User registration, role assignement, login, create interaction, generate citations, generate response and deletion|     [AT-150](https://dandilion.atlassian.net/browse/AT-150) | Complete | Workers: 8; Task: 1; 100% API Success; 10% CPU; 95% Mem |  |
|Previous + reduced DB pool size in code | 3 mins, for Contast 8 vusers | User registration, role assignement, login, create interaction, generate citations, generate response and deletion|     [AT-150](https://dandilion.atlassian.net/browse/AT-151) | Complete | Workers: 8; Task: 1; 97.95% API Success; 14% CPU; 47% Mem |  |


***


|Scenario|Test Profile| Scenarios Included |Ticket Details| Status | Comments|
|---|---|---|---|---|---|
|Baseline without LLM interactions | 30 mins, for 50 vusers | User registration, role assignement, login and deletion|     [AT-143](https://dandilion.atlassian.net/browse/AT-143) | Complete | Scaled upto: 4; 100% APIs successful; 60% CPU; 35% Memory |  |
|Previous + Create Interactions | 30 mins, for 50 vusers | User registration, role assignement, login, create interaction and deletion|     [AT-144](https://dandilion.atlassian.net/browse/AT-144) | Complete | Scaled upto: 4; 100% APIs successful; 84% CPU; 45% Memory |  |
