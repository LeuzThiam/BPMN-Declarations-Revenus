# Modélisation BPMN : traitement des déclarations de revenus (Revenu Québec)

Analyse et modélisation d'un processus d'affaires en notation **BPMN 2.0**, réalisée avec **Visual Paradigm**.

> **Travail d'équipe** réalisé avec Yasmina dans le cadre du cours *INF37607 – Génie logiciel du commerce électronique* (UQAR, automne 2025).

## Contexte

Revenu Québec souhaite offrir un site Web permettant aux contribuables à faible revenu (moins de 30 000 $ par année) de produire gratuitement leur déclaration en ligne. L'objectif d'affaires est d'**automatiser le plus possible le traitement** afin de réduire les délais et la charge de travail des agents.

Le travail consiste à analyser le processus de traitement d'une déclaration, de sa réception jusqu'à l'envoi de l'avis de cotisation au contribuable.

## Participants

| Participant | Rôle dans le processus |
|---|---|
| Contribuable | Soumet sa déclaration de revenus et reçoit l'avis de cotisation |
| Serveur de traitement des déclarations (Revenu Québec) | Reçoit, sauvegarde, transmet, valide et orchestre le traitement |
| Revenu Canada | Reçoit la déclaration par un service automatisé et renvoie un accusé de réception |
| Agent (Revenu Québec) | Traite manuellement les déclarations qui présentent des incohérences |

## Déroulement du processus

1. Le contribuable transmet sa déclaration. Le serveur la **sauvegarde** dans une base de données sécurisée.
2. Le serveur **transmet les données à Revenu Canada** et attend un accusé de réception.
3. Si Revenu Canada ne répond pas dans un délai de **2 minutes**, le serveur génère un message d'erreur, puis **réessaie toutes les heures** jusqu'à obtenir une réponse.
4. Le serveur **vérifie les renseignements** déclarés dans la base de données de Revenu Québec.
5. **Données valides** : un avis de cotisation est généré automatiquement.
   **Incohérences détectées** : la déclaration est affectée à un agent, qui l'évalue et rédige un **avis de cotisation personnalisé**.
6. L'avis (automatisé ou personnalisé) est **sauvegardé**, puis **envoyé par courriel** au contribuable.

## Règles d'affaires modélisées

- Une déclaration doit être sauvegardée avant toute transmission à Revenu Canada.
- L'absence de réponse de Revenu Canada après 2 minutes déclenche un message d'erreur et une reprise horaire.
- Le traitement est automatique lorsque les données concordent, et manuel (agent) dans le cas contraire.
- L'avis personnalisé contient les mêmes informations que l'avis automatisé, plus une section expliquant les motifs de l'ajustement ou du rejet.
- Tout avis est conservé dans la base de données du ministère avant d'être envoyé au contribuable.

## Les trois diagrammes

### 1. Diagramme de conversation : qui communique avec qui

Définit la structure de communication entre les participants.

![Diagramme de conversation](diagrammes/diagramme-conversation.png)

### 2. Diagramme de chorégraphie : les échanges de messages

Décrit le scénario de collaboration sous forme d'échanges de messages, avec le contenu de chaque message (identité du contribuable, revenus, pièces justificatives, contenu des avis de cotisation).

![Diagramme de chorégraphie](diagrammes/diagramme-choregraphie.png)

### 3. Diagramme de collaboration : les processus internes de chaque participant

Détaille le processus de chaque participant (couloirs), avec la minuterie de 2 minutes, la reprise horaire, la décision « Données valides ? » et l'intervention de l'agent.

![Diagramme de collaboration](diagrammes/diagramme-collaboration.png)

## Éléments BPMN utilisés

Diagramme de conversation, chorégraphie et collaboration, couloirs (pools et lanes), événements de début et de fin, événements intermédiaires de message et de minuterie, passerelles exclusives, tâches de service, tâches utilisateur, tâches d'envoi et de réception, flux de messages.

## Fichiers

- `diagrammes/` : les trois diagrammes en images (PNG)
- `diagrammes-bpmn-complets.pdf` : les trois diagrammes dans le document d'origine

*Les diagrammes portent le filigrane de la licence académique de Visual Paradigm.*
