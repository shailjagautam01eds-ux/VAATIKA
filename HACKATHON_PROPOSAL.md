# VAATIKA
## Vernacular AI for Animal Traditional Intelligence & Knowledge Archives

### ZSI National Hackathon on Biodiversity Conservation
### Theme: Traditional Knowledge for Biodiversity Conservation | Region: Bihar

---

## ONE-LINE PITCH

**A multi-modal AI platform that listens to communities, sees wildlife, hears nature, and reads rivers — fusing oral tradition, computer vision, and bioacoustics to revive Bihar's vanishing animal and water-based traditional knowledge into actionable conservation policy.**

---

## THE 3-WAY KNOWLEDGE FUSION (Our Winning Edge)

```
       HUMAN VOICE              ANIMAL SOUND              VISUAL SIGN
   (Community narratives)     (Bioacoustic data)      (Species sightings)
            │                       │                        │
            └───────────────────────┼────────────────────────┘
                                    ▼
                    ┌───────────────────────────────┐
                    │   VAATIKA KNOWLEDGE GRAPH      │
                    │   (Cross-validated TEK)        │
                    └───────────────┬───────────────┘
                                    ▼
              ┌─────────────────────┴─────────────────────┐
              ▼                                           ▼
       BioMap Bihar (GIS)                       NitiSutra (Policy)
```

**No other team will combine all three modalities + traditional water wisdom into one validated stream. This is our moat.**

---

## THE PROBLEM

