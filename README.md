# LAB-13-Bypass-de-la-D-tection-de-Root-Android-avec-Objections
# Étape 1 — Installation de Frida et Objection sur le poste de travail

La première étape consiste à installer les outils nécessaires sur la machine Windows utilisée pour le laboratoire.

Les principaux outils utilisés sont :

* **Frida** → framework d’instrumentation dynamique ;
* **Objection** → interface simplifiée basée sur Frida pour l’analyse mobile.

L’installation peut être réalisée via Python et `pip`.

<img width="1899" height="741" alt="image" src="https://github.com/user-attachments/assets/a0fc575e-abef-4305-bf11-3b1372e6f8b0" />

Exemples de commandes utilisées :

```bash id="t5r8wa"
pip install frida-tools

<img width="865" height="316" alt="image" src="https://github.com/user-attachments/assets/1f77e637-052f-40b2-8a85-7b775c0c8224" />

```

```bash id="g1x4pm"
pip install objection
```
<img width="1050" height="975" alt="image" src="https://github.com/user-attachments/assets/9b36337c-11ab-4d5d-b500-7da681f3e458" />

Une fois l’installation terminée, les outils deviennent accessibles depuis Windows PowerShell.



---

# Étape 2 — Préparation de l’émulateur Android et démarrage de frida-server

Avant d’utiliser Objection, il est nécessaire de préparer l’environnement Android.

Les étapes réalisées sont généralement :

* connexion de l’émulateur via ADB ;
* transfert de `frida-server` vers l’appareil Android ;
* attribution des permissions d’exécution ;
* démarrage du service Frida sur l’émulateur.

Cette étape permet à Frida de communiquer avec les applications Android en cours d’exécution.

Exemple de vérification :

<img width="828" height="244" alt="image" src="https://github.com/user-attachments/assets/01a00656-7e32-4368-93f4-9905b88f2fcf" />

```bash id="u9q2dk"
adb devices
```

Le démarrage de `frida-server` permet ensuite d’activer l’instrumentation dynamique sur l’appareil Android.

<img width="783" height="981" alt="image" src="https://github.com/user-attachments/assets/eef492e7-714b-43e8-b8bd-a3c0951e57f0" />


---

# Étape 3 — Lancement d’Objection sur l’application cible

<img width="634" height="334" alt="image" src="https://github.com/user-attachments/assets/e9ac2964-b70e-4662-8eb5-802ff518e950" />

Après le démarrage de `frida-server`, Objection peut être lancé sur l’application Android cible.

Objection se connecte automatiquement à Frida puis injecte les hooks nécessaires dans l’application.

Exemple de commande :

```bash id="v8z4tr"
objection -g com.example.app explore
```

### Explication

| Élément     | Fonction                          |
| ----------- | --------------------------------- |
| `objection` | Outil d’analyse mobile            |
| `-g`        | Spécifie le package Android cible |
| `explore`   | Lance le mode interactif          |

Une fois connecté, Objection fournit un terminal interactif permettant d’exécuter différentes commandes d’analyse et de bypass.

---

# Étape 4 — Fonctionnement de la commande `android root disable`

La commande :

```bash id="m3w9kc"
android root disable
```

permet de désactiver plusieurs mécanismes de détection root présents dans certaines applications Android.

## Principe de fonctionnement

Objection utilise Frida afin d’injecter dynamiquement des hooks dans l’application cible.

Ces hooks modifient certains comportements système afin de masquer les indices indiquant que l’appareil est rooté.

La commande peut notamment :

* masquer la présence du binaire `su` ;
* intercepter les appels système liés au root ;
* bloquer certaines vérifications de sécurité ;
* contourner des bibliothèques de détection comme **RootBeer** ;
* simuler un environnement Android non rooté.

L’application reçoit alors de fausses réponses indiquant que le système est « propre », ce qui permet parfois d’éviter le blocage de l’exécution.

---

# Étape 5 — Validation du bypass root

<img width="1054" height="988" alt="image" src="https://github.com/user-attachments/assets/c5fa85ac-2368-469f-8860-aebfdce26c7d" />

Après l’exécution de la commande de bypass, l’application Android est relancée afin de vérifier le comportement obtenu.

Les résultats observés peuvent inclure :

* disparition du message de détection root ;
* accès normal à l’interface ;
* suppression du blocage de sécurité ;
* exécution correcte de l’application.

Cette étape confirme que les hooks injectés par Objection fonctionnent correctement.



---

# Étape 6 — Automatisation de l’injection au démarrage

<img width="1225" height="328" alt="image" src="https://github.com/user-attachments/assets/96df37e7-c3cb-48ab-b993-c1846aa6f6d3" />

Objection permet également d’automatiser certaines actions au lancement de l’application.

Cette automatisation peut inclure :

* injection automatique des hooks ;
* exécution immédiate des commandes de bypass ;
* lancement automatique de modules Frida ;
* enchaînement de plusieurs commandes au démarrage.

Cette fonctionnalité facilite les tests répétés et réduit les manipulations manuelles pendant l’analyse dynamique.

