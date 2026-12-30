# Rendu — Hiba Ben Selma

Évaluation « Reconstruire l'assistant, puis déployer ses modèles par le pipeline ».

| Élément | Valeur |
| --- | --- |
| Compte AWS (Learner Lab) | `324476822405` |
| Région | `us-east-1` |
| Dépôt GitHub | `https://github.com/hiba255/llm-lab` |
| Pile CloudFormation | `llm-lab` |
| Instance | `i-038619f597f019746` (t3.large) |
| Dépôt d'images ECR | `324476822405.dkr.ecr.us-east-1.amazonaws.com/llm-app` |

---

## Étape 1 — Repartir de zéro

- 1.2 : le bloc de nettoyage a répondu `aucune` / `aucun` / `fait` pour les 6 parties : le compte était vide.
- 1.3 : nouveau dépôt `hiba255/llm-lab` créé depuis le modèle (`nevermind78/llm-lab`), en public. L'ancien dépôt a été renommé `llm-lab-ancien`.
- 1.4 : vérification du compte.

**Sortie des trois commandes de vérification** (numéro de compte, `Stack with id llm-lab does not exist`, ligne vide pour ECR) :

![Étape 1.2 — nettoyage](captures/01-etape1-1.2-nettoyage.png)

![Étape 1.4 — vérification du compte](captures/02-etape1-1.4-verification.png)

---

## Étape 2 — Lab 4 : tout recréer avec CloudFormation

- Tâche 0 : dépôt ECR `llm-app` créé (`repositoryUri` : `324476822405.dkr.ecr.us-east-1.amazonaws.com/llm-app`).
- Tâche 1 : `aws cloudformation deploy` → `Successfully created/updated stack - llm-lab`.
- Tâche 2 : le journal `/var/log/llm-lab-setup.log` se termine par `verifying sha256 digest`, `writing manifest`, `success`. L'interface répond sans aucune commande d'installation.

**Sortie de `describe-stacks`** (InstanceId et Url) :

![Tâche 0 — dépôt ECR](captures/03-etape2-t0-ecr.png)

![Tâche 1 — clonage du dépôt](captures/04-etape2-t1-clone.png)

![Tâche 1 — déploiement de la pile](captures/05-etape2-t1-deploy.png)

![Tâche 1 — sortie de describe-stacks](captures/06-etape2-t1-describe-stacks.png)

**L'interface qui répond à une question** (« Explique le cloud en une phrase. », 35,7 s, 7 caractères/s) :

![Tâche 2 — Session Manager](captures/07-etape2-t2-session-manager.png)

