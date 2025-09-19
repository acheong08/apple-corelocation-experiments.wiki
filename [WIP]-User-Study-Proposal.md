## App flow overview

```mermaid
flowchart TD
Start([Invite participant]) --> Consent["Read consent + settings screenshot"]
Consent --> CompCheck{"Comprehension quiz passed?"}
CompCheck -- No --> Clarify["Show clarifying info + examples"] --> CompCheck
CompCheck -- Yes --> PreSurvey["Pre-survey: demographics, privacy attitudes, baseline prediction"]
PreSurvey --> Rand{"Randomize condition"}
Rand -- Coarse --> CondA["Condition A: Text descriptions only"]
Rand -- Fine --> CondB["Condition B: Fine-grained visuals"]
Rand -- Aggregate --> CondC["Condition C: Aggregate-only / Hypothetical visuals"]


PreSurvey --> Predict["Prediction Qs on amount/type/frequency of data sent"]
Predict --> AgreeCollect{"Agree to local VPN collection for 1 week?"}


AgreeCollect -- Yes --> LocalCollect["Local VPN runs on-device; researcher gets only survey responses"]
LocalCollect --> MidCheck["Mid-week check-in: opt-out? distress? logs"]
MidCheck -- Opt-out --> OptOutProc["Stop collection + offer deletion + debrief"] --> Debrief
MidCheck -- Continue --> EndCollect["Finish week"]


AgreeCollect -- No --> End


EndCollect --> Visualize["Show visualizations & inferred attributes"]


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

## Collected PII

- Email for communication
- Demographics for ensuring dataset diversity

## Checklist of risks to be addressed in ethics applications:
- How could data subjects be identified by the researchers or others?
    - Survey responses will be tagged with a randomly generated identifier and aggregated such that it is not tied to an individual.
    - Identification would require matching responses with public posts on the topic
- What is the basis for direct or presumed consent?
    - Comprehension quiz to test for understanding of data disclosed and privacy (direct consent)
- Has the dataset been acquired from previous research or elsewhere?
    - No
- How sensitive is the data being collected, and what impact could it have on the data subjects if its security was compromised?
    - While location traces and points of interests may be highly sensitive, they are stored on device and are not at any point accessible to anyone other than the user.
    - Survey responses are not sensitive outside non-existent regimes where a preference for privacy is an admission of guilt.
- Will consent be requested for publication or reuse of the data?
    - No
- Will the research comply with (local) regulatory constraints beyond UK legislation? 
    - GDPR: Users can send their UUID linked to the data for deletion within 30 days.