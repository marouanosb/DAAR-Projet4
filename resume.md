# 📑 Résumé : Systèmes Multi-Agents (SMA) vs. Modèle d'Acteur

## 1. Introduction et Problématique
Ce rapport explore la convergence entre deux paradigmes majeurs de l'informatique distribuée : les **Systèmes Multi-Agents (SMA)** et le **Modèle d'Acteur**. L'objectif est de déterminer si l'abstraction d'acteur (unités de calcul isolées communiquant par messages) constitue un support efficace pour l'implémentation d'agents autonomes et d'algorithmes bio-inspirés.

---

## 2. Comparaison des Paradigmes
Le rapport établit une distinction formelle entre les deux approches :

| Caractéristique | Systèmes Multi-Agents (SMA) | Modèle d'Acteur (Akka/Erlang) |
| :--- | :--- | :--- |
| **Unité de base** | Agent (Autonome, Cognitif) | Acteur (Unité de calcul concurrente) |
| **État** | Croyances, Intentions (BDI) | État interne privé ($\sigma$) |
| **Communication** | Protocoles FIPA-ACL / Tableau noir | Mailbox FIFO asynchrone |
| **Environnement** | Espace partagé explicite | Pas d'état partagé (isolation totale) |
| **Points forts** | Raisonnement de haut niveau | Passage à l'échelle et résilience |



---

## 3. Application : Algorithme ACO (Colonies de Fourmis)
Pour comparer les performances, un algorithme d'optimisation par colonie de fourmis (**ACO**) a été implémenté pour résoudre le problème du voyageur de commerce (TSP).

* **Version SMA Classique :** Synchrone, gestion des phéromones via des verrous (`ReadWriteLock`) et des barrières de synchronisation.
* **Version Modèle d'Acteur :** Distribution via le framework **Akka**.
    * **AntActor :** Gère le cycle de vie d'une fourmi.
    * **PheromoneActor :** Gère la matrice de phéromones (évite la contention des verrous).
    * **SupervisorActor :** Coordonne les itérations et gère la tolérance aux pannes.

---

## 4. Résultats Expérimentaux (Benchmarks)
Les tests réalisés sur les instances **TSPLIB** (de 50 à 1000 villes) montrent des résultats significatifs :

### 🚀 Performance et Scalabilité
* **Gain de temps :** Pour $n=1000$ villes, la version Acteur (8 cœurs) réduit le temps d'exécution de **425s** (SMA mono-thread) à **185s**.
* **Speedup :** Le modèle d'acteur affiche un passage à l'échelle supérieur grâce à l'absence de contention sur l'état partagé.
* **Convergence :** Les deux modèles atteignent une qualité de solution similaire (écart de 2 à 7% par rapport à l'optimum), mais la version Acteur converge plus rapidement.



---

## 5. Discussion Critique
* **Avantages de l'Acteur :** Distribution native (Akka Cluster), gestion de millions d'entités légères, et résilience intrinsèque (*let-it-crash*).
* **Limites :** Moins d'expressivité pour les comportements sociaux complexes ou les négociations protocolaires (FIPA).
* **Goulot d'étranglement :** Le `PheromoneActor` peut devenir une limite si trop d'acteurs le sollicitent simultanément.

---

## 6. Conclusion
Le modèle d'acteur est un **excellent substrat d'exécution** pour les SMA massifs. L'avenir réside dans l'hybridation : utiliser la robustesse des acteurs pour porter l'intelligence délibérative des agents.

**Perspectives suggérées :** * Partitionnement de la matrice de phéromones.
* Utilisation d'Akka Typed pour sécuriser les interactions.