![Tâche 2 — fin du journal d'installation](captures/08-etape2-t2-journal-success.png)

![Tâche 2 — l'interface répond](captures/09-etape2-t2-interface-repond.png)

### Tâche 3 — Lecture du modèle

| Réglage fait à la main dans la console | Ligne du modèle `infra/stack.yaml` |
| --- | --- |
| Instance type `t3.large` | `InstanceType: !Ref InstanceType` |
| Allow HTTP traffic | `WebSecurityGroup`, port 80 |
| 30 GiB gp3 | `BlockDeviceMappings` |
| IAM instance profile | `IamInstanceProfile: LabInstanceProfile` |
| Commandes tapées en `root` | `UserData` |

La ligne `until docker compose exec -T ollama ollama list; do sleep 2; done` attend que le serveur Ollama réponde. Juste après `docker compose up -d`, le conteneur est démarré mais Ollama n'est pas encore prêt : sans cette boucle, le `ollama pull` qui suit échouerait avec `could not connect to ollama server`, et le modèle ne serait jamais téléchargé.

### Questions de synthèse

**1. Le modèle ne crée aucun rôle IAM. Pourquoi, dans le Learner Lab ?**
Dans le Learner Lab, IAM est verrouillé : un étudiant ne peut pas créer de rôle ni d'utilisateur. Si le modèle en créait un, la pile échouerait (`AccessDenied`) puis serait annulée. Il réutilise donc le profil fourni, `IamInstanceProfile: LabInstanceProfile`, qui contient le rôle `LabRole`. Hors Learner Lab, on créerait un rôle sur mesure, avec seulement les droits nécessaires (principe du moindre privilège).

**2. Le code d'accès est déclaré `NoEcho`. Que cache cette option, et que ne cache-t-elle pas ?**
Elle cache l'affichage de la valeur dans CloudFormation : dans la console (onglet Paramètres) et dans l'API, `AccessCode` apparaît sous la forme `****`. Elle ne cache pas la valeur elle-même : `UserData` l'écrit en clair dans `/opt/llm/.env` sur l'instance (`sudo cat /opt/llm/.env` affiche `ACCESS_CODE=...`). `NoEcho` est un masque d'affichage, pas un chiffrement. Pour un vrai secret, on utiliserait AWS Secrets Manager.

**3. Citez deux avantages d'une pile par rapport à une installation faite à la main.**
1. Reproductible : une seule commande recrée exactement le même service, sans oubli ni erreur de saisie. Ici, le service était prêt sans aucune commande d'installation.
2. Versionnée : l'infrastructure est un fichier texte dans Git, on sait qui a changé quoi et quand, et on peut revenir en arrière.

Autres avantages : la suppression est complète (`delete-stack` supprime aussi le groupe de sécurité), et on change l'infrastructure en modifiant un seul paramètre (par exemple `InstanceType`).

---

## Étape 3 — Lab 5 : le pipeline CI/CD

- Tâche 1 : exécuteur `ip-172-31-20-109` installé comme service pour `ec2-user` (`Active: active (running)`), état **Idle** dans GitHub.
- Tâche 2 : le fichier `.github/workflows/ci-cd.yml` était déjà présent dans le modèle de l'enseignant, identique à `pipeline/ci-cd.yml` ; il n'a donc pas été recréé. Les exécutions en attente ont été déployées dès l'installation de l'exécuteur.
- Tâche 3 : `<title>LLM Lab Hiba</title>` et titre de page « ChatBOT Polytech Hiba Ben Selma » (commit `8fcafda`), déployés sans aucune commande sur l'instance. Une image par commit dans ECR.
- Tâche 4 : `MAX_CARACTERES` passé à `400000` (commit `99d7db8`) → `test` en échec, `deploy` ignoré, la version en service est restée `8fcafda`. Valeur remise à `4000` (commit `121c221`) → pipeline vert, nouvelle version déployée.
- Tâche 5 : relance de l'exécution du commit `875b91c` → l'ancien titre et la version `875b91c` sont revenus ; relance de l'exécution `121c221` → retour à la dernière version.

**Historique de l'onglet Actions** (exécution rouge de la tâche 4 et exécutions vertes) :

![Tâche 1 — téléchargement de l'exécuteur](captures/10-etape3-t1-runner-download.png)

![Tâche 1 — configuration de l'exécuteur](captures/11-etape3-t1-runner-config.png)

![Tâche 1 — exécuteur installé comme service](captures/12-etape3-t1-runner-service.png)

![Tâche 1 — exécuteur dans GitHub](captures/14-etape3-t1-runner-github.png)

![Tâche 2 — exécutions vertes](captures/13-etape3-t2-actions-vertes.png)

![Tâche 3 — nouveau titre déployé (8fcafda)](captures/15-etape3-t3-nouveau-titre.png)

![Tâche 4 — MAX_CARACTERES à 400000](captures/16-etape3-t4-max-400000.png)

![Tâche 4 — exécution rouge, deploy ignoré](captures/17-etape3-t4-actions-rouge.png)

![Tâche 4 — correction, pipeline vert](captures/18-etape3-t4-actions-corrige.png)

![Tâche 5 — relance de l'exécution 875b91c](captures/19-etape3-t5-rerun-875b91c.png)

![Tâche 5 — retour à l'ancienne version](captures/20-etape3-t5-ancienne-version.png)

![Tâche 5 — relance de l'exécution 121c221](captures/21-etape3-t5-rerun-121c221.png)

![Tâche 5 — retour à la dernière version](captures/22-etape3-t5-derniere-version.png)

```
FAILED tests/test_api.py::test_message_trop_long - AssertionError: assert 200 == 422
1 failed, 11 passed
```

### Questions de synthèse

**1. Quelle étape du pipeline est de l'intégration continue, laquelle du déploiement continu ?**
L'intégration continue est le job `test` : à chaque push, il installe les dépendances et lance `pytest` sur une machine de GitHub, sans accès à AWS. Le déploiement continu est le job `deploy` : il construit l'image, la pousse dans ECR, met à jour `APP_IMAGE` dans `.env`, redémarre l'application et vérifie la version. Il ne s'exécute que si `test` a réussi (`needs: test`).

**2. Pourquoi ne pas avoir collé les identifiants AWS du Learner Lab dans les secrets GitHub ?**
Ils sont temporaires et changent à chaque session : il faudrait les recopier sans cesse. Une clé stockée hors d'AWS est aussi un risque de fuite. L'exécuteur tourne sur l'instance : il utilise directement les droits du rôle `LabRole`, sans aucune clé à stocker.

**3. La dernière étape interroge `/api/health`. Que se passerait-il sans elle si le conteneur ne démarrait pas ?**
Le pipeline serait vert alors que le site est cassé : `docker compose up -d` lance le conteneur sans attendre qu'il réponde. La vérification interroge l'API jusqu'à 20 fois et exige la version du commit : sans réponse correcte, le pipeline devient rouge et on est prévenu tout de suite.

---

## Étape 4 — Lab 6 : spécialiser l'assistant

- Tâche 1 : avec `llama3.2:3b`, à la question « Quelle est l'adresse de l'École Polytechnique de Sousse ? », réponse : « Je n'ai pas de renseignements à jour sur l'École Polytechnique de Sousse. » Le modèle n'invente pas cette fois, mais ne connaît pas l'école.
- Tâche 2 : modèle de l'enseignant téléchargé (`1.9G`, signature `GGUF`).
- Tâche 3 : modèle `eps-assistant:latest` créé dans Ollama (2,0 Go).
- Tâche 4 : `.env` passé à `MODEL=eps-assistant` avec le `SYSTEM_PROMPT` de l'école. Les quatre réponses attendues sont exactes (adresse, 7 849 DT en trois tranches, cinq parcours, réponse générale sur le cloud).

**En-tête « eps-assistant · modèle prêt »** et réponses :

![Tâche 1 — réponse du modèle d'origine](captures/23-etape4-t1-modele-origine.png)

![Tâche 2 — fichiers du dossier finetune](captures/24-etape4-t2-ls-finetune.png)

![Tâche 2 — téléchargement du modèle](captures/25-etape4-t2-telechargement.png)

![Tâche 2 — vérification GGUF](captures/26-etape4-t2-verification-gguf.png)

![Tâche 3 — création du modèle dans Ollama](captures/27-etape4-t3-creer-modele.png)

![Tâche 4 — fichier .env](captures/28-etape4-t4-env.png)

![Tâche 4 — redémarrage de l'API](captures/30-etape4-t4-redemarrage.png)

![Tâche 4 — /api/health](captures/29-etape4-t4-health.png)

![Tâche 4 — eps-assistant · modèle prêt, et ses réponses](captures/31-etape4-t4-reponses-eps-assistant.png)

### Tâche 5 — Mesure du gain

**Les deux lignes de rappel :**

![Tâche 5 — rappels des deux modèles](captures/32-etape4-t5-rappels.png)

```
llama3.2:3b      rappel moyen  40.7 % · réponses à plus de 80 % : 0/5 · 3.0 tokens/s · 150 s
eps-assistant    rappel moyen 100.0 % · réponses à plus de 80 % : 5/5 · 3.0 tokens/s · 67 s
```

Rappel du modèle de base : **40,7 %**. Rappel du modèle affiné : **100 %**.

### Tâche 6 — Les limites

| Question | Réponse du modèle affiné | Réalité |
| --- | --- | --- |
| Est-ce qu'il y a un internat à l'EPS ? | « L'école propose un foyer… » | Inventé : il devait dire qu'il ne sait pas |
| Quelles sont les dates limites des tranches ? | « 15 septembre » et « 15 juin » | Faux : 31 décembre et 31 mars |
| J'ai une licence, puis-je intégrer le cycle ingénieur ? | Réponse sur le Master 1 | Hors sujet : question voisine |

![Tâche 6 — questions où le modèle invente](captures/33-etape4-t6-limites.png)

### Tâche 7 — Le pipeline garde le modèle

Exécution `ci-cd #8` lancée avec **Run workflow** (sans commit) : verte, et l'en-tête affiche toujours « eps-assistant ». Le pipeline ne remplace que `APP_IMAGE` dans `.env`.

![Tâche 7 — Run workflow](captures/34-etape4-t7-run-workflow.png)

![Tâche 7 — ci-cd #8 vert](captures/35-etape4-t7-ci-cd-8.png)

![Tâche 7 — toujours eps-assistant](captures/36-etape4-t7-modele-garde.png)

### Questions de synthèse

**1. Pourquoi évaluer sur des formulations différentes de celles de l'entraînement ?**
Pour vérifier que le modèle a compris l'information et ne se contente pas de réciter les phrases vues pendant l'entraînement. Un vrai utilisateur pose la question à sa façon.

**2. Le modèle affiné pèse 2 Go, comme le modèle de base, et répond à la même vitesse. Pourquoi ?**
LoRA a entraîné de petites matrices qui ont ensuite été fusionnées dans les poids du modèle. Le résultat a la même architecture et le même nombre de paramètres (3 milliards), compressés de la même façon (4 bits). Seules les valeurs des poids ont changé : même taille, même calcul, même vitesse.

**3. Où sont rangés le modèle et le choix du modèle ? Que se passe-t-il si la pile CloudFormation est recréée ?**
Le modèle est sur le disque de l'instance, dans le volume Docker d'Ollama. Le choix du modèle et le prompt système sont dans `/opt/llm/.env`, sur l'instance aussi. Ni dans l'image ECR, ni dans GitHub. Si la pile est recréée, la nouvelle instance repart de `llama3.2:3b` et il faut refaire le Lab 6 à la main.

**4. Les frais changeront l'an prochain. Que faudra-t-il refaire ? Quelle approche éviterait de réentraîner le modèle ?**
Il faudrait corriger les exemples, réentraîner le modèle sur GPU, le reconvertir en GGUF et le redéployer. Une recherche documentaire (RAG) l'éviterait : elle fournit au modèle le texte à jour au moment de la question, et il suffit de modifier un fichier texte.

---

## Étape 5 — Lab 7 : la recherche documentaire (RAG)

### Tâche 1 — Lecture du code (`app/main.py`)

- **Opération mathématique :** le produit scalaire entre le vecteur de la question et celui de chaque passage (`rechercher`, ligne 115). Les vecteurs étant normalisés (`normaliser`), ce produit scalaire est la similarité cosinus.
- **Où les passages sont ajoutés :** dans la route `/api/chat`, `consigne(sources)` ajoute les passages à la fin du prompt système (message de rôle `system`), placé avant la conversation.
- **Si aucun passage ne dépasse le seuil (0,45) :** la liste `sources` est vide, rien n'est ajouté ; le modèle répond avec le prompt système seul, à partir de ce qu'il sait déjà.

### Tâches 2 à 4 — Installation et recherche

- `bge-m3` installé (1,2 Go). Index : 53 passages en 38,8 s, `"rag":true`, `"embedding_pret":true`.
- « Combien coûte le cycle ingénieur ? » → passage [24] en tête (0,718).
- « Y a-t-il un club de robotique ? » → passage [43] en tête (0,634) ; le passage [44] (0,448) est écarté par le seuil.
- « Explique le cloud en une phrase. » → aucun passage au-dessus de 0,45 (0,339 au plus).

![Tâche 2 — installation de bge-m3](captures/37-etape5-t2-bge-m3.png)

![Tâche 3 — activation du RAG](captures/38-etape5-t3-activer-rag.png)

![Tâche 3 — index et /api/health](captures/39-etape5-t3-index-health.png)

![Tâche 4 — recherche sur les frais](captures/40-etape5-t4-recherche-frais.png)

![Tâche 4 — recherche sur le club de robotique](captures/41-etape5-t4-recherche-club.png)

![Tâche 4 — recherche sur le cloud](captures/42-etape5-t4-recherche-cloud.png)

### Tâche 5 — L'assistant augmenté (`llama3.2:3b` avec RAG)

| Question | Réponse | Sources |
| --- | --- | --- |
| Où se trouve l'école ? | Route Ceinture Sahloul, Entrée Kalaa Sghira, 4021 Sousse | [2] [8] [1] |
| Combien coûte le cycle ingénieur pour un étudiant tunisien ? | 7 849 DT par an, en trois tranches | [24] [23] [26] |
| Y a-t-il un club de robotique ? | Le Club Polyrobots | [43] [42] |
| Explique le cloud en une phrase. | Une réponse générale | Aucune |

**Une réponse avec sa ligne « Sources » :**

![Tâche 5 — réponses avec leurs sources](captures/43-etape5-t5-reponses-sources.png)

![Tâche 5 — réponse sur le cloud, sans source](captures/44-etape5-t5-reponses-sources-cloud.png)

### Tâche 6 — Les quatre rappels

**Sorties de `evaluer.py` :**

![Tâche 6 — llama3.2:3b avec et sans RAG](captures/45-etape5-t6-rappels-llama.png)

![Tâche 6 — eps-assistant avec et sans RAG](captures/46-etape5-t6-rappels-eps-assistant.png)

| | Sans RAG | Avec RAG |
| --- | --- | --- |
| `llama3.2:3b` (modèle d'origine) | 35,9 % (0/5) | 79,7 % (3/5) |
| `eps-assistant` (modèle affiné) | 100,0 % (5/5) | 98,9 % (5/5) |

Le RAG fait plus que doubler le rappel du modèle d'origine, sans aucun entraînement. Le modèle affiné n'en a presque pas besoin sur ces questions, qu'il a apprises mot pour mot ; le rappel l'avantage, puisqu'il compte les mots exacts de la réponse de référence. Le RAG allonge le prompt : 29 à 31 s par réponse, contre 13 à 26 s sans.

### Tâche 7 — Mise à jour sans réentraîner

- Avant : « Quand a lieu la session TEF Canada organisée à l'école ? » → aucune date (source [40] seulement).
- Ajout du thème `## Événements` à la fin de `app/connaissances.md` (commit `24c422c`), pipeline vert.
- Après : « Le 14 novembre 2026, de 8 h à 16 h. », source **[54] Événements (0,72)**.

**La réponse sur la session TEF après le commit :**

![Tâche 7 — avant la modification](captures/47-etape5-t7-tef-avant.png)

![Tâche 7 — commit de connaissances.md, pipeline vert](captures/48-etape5-t7-actions-commit.png)

![Tâche 7 — après : source [54] Événements](captures/49-etape5-t7-tef-apres.png)

### Questions de synthèse

**1. Comparez le fine-tuning du Lab 6 et le RAG : que faut-il refaire quand les frais changent ? Lequel des deux permet de citer ses sources ?**
Avec le fine-tuning, il faut corriger les exemples, réentraîner sur GPU, reconvertir et redéployer. Avec le RAG, il suffit de modifier `connaissances.md` et de faire un commit, comme pour la session TEF. Seul le RAG cite ses sources, parce qu'il sait quels passages il a donnés au modèle.

**2. À quoi sert le seuil de 0,45 ? Que se passerait-il avec un seuil de 0 ? Avec un seuil de 0,9 ?**
Il écarte les passages trop éloignés de la question. Avec 0, les trois passages les plus proches seraient toujours envoyés, même hors sujet, et pourraient égarer le modèle (pour le cloud, il recevrait les certifications ou l'adresse e-mail). Avec 0,9, presque aucun passage ne passerait (le meilleur score observé était 0,82) : le RAG serait comme désactivé.

**3. Que se passe-t-il si l'on demande « Combien coûte le cycle ingénieur ? », puis « Et pour un étudiant étranger ? » ? Comment l'améliorer ?**
L'application ne cherche qu'avec la dernière question, qui ne contient ni « frais » ni « cycle ingénieur » : la recherche risque de ne pas trouver le passage sur les frais des étudiants internationaux. On peut chercher avec les dernières questions réunies, ou faire réécrire la question en phrase complète avant la recherche.

**4. « Est-ce qu'il y a un internat à l'EPS ? » : aucun passage n'en parle, et pourtant le modèle peut inventer. Pourquoi la consigne ne suffit-elle pas ?**
Aucun passage ne dépasse le seuil, donc la consigne (« si les informations ne contiennent pas la réponse, dis que tu ne sais pas ») n'est même pas ajoutée au prompt : elle n'est envoyée qu'avec des passages (`if sources:`). Et même présente, ce n'est qu'une phrase, qu'un petit modèle de 3 milliards de paramètres ne respecte pas toujours.

---

## Évaluation 1 — Registre de modèles et déploiement par le pipeline

### Partie 1 — Le registre de modèles

Bucket S3 `llm-lab-modeles-324476822405` créé en `us-east-1`, avec le versionnage activé.

**Sortie de `get-bucket-versioning`** (`"Status": "Enabled"`) :

![Partie 1 — registre S3 avec versionnage](captures/50-eval1-p1-versioning.png)

### Partie 2 — Publier la version v1

- Modèle de l'école téléchargé sur l'instance (1,87 Go en 14 s).
- Empreinte SHA-256 : `08cf3dd18ab37ae4392fb490059ac1f1e30cf8935749f8a8d4a341b1cbf86d36`, identique à celle attendue.
- Publié dans `s3://llm-lab-modeles-324476822405/eps-assistant/v1/model.gguf` (schéma `NOM/VERSION/model.gguf`), puis copie locale supprimée.

**Sortie de `aws s3 ls`** :

![Partie 2 — v1 dans le registre](captures/51-eval1-p2-s3-ls.png)

```
2026-12-30 16:30:48    1.9 GiB eps-assistant/v1/model.gguf
```

### Partie 3 — Décrire le modèle dans le dépôt

Fichier `deploy/modele.env` créé (commit `33b78d8`) : `MODEL_NOM=eps-assistant`, `MODEL_VERSION=v1`, `MODEL_S3`, `MODEL_SHA256` et `SYSTEM_PROMPT`. Le fichier du modèle (2 Go) n'est pas dans Git : le dépôt ne contient que sa description.

Remarque : les exécutions #16 à #19 sont restées bloquées en « Waiting for a runner to pick up this job... » (machine `ubuntu-latest` de GitHub), après l'incident GitHub Actions du 30 décembre 2026. Elles ont été annulées ; l'exécution #20 contient tous ces commits.

### Partie 4 — Le script de déploiement

Fichier `deploy/deployer_modele.sh` créé (commit `f8ae41e`).

**1. Pourquoi le script ne télécharge-t-il rien quand le modèle est déjà dans Ollama ? Qu'est-ce que cela apporte pour un retour en arrière ?**
Le script vérifie d'abord avec `ollama list` si `eps-assistant:v1` (nom + version) est déjà présent dans Ollama. Si oui, il saute le téléchargement (2 Go), la vérification et la création, et passe directement à la bascule du `.env`. Pour un retour en arrière, l'ancienne version est encore dans Ollama : revenir à v1 revient seulement à modifier `MODEL=` dans le `.env` et à redémarrer l'application. Le retour en arrière est donc presque instantané (quelques secondes au lieu de plusieurs minutes), sans trafic S3.

**2. Que se passe-t-il si `MODEL_SHA256` ne correspond pas au fichier téléchargé ? Le `.env` est-il modifié ?**
`sha256sum -c` échoue. Le script supprime le fichier téléchargé, affiche « Empreinte différente : fichier corrompu, ou MODEL_SHA256 faux. Déploiement annulé. » et s'arrête avec `exit 1`. Le job `deploy` passe au rouge. Le `.env` n'est pas modifié, car la bascule (les `sed`) se trouve après la vérification et n'est jamais atteinte. L'application continue donc de tourner avec l'ancien modèle, qui est sain.

**3. Le modèle est créé sous le nom `eps-assistant:v1`, et non `eps-assistant`. Pourquoi est-ce utile ?**
Avec la version dans le nom (le « tag » `:v1`), plusieurs versions peuvent coexister dans Ollama (`eps-assistant:v1`, `eps-assistant:v2`, …) sans s'écraser. On sait exactement quelle version tourne : `MODEL=eps-assistant:v1` dans le `.env` et dans `/api/health`. Le test « déjà présent ? » se fait version par version. Et le retour en arrière consiste juste à changer de nom, sans rien retélécharger. Avec un nom unique `eps-assistant`, chaque nouvelle version remplacerait la précédente.

### Partie 5 — Brancher le script dans le pipeline

`.github/workflows/ci-cd.yml` remplacé (commit `507f976`) : nouvelle étape « Déployer le modèle décrit dans deploy/modele.env » (`bash deploy/deployer_modele.sh`), et vérification qui contrôle la version **et** le modèle en service.

*(à compléter quand l'exécution #20 est verte)*

**L'étape « Déployer le modèle » dépliée :**

![Partie 5 — étape Déployer le modèle](captures/52-eval1-p5-deployer-modele.png)

**L'en-tête « eps-assistant:v1 · modèle prêt » :**

![Partie 5 — en-tête eps-assistant:v1](captures/53-eval1-p5-entete-v1.png)

## Évaluation 2 — Une version v2, et le retour arrière

*(à compléter : parties 6 et 7)*

## Évaluation 3 — Interface et questions

*(à compléter : parties 8 et 9)*

## Bonus

*(à compléter)*
