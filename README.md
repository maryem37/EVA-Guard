<div align="center">

# EVA-Guard 🛡️

### Détection et confirmation agentiques des attaques ciblant les nœuds Ethereum

*Observer, détecter, corroborer, confirmer.*

</div>

EVA-Guard est un prototype de cybersécurité complet pour surveiller un nœud Ethereum Geth, détecter les anomalies par Machine Learning et règles heuristiques, formuler une hypothèse d'attaque via un LLM enrichi par RAG (ChromaDB + Groq), corréler les preuves observables sur une fenêtre temporelle multi-source (`±60 s`), appliquer une règle de confirmation déterministe et restituer la décision dans un **dashboard SOC React + FastAPI**.

> **Principe clé : détecter une anomalie ne signifie pas confirmer une attaque.** Le modèle ML et le LLM proposent uniquement une hypothèse ; la confirmation finale (`CONFIRMEE`, `NON_CONFIRMEE`, `INDETERMINEE`) repose sur la corrélation multi-source et une règle explicite traçable.

<div align="center">

https://github.com/user-attachments/assets/9d5325f1-8b14-4ec1-98a8-3a966c0f7bc6

</div>

---

## 📌 Table des matières

| | | |
|---|---|---|
| 1. [Architecture & CrewAI](#-architecture-du-pipeline-global--crewai-design-pattern) | 5. [Explicabilité SHAP & LIME](#-explicabilité-ml--shap--lime) | 9. [Dashboard SOC](#-dashboard-soc-react--fastapi) |
| 2. [Agents spécialisés](#-agents-spécialisés--rôles-crewai) | 6. [Base de connaissances & RAG](#-base-de-connaissances--rag) | 10. [Structure du dépôt](#-structure-réelle-du-dépôt) |
| 3. [Banc expérimental](#-banc-expérimental-datasets--métriques-collectées) | 7. [Traçabilité & LLMOps](#-traçabilité-des-agents--llmops) | 11. [Installation](#-installation-et-démarrage) |
| 4. [Modèles ML](#-modèles-ml--résultats-dévaluation) | 8. [Règles de confirmation](#-règles-de-corrélation-et-de-confirmation) | 12. [Tests](#-tests-automatisés) · 13. [Sécurité & références](#-sécurité-limites--références) |

---

## 🏗️ Architecture du pipeline global & CrewAI Design Pattern

Le pipeline EVA-Guard est conçu selon le **CrewAI Design Pattern** : une équipe séquentielle de 5 agents spécialisés disposant chacun d'un **rôle (Role)**, d'un **objectif précis (Goal)**, d'une **histoire/expertise (Backstory)** et d'outils dédiés (**Tools** : Random Forest, base vectorielle ChromaDB, corrélateur temporel sans fuite, moteur de règles de sécurité KB07, générateur de bulletins KB08).

```mermaid
flowchart TD
    subgraph Data [Surface de Télémétrie Ethereum]
        T1[P2P : 15 métriques débit, peers, sockets]
        T2[Système : 9 métriques CPU, RAM, FDs, loopback]
        T3[RPC : 9 métriques latences, txpool, blocs]
    end

    subgraph CrewAI [Crew EVA-Guard - Pipeline Multi-Agents]
        A1[1. DetectionAgent<br/><b>Rôle :</b> Sentinel Détecteur ML<br/><b>Tool :</b> Random Forest + Heuristique Eclipse]
        A2[2. InterpretationAgent<br/><b>Rôle :</b> Analyste RAG & LLM<br/><b>Tool :</b> ChromaDB 123 chunks + Groq LLM]
        A3[3. CorrelationAgent<br/><b>Rôle :</b> Enquêteur Multi-Sources<br/><b>Tool :</b> Moteur de séries temporelles ±60s]
        A4[4. ConfirmationAgent<br/><b>Rôle :</b> Juge Déterministe<br/><b>Tool :</b> Règles expertes KB07]
        A5[5. ReportingAgent<br/><b>Rôle :</b> Rédacteur Bulletin SOC<br/><b>Tool :</b> Playbook d'atténuation KB08]
    end

    Data -->|Échantillon brut 5s| A1
    A1 -->|Score normal| Norm[NORMAL - Aucune dérive, arrêt immédiat]
    A1 -->|MLAlert anomalie| A2
    A2 -->|Hypothèse & Preuves RAG| A3
    A3 -->|Faisceau de preuves multi-surfaces| A4
    A4 -->|CONFIRMEE / INDETERMINEE / NON_CONFIRMEE| A5
    A5 --> SOC[Dashboard SOC Interactif & Traces OpenTelemetry]
```

### Principes fondamentaux du Crew

1. **Délégation et séparation stricte des privilèges** : Le détecteur ne pose pas de diagnostic verbal ; le LLM n'a **aucun droit de confirmation** d'une attaque (pour prévenir les hallucinations) ; le juge (ConfirmationAgent) est purement déterministe et s'appuie sur des métriques chiffrées.
2. **Isolation temporelle anti-fuite** : Toutes les étiquettes de test (`label`, `attack_name`, `attack_active`) sont élaguées (`LEAKY_KEYS`) avant transmission au pipeline.
3. **Observabilité bout-en-bout** : Chaque intervention d'un agent génère un span OpenTelemetry (`TraceCollector`) pour mesurer les latences d'inférence et tracer le graphe d'exécution en cascade (*waterfall*).

---

## 🤖 Agents spécialisés & Rôles CrewAI

| Agent CrewAI | Rôle & Backstory | Outils & Capacités | Entrée | Sortie |
|---|---|---|---|---|
| **1. DetectionAgent** | **Sentinelle Réseau** : expert en signal numérique, surveille les flux P2P et système pour isoler les dérives statistiques sans biais subjectif. | `ml/detector.py`, modèle `rf_dos_final.joblib`, règle prioritaire `p2p_all_inbound`. | Échantillon de télémétrie brut (33 métriques). | `MLAlert` (`score`, `predicted_attack`, `probabilities`, `features`). |
| **2. InterpretationAgent** | **Analyste Cyber & RAG** : expert en typologie d'attaques Ethereum, formule une hypothèse argumentée en s'appuyant sur la base de connaissances. | `rag/retriever.py`, ChromaDB (123 chunks KB01–09), Groq API (`gpt-oss-120b`) avec repli hors-ligne. | `MLAlert` + baseline normale. | `Interpretation` (`hypothesis`, `confidence`, `sources_used`, `evidence_to_verify`). |
| **3. CorrelationAgent** | **Enquêteur Télémétrique** : forensic investigator, vérifie la persistance et la concomitance sur plusieurs surfaces physiques. | Moteur temporel $\pm 60\,\text{s}$ sur `data/raw/*.csv`, anti-fuite `LEAKY_KEYS`. | Horodatage $t_0$, baseline, hypothèse. | `CorrelationBundle` (`surfaces_drifting`, `families_triggered`, `contradictions`). |
| **4. ConfirmationAgent** | **Magistrat Déterministe** : garant de l'exactitude, valide ou rejette l'alerte sur la base de seuils mathématiques stricts. | Règles logiques KB07 (`RULE_DOS_P2P_MULTISOURCE`, `RULE_ECLIPSE_CORROBORATED`). | `MLAlert` + `CorrelationBundle` + `Interpretation`. | `ConfirmationDecision` (`CONFIRMEE`, `INDETERMINEE`, `NON_CONFIRMEE`). |
| **5. ReportingAgent** | **Régulateur SOC** : synthétise l'incident, calcule la sévérité et prescrit les mesures de remédiation immédiates. | Modèles de bulletins KB08, playbooks de mitigation (pare-feu, maxpeers, drop). | Décision finale + contexte complet des 4 agents. | Bulletin SOC structuré JSON + synthèse textuelle. |

### Fichiers des agents 4 et 5

| Agent | Fichier | Fonctionnement | Sortie |
|---|---|---|---|
| **4. Confirmation** | [agents/confirmation_agent.py](agents/confirmation_agent.py) | Applique une règle fixe et traçable (exige fenêtre `>= 3` mesures, absence de contradiction, corroboration multi-source) | `ConfirmationDecision` (`CONFIRMEE` \| `NON_CONFIRMEE` \| `INDETERMINEE`) |
| **5. Restitution** | [agents/reporting_agent.py](agents/reporting_agent.py) | Génère le rapport lisible, la gravité et les vérifications/actions préventives issues de `KB08` | Rapport complet JSON + synthèse textuelle |

Orchestrateur séquentiel : [agents/pipeline.py](agents/pipeline.py) (`run_pipeline()`).

---

## 🔎 Banc expérimental, datasets & métriques collectées

### Infrastructure (`infra/`, `collect/`, `attacks/`)

- **Client** : Geth `1.13.15` sur réseau privé local à **5 nœuds** (sans Docker ; nœud victime `node2` sur RPC `8546` et métriques `6062`).
- **Fréquence de collecte** : toutes les **5 secondes** (`collect/collect.py`), sous charge applicative générée par `collect/traffic.py`.
- **Jeu brut** : **33 métriques numériques** (+ `timestamp` et `label` expérimental) réparties sur 3 surfaces :

| Surface | Nb | Métriques |
|---|---:|---|
| **P2P** | 15 | `p2p_n_peers`, `p2p_n_inbound`, `p2p_n_outbound`, `p2p_joined`, `p2p_left`, `p2p_churn`, `p2p_sync_lag`, `p2p_in_kbps`, `p2p_out_kbps`, `p2p_tcp_established`, `p2p_tcp_syn_recv`, `p2p_tcp_time_wait`, `p2p_log_warn`, `p2p_log_error`, `p2p_log_peer_search` |
| **Système** | 9 | `host_cpu_geth`, `host_rss_geth_mb`, `host_threads_geth`, `host_fds_geth`, `host_cpu_sys`, `host_mem_sys_pct`, `host_swap_pct`, `host_load1`, `host_lo_kbps` |
| **RPC & Synchro** | 9 | `api_lat_blocknumber_ms`, `api_lat_peercount_ms`, `api_lat_getblock_ms`, `api_lat_peers_ms`, `api_ok_ratio`, `api_block`, `api_is_syncing`, `api_txpool_pending`, `api_txpool_queued` |

### Campagnes collectées (`data/raw/`) et médianes observées

| Fichier (`data/raw/`) | Lignes | `p2p_n_peers` (in/out) | `p2p_in_kbps` | `p2p_tcp_established` | `host_fds_geth` | `host_rss_geth_mb` | `host_cpu_geth` | `host_load1` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `run_normal_mixed_20261119_085512.csv` | 360 | 4 (0 / 4) | 4.34 | 4.0 | 81 | 72.6 | 2.4% | 1.04 |
| `run_normal_mixed2_20261119_094757.csv` | 360 | 4 (0 / 4) | 5.03 | 4.0 | 81 | 78.5 | 2.2% | 1.38 |
| `run_dos_test_dostest01.csv` | 20 | 4 (0 / 4) | 187.84 | 23.0 | 100 | 84.3 | 4.15% | 1.18 |
| `run_dos_p2p_low_dos_low_01.csv` | 42 | 4 (0 / 4) | 23.73 | 9.0 | 86 | 85.2 | 1.0% | 0.78 |
| `run_dos_p2p_medium_dos_medium_01.csv` | 54 | 4 (0 / 4) | 195.62 | 24.0 | 100 | 89.1 | 2.2% | 0.88 |
| `run_dos_p2p_high_dos_high_01.csv` | 42 | 4 (0 / 4) | 942.20 | 59.5 (max 104) | 130 | 90.8 | 2.0% | 0.16 |
| `run_eclipse_test_eclipsetest01.csv` | 40 | 4 (4 / 0) | 1.05 | 4.0 | 79 | 65.05 | 0.2% | 3.97 |

> **Constats expérimentaux clés (`KB09`)** :
> - Sous **DoS P2P** sur ce banc, `host_cpu_geth` reste faible (`~1–4%`) et `api_ok_ratio` reste à `1.0`. Le signal réel réside dans la hausse conjointe de `p2p_in_kbps` (`x5` à `x200`), `p2p_tcp_established` (`9` à `104`), `host_fds_geth` (`86` à `131`), `host_rss_geth_mb` (`85` à `91`) et `host_lo_kbps`.
> - Sous **Eclipse**, `p2p_n_peers` reste à `4` mais la composition s'inverse complètement (`p2p_n_outbound = 0`, `p2p_n_inbound = 4`), accompagnée d'un `p2p_churn = 4` au basculement et d'une hausse de `host_load1` (`3.97`) / `host_cpu_sys` (`21.55%`).

La baseline de référence sauvegardée dans [ml/models/baseline.json](ml/models/baseline.json) contient les médianes normales sur 33 métriques.

---

## 📊 Modèles ML & résultats d'évaluation

### Détecteur hybride ([ml/detector.py](ml/detector.py), [ml/final.py](ml/final.py))

- **Branche Eclipse (règle prioritaire)** : `p2p_all_inbound = (p2p_n_outbound == 0) & (p2p_n_peers > 0)`. Sur `merged_eclipse_test_eclipsetest01.csv`, cette règle couvre **81.2%** des 32 fenêtres d'attaque (`ml/evaluation/eclipse_regle.txt`).
- **Branche DoS P2P (Random Forest)** : `RandomForestClassifier(n_estimators=300, max_depth=8, class_weight="balanced")` ([ml/models/rf_dos_final.joblib](ml/models/rf_dos_final.joblib)) sur **29 features** ([ml/models/features_final.joblib](ml/models/features_final.joblib), incluant `host_overload`, `p2p_all_inbound`, `api_lat_blocknumber_ms_avg5`, `api_lat_peers_ms_avg5`), entraîné avec **300 échantillons synthétiques** par interpolation linéaire (`a ∈ [0.05, 0.60]`) entre normal et DoS.

### Comparatif d'évaluation (*Leave-One-File-Out*, `ml/evaluation/`)

| Configuration | Accuracy | Rappel `dos_low` | Rappel `dos_medium` | Rappel `dos_high` | Rappel `dos_test` | Faux positifs (normal, 732 lignes) | Source |
|---|---:|---:|---:|---:|---:|---:|---|
| **Random Forest final (avec augmentation)** | **1.000** (872 lignes) | **1.00** (37) | **1.00** (49) | **1.00** (37) | **1.00** (17) | **0.000** (0/732) | [loo_final.txt](ml/evaluation/loo_final.txt) |
| Random Forest sans augmentation | — | 0.00 (37) | 1.00 (49) | 1.00 (37) | 1.00 (17) | 0.000 (0/732) | [loo_sans_augmentation.txt](ml/evaluation/loo_sans_augmentation.txt) |
| Isolation Forest (`contamination=0.01`) | — | 0.00 | 0.00 | 0.00 | 0.00 | 0.000–0.003 | [loo_isolation_forest.txt](ml/evaluation/loo_isolation_forest.txt) |
| Isolation Forest (`contamination=0.05`) | — | 0.03 | 0.98 | 0.97 | 0.94 | 0.058–0.070 | [loo_isolation_forest.txt](ml/evaluation/loo_isolation_forest.txt) |

L'étude de sensibilité ([ml/evaluation/sensitivity.txt](ml/evaluation/sensitivity.txt)) confirme un rappel de `1.00` sur `dos_low` et `0.000` faux positif sur les 3 graines pour les plages d'interpolation `0.05–0.3`, `0.05–0.6` et `0.2–0.6`.

### 📈 Matrice de confusion & Synthèse des Métriques pour Rapport

Matrice de confusion globale out-of-fold sur **872 fenêtres temporelles** :

```text
                  Prédiction : NORMAL    Prédiction : ATTAQUE (DoS)
Réel : NORMAL             732                      0            (Spécificité : 100.0%)
Réel : ATTAQUE (DoS)        0                    140            (Sensibilité : 100.0%)
```

**Tableau récapitulatif des performances d'évaluation :**

| Métrique | Classe Normal | Classe Attaque (DoS) | Moyenne Macro | Moyenne Pondérée |
|---|---:|---:|---:|---:|
| **Précision** | **1.000** | **1.000** | **1.000** | **1.000** |
| **Rappel (Sensibilité)** | **1.000** | **1.000** | **1.000** | **1.000** |
| **F1-Score** | **1.000** | **1.000** | **1.000** | **1.000** |
| **Support (Échantillons)** | 732 | 140 | 872 | 872 |

### 📊 Dynamique temporelle observée & Comportement des courbes

```mermaid
xychart-beta
    title "Dynamique P2P Débit entrant (kbps) sous différentes intensités DoS"
    x-axis ["Normal (Base)", "DoS Low", "DoS Medium", "DoS Test", "DoS High (Max)"]
    y-axis "Débit entrant P2P (kbps)" 0 --> 1000
    bar [4.34, 23.73, 195.62, 187.84, 942.20]
```

```mermaid
xychart-beta
    title "Connexions TCP P2P actives (p2p_tcp_established)"
    x-axis ["Normal (Base)", "DoS Low", "DoS Medium", "DoS Test", "DoS High (Pic 104)"]
    y-axis "Sockets TCP établies" 0 --> 110
    bar [4, 9, 24, 23, 60]
    line [4, 9, 24, 23, 104]
```

```mermaid
xychart-beta
    title "Ressources Système : Descripteurs de fichiers Geth (host_fds_geth)"
    x-axis ["Normal (Base)", "Eclipse", "DoS Low", "DoS Medium", "DoS High"]
    y-axis "File Descriptors ouverts" 60 --> 140
    line [81, 79, 86, 100, 130]
```

#### Analyse physique des comportements observables

1. **Signature DoS P2P Flooding** :
   - Débit entrant multiplié jusqu'à **x217** (de `4.34 kbps` à `942.20 kbps`).
   - Explosion des connexions TCP établies (de `4` à `104` sockets concurrentes).
   - Hausse nette de la consommation de descripteurs de fichiers système `host_fds_geth` (+60%).
   - Stabilité paradoxale du CPU Geth (`~1–4%`), qui illustre pourquoi un simple seuil CPU traditionnel échoue et nécessite une détection multi-surfaces.
2. **Signature Eclipse Attack** :
   - Inversion drastique des flux de pairs : $100\%$ de pairs entrants (`p2p_n_inbound = 4`, `p2p_n_outbound = 0`).
   - Pic immédiat de `p2p_churn = 4` lors de l'éviction brutale des nœuds légitimes.
   - Surcharge du système hôte (`host_load1 = 3.97`, CPU système noyau à `21.55%`) due à la gestion du tableau de routage Kademlia corrompu.

---

## 🔬 Explicabilité ML : SHAP & LIME ([ml/explainability.py](ml/explainability.py))

Afin d'éviter l'effet "boîte noire" du Random Forest et de fournir des justifications numériques transparentes aux analystes SOC et à l'agent d'interprétation, EVA-Guard intègre les deux standards de l'état de l'art en explicabilité ML : **SHAP (valeurs de Shapley issues de la théorie des jeux)** et **LIME (modèles de substitution locaux)**.

### 1. Attribution globale & locale SHAP (*TreeExplainer*)

Les valeurs SHAP quantifient l'impact additif marginal de chaque métrique sur la probabilité finale de l'attaque DoS P2P :

$$\phi_i(x) = \sum_{S \subseteq F \setminus \{i\}} \frac{|S|!(|F| - |S| - 1)!}{|F|!} \left[ f(S \cup \{i\}) - f(S) \right]$$

**Top 10 des caractéristiques discriminantes** (importance globale moyenne $|\text{SHAP}|$ sur les campagnes réelles) :

| Rang | Métrique télémétrique | Importance SHAP | Surface | Rôle & Interprétation physique |
|---:|---|---:|---|---|
| **1** | `p2p_tcp_established` | **0.32121** | P2P / Sockets | Hausse anormale du nombre de connexions TCP actives (syn-flooding / exhausteur de peers). |
| **2** | `p2p_in_kbps` | **0.10077** | P2P / Débit | Volume de paquets entrants saturant l'interface réseau du client Geth. |
| **3** | `api_lat_peers_ms_avg5` | **0.02263** | RPC / Latence | Allongement de la réponse RPC `net_peerCount` (thread principal du nœud ralenti). |
| **4** | `host_lo_kbps` | **0.02186** | Système / Réseau | Trafic d'attaque rebouclé localement sur la stack réseau de l'hôte. |
| **5** | `api_lat_blocknumber_ms_avg5` | **0.01572** | RPC / Latence | Ralentissement de `eth_blockNumber`, signal précurseur d'indisponibilité RPC. |
| **6** | `api_lat_peercount_ms` | **0.01263** | RPC / Latence | Pic ponctuel de latence lors de l'énumération des pairs. |
| **7** | `p2p_out_kbps` | **0.01228** | P2P / Débit | Réponses TCP d'acquittement émises par le nœud victime. |
| **8** | `p2p_sync_lag` | **0.01094** | P2P / Consensus | Retard de synchronisation des blocs par rapport au réseau. |
| **9** | `host_cpu_sys` | **0.00773** | Système / CPU | Consommation CPU en mode noyau causée par les interruptions réseau TCP. |
| **10** | `host_cpu_geth` | **0.00610** | Système / Processus | Charge de calcul interne du processus Geth. |

### 2. Explications locales linéaires LIME (*TabularExplainer*)

Pour chaque incident inspecté dans le Dashboard SOC, LIME entraîne un modèle linéaire local interprétable autour du point observé ($R^2 = 0.871$) afin d'expliquer pourquoi l'alerte a été déclenchée :

- **Règles locales observées sur échantillon DoS P2P réel :**
  - `p2p_tcp_established > 4.00` : **+0.7043** $\rightarrow$ pousse massivement vers l'étiquette d'attaque (`DOS_P2P`).
  - `api_lat_peers_ms_avg5 <= 3.01` : **+0.0138** $\rightarrow$ confirme la réactivité résiduelle tout en maintenant la dérive.
  - `p2p_sync_lag <= 0.00` : **-0.0827** $\rightarrow$ force de rappel vers le profil nominal (absence de décrochage de bloc à ce stade).

Les résultats complets sont sérialisés dans [ml/evaluation/shap_lime_explanations.json](ml/evaluation/shap_lime_explanations.json) et rechargés à la demande.

---

## 📚 Base de connaissances & RAG

- **Corpus (`rag/data/`)** : **9 fiches Markdown** (`01_attack_eclipse.md` à `09_testbed_experimental_signatures.md`) couvrant les playbooks Eclipse/DoS, 8 diagnostics différentiels de faux positifs (`FP_001` à `FP_008`), les scénarios, le dictionnaire des métriques, la baseline, les règles de décision, les recommandations et les signatures expérimentales du banc.
- **Index vectoriel** : **123 chunks** indexés dans ChromaDB (`chroma_db/`, collection `eva_guard_kb`, similarité cosinus, embeddings `paraphrase-multilingual-MiniLM-L12-v2`).
- **Récupération anti-biais ([rag/retriever.py](rag/retriever.py))** : extrait systématiquement 6 rôles distincts (`open`, `support`, `counter`, `benign`, `rules`, `metrics`) avec filtrage par `target_agent` afin d'éviter la confirmation aveugle du détecteur ML.
- **Modèle LLM** : Groq (`openai/gpt-oss-120b` par défaut, surchargeable par `EVA_LLM_MODEL` ou `GROQ_MODEL` dans `.env`).

---

## 🔍 Traçabilité des Agents & LLMOps

EVA-Guard intègre une suite complète d'observabilité LLMOps pour auditer les latences de décision et certifier la fidélité du RAG.

### 1. Traces d'exécution & Latences OpenTelemetry ([agents/telemetry.py](agents/telemetry.py))

Chaque étape de la chaîne multi-agents est encapsulée dans un span OpenTelemetry (`TracerProvider`, `SimpleSpanProcessor`, `InMemorySpanExporter`) :

- **`1_detection_ml`** (`DetectionAgent`) : temps de passage du modèle hybride (règle Eclipse / Random Forest, typiquement `< 1 ms`).
- **`2_interpretation_rag_llm`** (`InterpretationAgent`) : recherche vectorielle ChromaDB + inférence Groq LLM (ou extraction RAG hors-ligne).
- **`3_correlation_multisource`** (`CorrelationAgent`) : requêtage temporel $\pm 60\,\text{s}$ sur les séries temporelles et détection multi-surfaces.
- **`4_confirmation_rules`** (`ConfirmationAgent`) : application déterministe des règles expertes (`< 2 ms`).
- **`5_reporting_kb08`** (`ReportingAgent`) : génération du bulletin SOC et des recommandations d'atténuation.

**Diagramme en cascade (Waterfall)** : Le Dashboard SOC affiche en temps réel les barres de latence relatives et absolues de chaque agent.

### 2. Évaluation de la fidélité RAG (inspiré de Ragas / TruLens, [rag/evaluator.py](rag/evaluator.py))

- **Context Precision (ChromaDB)** : Mesure quantitativement la pertinence des extraits documentaires récupérés dans les fiches `KB01–09` par rapport à l'attaque cible (proportion des chunks utiles et *Mean Reciprocal Rank* MRR du premier chunk discriminant).
- **Faithfulness (Anti-Hallucination)** :
  - *Anti-hallucination de métriques* : Vérifie que toutes les métriques suggérées par le LLM dans `evidence_to_verify` existent réellement dans la télémétrie reçue.
  - *Authenticité des citations* : Vérifie que les identifiants de scénarios (`SCN_*`, `FP_*`, `KB*`) cités dans le raisonnement proviennent strictement des sources extraites par le retriever anti-biais.
  - *Grounding global* : Score composite (`0.4 × Context Precision + 0.6 × Faithfulness`) calculé et affiché dans l'interface SOC pour chaque alerte analysée.

### 3. Résultats mesurés : RAG, Agents & Latences OpenTelemetry

Évaluation exécutée sur l'ensemble des **918 fenêtres** des campagnes réelles (`data/raw/run_*.csv` : `720` normales, `158` DoS P2P, `40` Eclipse) et sur `ml/evaluation/exemples_detection.json` en mode hors-ligne (`--no-llm`, repli RAG seul sans clé `GROQ_API_KEY`).

#### Métriques RAG mesurées (`rag/evaluator.py`, sur `n = 167` alertes déclenchées)

| Métrique RAG | Moyenne | Min | Max | Interprétation |
|---|---:|---:|---:|---|
| **Context Precision** | **0.355** | 0.150 | 0.474 | Reflète la récupération anti-biais à 6 rôles (inclut volontairement des chunks `counter` et `benign`). |
| **MRR (Mean Reciprocal Rank)** | **0.886** | 0.143 | 1.000 | Le premier chunk discriminant apparaît très haut dans le classement. |
| **Faithfulness** | **1.000** | 1.000 | 1.000 | Aucune métrique ni citation KB/SCN/FP fantôme détectée. |
| **Taux de Grounding (`>= 0.75`)** | **1.000** | 1.000 | 1.000 | **100 %** des 167 alertes sont ancrées dans la base de connaissances. |
| **Score RAG Global** | **0.742** | 0.660 | 0.790 | Score composite pondéré (`0.4 × Precision + 0.6 × Faithfulness`). |

Sur `ml/evaluation/exemples_detection.json` (après préchauffage des embeddings) :

- **Exemple 0 (`NORMAL`)** : `0.23 ms` total (`1_detection_ml`: `0.14 ms`), aucun appel RAG/LLM.
- **Exemple 1 (`DoS P2P` → `CONFIRMEE`)** : `overall_score = 0.747`, `context_precision = 0.368` (`7/19` chunks), `mrr = 1.000`, `faithfulness = 1.000`, latence totale `1897.24 ms`.
- **Exemple 2 (`Eclipse` → `CONFIRMEE`)** : `overall_score = 0.700`, `context_precision = 0.250` (`5/20` chunks), `mrr = 0.200`, `faithfulness = 1.000`, latence totale `3096.21 ms`.

#### Latences OpenTelemetry mesurées par agent (`agents/telemetry.py`, `data/raw/run_*.csv`)

| Span OpenTelemetry | Agent | Support (`n`) | Médiane | Moyenne | p95 |
|---|---|---:|---:|---:|---:|
| `1_detection_ml` | `DetectionAgent` | 918 | 781.86 ms | 921.72 ms | 2524.54 ms |
| `2_interpretation_rag_llm` | `InterpretationAgent` (RAG) | 167 | 2355.01 ms | 11644.30 ms | 40394.99 ms |
| `3_correlation_multisource` | `CorrelationAgent` | 167 | 230.97 ms | 902.48 ms | 3415.23 ms |
| `4_confirmation_rules` | `ConfirmationAgent` | 167 | 0.08 ms | 1.25 ms | 0.32 ms |
| `5_reporting_kb08` | `ReportingAgent` | 167 | 0.06 ms | 3.18 ms | 0.25 ms |
| **Total (`NORMAL`)** | Pipeline court-circuité | 751 | **933.13 ms** | 979.35 ms | — |
| **Total (`ALERT`)** | Pipeline complet 5 agents | 167 | **2681.43 ms** | 13224.26 ms | — |

#### Performance bout-en-bout du pipeline multi-agents (`data/raw/run_*.csv`, `n = 918`)

| Vérité terrain | `NORMAL` | `CONFIRMEE` | `INDETERMINEE` | `NON_CONFIRMEE` | Total |
|---|---:|---:|---:|---:|---:|
| **Normal** | **720** | 0 | 0 | 0 | 720 |
| **DoS P2P** | 18 | **140** | 0 | 0 | 158 |
| **Eclipse** | 13 | **25** | 2 | 0 | 40 |

- **Spécificité / Faux positifs sur normal** : **100.0 %** (`0 / 720` faux positif).
- **Précision des décisions `CONFIRMEE`** : **100.0 %** (`165 / 165` confirmées sont de vraies attaques).
- **Taux de confirmation sur alertes ML déclenchées** : **98.8 %** (`165 / 167` `CONFIRMEE`, `2 / 167` `INDETERMINEE`).
- **Exactitude globale bout-en-bout** : **96.4 %** (`885 / 918`).

---

## ⚖️ Règles de corrélation et de confirmation

### Prévention des fuites de vérité terrain

`LEAKY_KEYS` (`label`, `attack_name`, `attack_intensity`, `attack_active`, `traffic_profile`, `traffic_mult`) est supprimé avant l'appel à l'agent d'interprétation, à la corrélation et dans les réponses de l'API dashboard.

### Familles d'indices évaluées ([agents/correlation_agent.py](agents/correlation_agent.py))

- **Surface `P2P`** : `P2P_COMPOSITION` (`p2p_n_outbound == 0` ou chute de `p2p_n_peers` sur `>= 3` intervalles consécutifs), `P2P_CHURN`, `P2P_VOLUME` (`p2p_in_kbps >= max(18.0, 4 * base)` soutenu), `P2P_CONNEXIONS` (`p2p_tcp_established >= max(base + 3, 1.8 * base)` ou `p2p_tcp_syn_recv`), `P2P_LOGS`.
- **Surface `SYSTEM`** : `SYS_RESSOURCES` (`host_fds_geth >= base + 3`, `host_rss_geth_mb`, `host_lo_kbps`), `SYS_CPU` (`host_cpu_geth` ou couple `host_load1`/`host_cpu_sys`).
- **Surface `RPC`** : `RPC_SYNC` (tendance de `p2p_sync_lag`), `RPC_LATENCE` (`api_lat_*`, `api_ok_ratio < 0.95`).

### Règles de décision ([agents/confirmation_agent.py](agents/confirmation_agent.py))

- `RULE_MIN_WINDOW` → **`INDETERMINEE (INSUFFISANT)`** si `< 3` mesures dans la fenêtre temporelle.
- `RULE_CONTRADICTION` → **`INDETERMINEE (CONTRADICTOIRE)`** si `p2p_sync_lag` décroît (`FP_007`/`FP_008`), si les pairs sortants se rétablissent dans la fenêtre, ou si DoS et Eclipse coexistent.
- `RULE_DOS_P2P_MULTISOURCE` → **`CONFIRMEE`** si `score ML >= 0.5`, `>= 2` surfaces en dérive dont `P2P` (`P2P_VOLUME` ou `P2P_CONNEXIONS`) + impact collatéral (`SYS_RESSOURCES`, `SYS_CPU` ou `RPC_LATENCE`).
- `RULE_ECLIPSE_CORROBORATED` → **`CONFIRMEE`** si `score ML >= 0.5`, `P2P_COMPOSITION` persistante (`>= 3` intervalles) + au moins un signal secondaire (`P2P_CHURN`, `RPC_SYNC`, `SYS_CPU` ou `P2P_LOGS`).
- Absence totale de famille concordante (`score < 0.7` pour DoS ou aucune composition/indice pour Eclipse) → **`NON_CONFIRMEE (REJETEE)`**.

---

## 🖥️ Dashboard SOC (React + FastAPI)

Le dashboard dans [dashboard/](dashboard/) combine une API FastAPI ([dashboard/api.py](dashboard/api.py)) et une interface React 18 + Vite 6 ([dashboard/src/](dashboard/src/)).

### Endpoints API

- `GET /api/health` — état API, ChromaDB, baseline, configuration Groq et nombre de runs.
- `GET /api/baseline` — médianes normales (`ml/models/baseline.json`).
- `GET /api/runs` & `GET /api/runs/{run_name}/series` — séries temporelles nettoyées + prédictions ML par instant.
- `GET /api/examples` — 3 échantillons de démonstration.
- `POST /api/analyze` — exécute le pipeline complet des 5 agents sur un instant d'un run ou un échantillon personnalisé.

### Interface utilisateur

- **Télémétrie multi-source** : 4 graphiques SVG interactifs (P2P débit/TCP, composition des pairs, système fds/RSS/CPU, RPC/sync lag) avec lignes de baseline et marqueurs ML.
- **Décision & Trace des Agents** : barre de flux en 5 étapes, grille 2×2 détaillée (Détection, Interprétation RAG/LLM, Corrélation `±60 s`, Confirmation) et restitution KB08 pleine largeur.

---

## 📁 Structure réelle du dépôt

<details>
<summary><b>Afficher l'arborescence</b></summary>

```text
EVA-Guard/
├── README.md
├── requirements.txt
├── pytest.ini
├── .env.example
├── agents/
│   ├── __init__.py
│   ├── adapter.py                 # Conversion detect_one() -> MLAlert & calcul baseline
│   ├── detection_agent.py         # Wrapper agent de détection ML
│   ├── interpretation_agent.py    # Wrapper agent d'interprétation RAG + Groq (avec repli)
│   ├── correlation_agent.py       # Corrélation temporelle multi-source ±60s
│   ├── confirmation_agent.py      # Règles de décision déterministes
│   ├── reporting_agent.py         # Restitution explicable & recommandations KB08
│   └── pipeline.py                # Orchestrateur séquentiel & CLI
├── ml/
│   ├── detector.py                # Inférence temps réel / batch (RF + règle Eclipse)
│   ├── final.py                   # Entraînement du modèle final avec augmentation
│   ├── models/                    # rf_dos_final.joblib, features_final.joblib, baseline.json
│   └── evaluation/                # loo_final.txt, sensitivity.txt, eval_interpreter.py, exemples_detection.json
├── rag/
│   ├── embeddings.py              # MiniLM multilingue ou HashingEmbedding hors-ligne
│   ├── ingest.py                  # Découpage & indexation Markdown -> ChromaDB
│   ├── retriever.py               # Récupération anti-biais (6 rôles)
│   ├── interpreter.py             # Agent d'interprétation Groq + RAG
│   └── data/                      # 01_*.md .. 09_*.md (base de connaissances)
├── chroma_db/                     # Base vectorielle locale générée (ignorée par Git)
├── dashboard/
│   ├── api.py                     # API FastAPI + serveur SPA
│   ├── package.json               # React 18, Vite 6, lucide-react
│   └── src/                       # App.jsx, TelemetryChart.jsx, AgentTrace.jsx, index.css
├── collect/                       # collect.py, traffic.py, merge.py, run_normal.sh
├── attacks/                       # Scénarios dos_p2p/, eclipse/, rpc_flooding/
├── infra/                         # Scripts réseau privé Geth (setup/start/stop/reconnect)
├── data/
│   ├── raw/                       # CSV bruts des campagnes (suivis via Git LFS)
│   └── merged/                    # CSV fusionnés (suivis via Git LFS)
└── tests/
    ├── conftest.py
    ├── test_kb_integrity.py       # 19 tests d'intégrité de la base KB
    ├── test_retrieval.py          # 13 tests de récupération RAG
    ├── test_agents_pipeline.py    # 6 tests unitaires & bout-en-bout des agents
    ├── test_dashboard_api.py      # 2 tests FastAPI + SPA
    └── test_groq_connection.py    # 2 tests API Groq (exécutés si GROQ_API_KEY définie)
```

</details>

---

## ⚙️ Installation et démarrage

### 1. Environnement Python

```bash
git clone https://github.com/maryem37/EVA-Guard.git
cd EVA-Guard
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Configuration LLM (optionnelle pour le mode repli)

```bash
cp .env.example .env
# Renseigner GROQ_API_KEY=... dans .env (sinon le pipeline utilise le mode repli RAG seul)
```

### 3. Lancer le Dashboard SOC (React + FastAPI)

```bash
# Construire le frontend React (une fois, ou après modification de dashboard/src/)
cd dashboard && npm install && npm run build && cd ..

# Lancer le serveur (API + interface React sur http://127.0.0.1:8000)
.venv/bin/uvicorn dashboard.api:app --host 0.0.0.0 --port 8000
```

Mode développement avec rechargement à chaud (`http://127.0.0.1:5173`) :

```bash
.venv/bin/uvicorn dashboard.api:app --reload --port 8000
cd dashboard && npm run dev
```

### 4. Suivi des métriques et expériences avec MLflow

EVA-Guard intègre un serveur de tracking **MLflow** avec base SQLite (`mlflow.db`) et stockage des artefacts (`mlruns/`) pour auditer les paramètres, hyperparamètres du Random Forest, courbes d'évaluation et versions de modèles.

```bash
# 1. Entraîner le détecteur et consigner les métriques dans MLflow
.venv/bin/python ml/train_mlflow.py

# 2. Démarrer le serveur MLflow UI (accessible sur http://127.0.0.1:5000)
./scripts/run_mlflow.sh
```

Le Dashboard SOC affiche un badge cliquable **📊 MLflow UI** dans la barre supérieure pour ouvrir directement l'interface de suivi des métriques.

### 5. Exécuter le pipeline en ligne de commande

```bash
# Avec Groq (si GROQ_API_KEY est définie)
.venv/bin/python -m agents.pipeline ml/evaluation/exemples_detection.json

# Hors-ligne (RAG seul, sans appel LLM)
.venv/bin/python -m agents.pipeline ml/evaluation/exemples_detection.json --no-llm
```

---

## 🧪 Tests automatisés

```bash
.venv/bin/python -m pytest -v
```

État vérifié sur le dépôt : **44 tests collectés** — **42 passed, 2 skipped** (les 2 tests de `test_groq_connection.py` sont ignorés automatiquement si `GROQ_API_KEY` n'est pas configurée). Pour tester la plomberie RAG sans charger le modèle d'embedding, utiliser `EVA_FAKE_EMBED=1`.

---

## 🛡️ Sécurité, limites & références

- Les scénarios d'attaque doivent être exécutés uniquement en laboratoire isolé sur le réseau privé contrôlé.
- Les résultats actuels reposent sur un banc local à 4 pairs (`maxpeers` réduit) où l'attaquant DoS génère du trafic sur la boucle locale (`host_lo_kbps` élevé) et sur une seule campagne Eclipse ; les seuils de corrélation sont documentés et calibrés explicitement avant évaluation.

**Références scientifiques :**

1. **Houssel et al. — eX-NIDS (2026).** *Computers & Electrical Engineering*, 129, 110826.
2. **Rehman et al. — Eclipse Attack Detection (2026).** *Journal of Network and Computer Applications*, 246, 104416.
3. **Rosa-Bilbao et al. — Ethereum CEP Monitoring (2025).** *Computer Standards & Interfaces*, 91, 103882.

---

<div align="center">

**EVA-Guard — Observer, détecter, corroborer, confirmer.**

</div>
