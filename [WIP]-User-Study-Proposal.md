

```mermaid
flowchart TD
Start([Invite participant]) --> Consent["Read consent + settings screenshot"]
Consent --> CompCheck{"Comprehension quiz passed?"}
CompCheck -- No --> Clarify["Show clarifying info + examples"] --> CompCheck
CompCheck -- Yes --> PreSurvey["Pre-survey: demographics, privacy attitudes, baseline prediction"]
PreSurvey --> Rand{"Randomize condition"}
Rand -- Coarse --> CondA["Condition A: Coarse visuals"]
Rand -- Fine --> CondB["Condition B: Fine-grained visuals"]
Rand -- Aggregate --> CondC["Condition C: Aggregate-only / Hypothetical"]


PreSurvey --> Predict["Prediction Qs on amount/type/frequency of data sent"]
Predict --> AgreeCollect{"Agree to local VPN collection for 1 week?"}


AgreeCollect -- Yes --> LocalCollect["Local VPN runs on-device; researcher gets only survey responses"]
LocalCollect --> MidCheck["Mid-week check-in: opt-out? distress? logs"]
MidCheck -- Opt-out --> OptOutProc["Stop collection + offer deletion + debrief"] --> Debrief
MidCheck -- Continue --> EndCollect["Finish week"]


AgreeCollect -- No --> HypoArm["Offer hypothetical/simulated dataset or sample visualizations"]


EndCollect --> Visualize["Show visualizations & inferred attributes"]
HypoArm --> Visualize


Visualize --> PostSurvey["Post-visualization survey: surprise, consent change, emotional response"]
PostSurvey --> Distress{"Expresses high distress or requests deletion?"}
Distress -- Yes --> Support["Offer immediate deletion, opt-out resources, and research team contact"] --> Debrief
Distress -- No --> Debrief["Debrief: GDPR rights, contact, compensation"]


Debrief --> End([Finish study])


%% Additional branching specifics
Visualize --> ShowTypes{"Which inferred types to reveal?"}
ShowTypes -- HomeWork --> VisualizeHome["Show home/work anchors + confidence"]
ShowTypes -- Commute --> VisualizeCommute["Show commute routes & inferred transport mode"]
ShowTypes -- POI --> VisualizePOI["Highlight frequent POIs & categories"]
VisualizeHome --> PostSurvey
VisualizeCommute --> PostSurvey
VisualizePOI --> PostSurvey


%% Randomized presentation detail
CondA --> Visualize
CondB --> Visualize
CondC --> Visualize


%% Comprehension retake counter (logging)
Clarify --> CompCheck
```