1. **Ethnozoological blackout** — Bihar's tribal animal knowledge has near-zero digital documentation
2. **Bioacoustic silence** — Bihar has no automated wildlife sound monitoring; species declines go undetected
3. **Water wisdom erosion** — Mallah, Nishad, Sahni fishing communities' centuries of river knowledge is dying with elders
4. **Validation crisis** — Even when TEK is recorded, there's no system to scientifically cross-check claims
5. **Policy disconnect** — PBRs (People's Biodiversity Registers) under BD Act 2002 are static text files, not living intelligence

---

## VAATIKA — FIVE INTEGRATED MODULES

### 1. VoiceBio — Vernacular Oral Knowledge Engine
*The Voice Layer*

| Capability | Tech |
|---|---|
| Multilingual ASR (Santhali, Bhojpuri, Maithili, Angika, Magahi) | Fine-tuned Whisper + IndicNLP |
| Knowledge triple extraction `[Species → Behavior → Context]` | spaCy NER + LLM extraction |
| Elder testimony archive with consent provenance | Encrypted audio store + blockchain hash |
| Automatic translation to English/Hindi for researchers | IndicTrans2 |

**Example**: Tharu elder narrates in Bhojpuri → "When *Susu* (dolphin) starts swimming upstream after Holi, hilsa season is near" → System extracts: `[Platanista_gangetica → Upstream_Migration → Spring_Season]` linked to `[Tenualosa_ilisha → Spawning_Indicator]`

---

### 2. FaunaLens — Visual Species Recognition
*The Eye Layer*

| Capability | Tech |
|---|---|
| Real-time species ID from photos/videos | YOLOv8 + iNaturalist + custom Bihar dataset |
| Vernacular name → scientific name resolver | CLIP-based zero-shot matching |
| Camera trap automation | EfficientNet + MegaDetector |
| Aquatic species ID (fish, turtles, gharial, dolphin surface) | Custom-trained CNN on river fauna |
| Cross-reference against ZSI taxonomy + IUCN Red List | RAG pipeline |

**Demo wow-factor**: Community member photographs an unknown fish → system identifies it, cross-references with elder's vernacular name, validates against ZSI freshwater fish records.

---

### 3. EkoShruti — Bioacoustic Intelligence
*The Ear Layer (NEW — Major Differentiator)*

**The first systematic bioacoustic monitoring system for Bihar's biodiversity.**

| Capability | Tech |
|---|---|
| Passive Acoustic Monitoring (PAM) | Low-cost AudioMoth devices + Raspberry Pi |
| Species call recognition | BirdNET-Lite + custom-trained CNN |
| Gangetic Dolphin echolocation click detection | Time-frequency analysis + clustering |
| Gharial bellow & sloth bear vocalizations | Spectrogram-based classifier |
| Frog/insect chorus as climate bio-indicator | Acoustic complexity index (ACI) |
| Anti-poaching: gunshot/chainsaw detection | YAMNet + edge inference |
| Soundscape ecology metrics | Bioacoustic indices (NDSI, BI, ADI) |

#### Why Bioacoustics is a Game-Changer:
- **Detects species you can't see** (dolphins under water, nocturnal birds, frogs)
- **Operates 24/7** — humans can't
- **Climate proxy** — frog chorus shifts indicate ecosystem health
- **Anti-poaching** — instant alerts on gunshots/chainsaws
- **TEK validation** — when elder says "this bird sings before rain," we have continuous recording to verify

#### Bihar-Specific Acoustic Targets:
| Species | Acoustic Signature | Conservation Value |
|---|---|---|
| Gangetic Dolphin | 2-15 kHz echolocation clicks | Population monitoring in Vikramshila |
| Gharial | Low-freq territorial bellows | Detect nesting in Gandak |
| Sloth Bear | Distinct grunts/snorts | Valmiki conflict prediction |
| Hill Myna | Complex vocal mimicry | Tracking decline in Kaimur |
| Sarus Crane | Trumpet calls | Wetland health indicator |
| Migratory ducks | Species-specific calls | Kanwar Lake census automation |
| Indian Bullfrog | Chorus intensity | Monsoon onset + habitat quality |

---

### 4. JalGyaan — River & Water Wisdom Engine
*The Water Layer (NEW — Bihar's Cultural Heart)*

**Bihar IS its rivers. The Ganga, Kosi, Gandak, Bagmati, Ghaghara, Sone — and the people who read them.**

| Capability | Tech |
|---|---|
| Traditional fish calendar capture (spawning, migration timing) | Temporal knowledge graph |
| Hydrological folk knowledge → flood prediction validation | TEK + IMD + satellite cross-check |
| Sacred river-species tradition mapping (dolphin worship, turtle taboos) | Cultural knowledge ontology |
| Traditional fishing gear documentation (jaal, koni, suiya, dhadia) | Tagged image database |
| Wetland community management practices | Participatory mapping |
| Mallah/Nishad/Sahni boat-builder ecological knowledge | Audio + AR documentation |

#### JalGyaan Knowledge Domains:

**1. Hilsa & Mahaseer Migration Wisdom**
- Mallah communities know hilsa spawning runs in Ganga before fisheries dept
- Document → cross-validate → inform fishing ban timing

**2. Gangetic Dolphin Cultural Conservation**
- Many fishing communities consider *Susu* (dolphin) sacred
- Document existing conservation taboos → strengthen protection

**3. Kosi Flood Folk Forecasting**
- "Sorrow of Bihar" — local elders predict flood timing from animal behavior
- Buffalo restlessness, ant migrations, bird calls → validate against IMD data

**4. Kanwar Lake (Kabar Taal) Wetland Wisdom**
- Asia's largest freshwater oxbow lake; Ramsar site
- Local communities track 165+ migratory bird species
- Traditional water level management techniques

**5. Sacred Fish Ponds & Turtle Taboos**
- Religious traditions that protect freshwater turtles in temple ponds
- Map these → integrate into formal conservation

**6. Traditional Fish Aggregating Devices**
- Bamboo + branch structures (locally called *jhuri*) attract fish
- Document as low-cost biodiversity-friendly fisheries tech

---

### 5. BioMap Bihar + NitiSutra — GIS & Policy Output
*The Action Layer*

| Capability | Output |
|---|---|
| Multi-layer GIS (TEK + acoustic detections + sightings + threats) | Interactive map |
| Auto-generated PBR entries | BD Act 2002 compliant |
| Conservation priority scoring (TEK + science weighted) | Ranked species/area list |
| ABS (Access & Benefit Sharing) tracker | Nagoya Protocol compliance |
| Policy brief generator | LLM + template-based |
| Real-time alerts | Threat detection notifications |

---

## TECHNICAL ARCHITECTURE

```
┌──────────────────────────────────────────────────────────────────────┐
│                       INPUT INTERFACES                                 │
├──────────────────────────────────────────────────────────────────────┤
│  Mobile App      │  Web Portal     │  AudioMoth      │  Camera Trap  │
│  (Community)     │  (Researcher)   │  (Sensor)       │  (Sensor)     │
└────────┬─────────┴────────┬────────┴────────┬────────┴───────┬──────┘
         │                  │                  │                 │
┌────────▼──────────────────▼──────────────────▼─────────────────▼─────┐
│                      API GATEWAY (FastAPI)                            │
└────────┬──────────────┬──────────────┬──────────────┬───────────────┘
         │              │              │              │
   ┌─────▼────┐   ┌────▼─────┐  ┌────▼──────┐  ┌───▼──────┐
   │ VoiceBio │   │ FaunaLens│  │ EkoShruti │  │ JalGyaan │
   │  Engine  │   │  Engine  │  │  Engine   │  │  Engine  │
   ├──────────┤   ├──────────┤  ├───────────┤  ├──────────┤
   │ Whisper  │   │ YOLOv8   │  │ BirdNET   │  │ Temporal │
   │ IndicNLP │   │ CLIP     │  │ Custom CNN│  │ KG       │
   │ spaCy NER│   │ MegaDet. │  │ Soundscape│  │ Folk-Sci │
   │ LLM      │   │ RAG      │  │ Indices   │  │ Bridge   │
   └─────┬────┘   └────┬─────┘  └────┬──────┘  └───┬──────┘
         │             │             │              │
   ┌─────▼─────────────▼─────────────▼──────────────▼──────┐
   │      KNOWLEDGE GRAPH (Neo4j) + Vector DB (Qdrant)      │
   │  Species ↔ Behavior ↔ Sound ↔ Location ↔ Season ↔ TEK  │
   └─────────────────────────┬──────────────────────────────┘
                             │
   ┌─────────────────────────▼──────────────────────────────┐
   │            BioMap Bihar (PostGIS + Leaflet)             │
   │            NitiSutra Policy Engine (LLM + Rules)        │
   └────────────────────────────────────────────────────────┘
```

---

## TECH STACK

| Layer | Technology |
|---|---|
| **ASR/NLP** | Whisper (fine-tuned), IndicNLP, IndicTrans2, spaCy, LangChain |
| **Computer Vision** | YOLOv8, CLIP, MegaDetector, EfficientNet |
| **Bioacoustics** | BirdNET-Lite, librosa, TensorFlow Lite, scipy.signal, AudioMoth firmware |
| **Knowledge Graph** | Neo4j, Qdrant (vector embeddings) |
| **GIS** | PostGIS, GeoServer, Leaflet, Mapbox GL |
| **Backend** | Python/FastAPI, Celery, Redis |
| **Frontend** | React + PWA (offline-first) |
| **Mobile** | React Native / Flutter |
| **Edge AI** | Raspberry Pi 4 + Coral TPU for field deployment |
| **Validation RAG** | LangChain + ZSI/IUCN/GBIF data sources |
| **Storage** | PostgreSQL, MinIO (audio/images), TimescaleDB (acoustic streams) |

---

## BIHAR-SPECIFIC FLAGSHIP USE CASES

### Use Case 1: Gangetic Dolphin Multi-Modal Monitoring (Vikramshila)
- **VoiceBio**: Mallah fishermen narrate dolphin behavior patterns
- **FaunaLens**: Photo-based ID of surfacing dolphins
- **EkoShruti**: Underwater hydrophone array detects echolocation clicks
- **JalGyaan**: Sacred dolphin traditions documented for cultural conservation
- **Output**: Real-time population estimate + behavior atlas + dynamic fishing zone policy

### Use Case 2: Kanwar Lake Wetland Intelligence (Begusarai)
- **VoiceBio**: Local communities' decadal observations of bird arrival shifts
- **FaunaLens**: Drone imagery + community photos for waterbird census
- **EkoShruti**: Automated nocturnal bird call monitoring
- **JalGyaan**: Traditional water-level management practices
- **Output**: Climate-shifted migration calendar + Ramsar site management plan

### Use Case 3: Valmiki Tiger Reserve Acoustic Sentinel
- **VoiceBio**: Tharu human-wildlife conflict knowledge
- **FaunaLens**: Camera trap automation
- **EkoShruti**: Tiger roars + sloth bear + gunshot detection (anti-poaching)
- **JalGyaan**: Gandak river fish migration knowledge
- **Output**: Conflict prediction + anti-poaching alerts + corridor management

### Use Case 4: Kaimur Pangolin Protection Network
- **VoiceBio**: Kharwar tribal pangolin knowledge (burrows, behavior)
- **FaunaLens**: Pangolin scat + burrow image classification
- **EkoShruti**: Acoustic detection of digging + nocturnal activity
- **JalGyaan**: Stream-based water source mapping for habitat
- **Output**: Anti-poaching patrol routing + community guardian program

### Use Case 5: Kosi Flood Folk Forecasting
- **VoiceBio**: Elder narratives on animal behavior pre-flood
- **FaunaLens**: CCTV/camera observation of livestock & wildlife behavior
- **EkoShruti**: Frog chorus intensity + bird call shifts as bio-indicators
- **JalGyaan**: Traditional water reading + IMD validation
- **Output**: Hybrid early-warning system blending science + tradition

---

## WINNING DIFFERENTIATORS — Why VAATIKA Beats Other Entries

| # | Differentiator | Strategic Value |
|---|---|---|
| 1 | **Only multi-modal team** | Voice + Vision + Sound + Water — others will pick one |
| 2 | **Bioacoustic-first in India** | Almost no Indian conservation startup does PAM well |
| 3 | **Water wisdom focus** | Bihar's identity is rivers — judges from Bihar will resonate |
| 4 | **ZSI-aligned by design** | Ethnozoology + faunal documentation = ZSI's core mandate |
| 5 | **Vernacular-first AI** | Not English with translation; built natively for Indian languages |
| 6 | **Legal output (PBR-ready)** | Direct policy adoption pathway under BD Act 2002 |
| 7 | **Edge + cloud hybrid** | Works in low-connectivity tribal zones |
| 8 | **Community sovereignty built-in** | FPIC, ABS, data ownership — addresses biopiracy concerns |
| 9 | **Cross-validation pipeline** | TEK claims get confidence scores against published science |
| 10 | **Scalable to all 28 ZSI centers** | Bihar pilot = template for national rollout |

---

## DATASETS YOU CAN USE (Free, Pre-Built)

| Dataset | For |
|---|---|
| **iNaturalist** | Visual species training |
| **GBIF (Global Biodiversity Information Facility)** | Occurrence cross-reference |
| **Macaulay Library / Xeno-Canto** | Bird call training |
| **BirdNET-Audio** | Pre-trained bird acoustics |
| **eBird India** | Bihar bird occurrence |
| **IUCN Red List API** | Conservation status |
| **ZSI Faunal Database** | Taxonomic authority |
| **AI4Bharat IndicNLP** | Indian language NLP |
| **Common Voice (Mozilla)** | Hindi/Bhojpuri ASR |
| **OpenStreetMap + Bhuvan** | GIS base layers |

---

## HACKATHON MVP SCOPE (Realistic for 111 Hours)

### Must-Build (Demo Critical):
1. ✅ Voice input → Bhojpuri/Hindi → knowledge triple extraction (working pipeline)
2. ✅ Photo → species ID → ZSI taxonomy match (1 use case minimum)
3. ✅ Audio clip → species call detection (BirdNET integration; 5-10 species)
4. ✅ Interactive Bihar GIS map with 20-30 sample TEK entries
5. ✅ One auto-generated PBR-style policy brief
6. ✅ End-to-end demo flow (60-90 sec story for jury)

### Nice-to-Have:
- AudioMoth field deployment simulation
- Mobile PWA for community input
- Multi-language switcher (3 languages working)

### Defer to Phase 2:
- Full edge AI deployment
- Full multi-language ASR (just demo 2)
- Real ABS smart contract layer

---

## BUSINESS / SOCIAL IMPACT MODEL

| Stakeholder | Value Delivered |
|---|---|
| **Tribal Communities** | Knowledge recognition, ABS revenue, policy voice |
| **ZSI / NBA** | Faunal data goldmine, PBR digitization |
| **Bihar State Biodiversity Board** | Statutory compliance, monitoring tool |
| **Forest Department** | Real-time conservation intelligence |
| **Researchers** | Validated TEK + acoustic data corpus |
| **Donors / CSR** | Measurable conservation outcomes |
| **Schools** | Educational module for biodiversity literacy |

---

## ETHICAL FRAMEWORK

- **FPIC (Free, Prior, Informed Consent)** — multi-language consent flow
- **Data Sovereignty** — community can revoke, sacred knowledge flagged
- **ABS Compliance** — Nagoya Protocol benefit sharing built-in
- **Anti-Biopiracy** — defensive publication; patent watch
- **Attribution** — every entry credits specific community/elder
- **Open Source** — code under permissive license; data with community-controlled access

---

## THE NAME

**VAATIKA** (वाटिका) = Sanskrit for "Garden / Sanctuary"
- A protected space where knowledge grows
- Echoes "VAAT" (वात) — voice / oral narrative tradition
- Memorable, culturally rooted, distinctive

---

## DEMO SCRIPT FOR JURY (90 SECONDS)

```
[0-15s]  A Mallah fisherman in Bhagalpur speaks Bhojpuri into the app:
         "Susu jab Holi ke baad upar jaaye lagela, hilsa aave wala hai"

[15-30s] Screen shows: ASR transcription → entity extraction →
         [Gangetic Dolphin → Upstream Migration → Pre-Hilsa Season]

[30-45s] Map zooms to Vikramshila → red pin appears at GPS coords
         → overlay shows hydrophone detection of dolphin clicks (live)

[45-60s] System cross-validates against ZSI dolphin survey data
         → Confidence Score: 0.91 → matches published behavior

[60-75s] Auto-generates PBR entry + policy brief:
         "Recommend hilsa fishing ban from [date] based on
          fused TEK + acoustic + scientific evidence"

[75-90s] Community member receives ABS notification:
         "Your knowledge contribution registered. Credit: Ramji Sahni,
          Bhagalpur Mallah Samiti."
```

---

## TEAM POSITIONING (Tell the Jury)

> *"Other teams will build apps. We're building the digital nervous system that lets Bihar's rivers, forests, and ancestors speak to scientists — at scale, in their own languages, with the rigor science needs and the dignity communities deserve. Voice. Vision. Sound. Water. One platform. One mission."*

---

*Prepared for ZSI National Hackathon on Biodiversity Conservation*
*Region Focus: Bihar — Rivers, Reserves, and Resilient Communities*
