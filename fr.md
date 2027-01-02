# Aegis : tes données

[English](en.md) · [Conditions d'utilisation](terms-fr.md)

Aegis est un bot Discord gratuit pour administrer un serveur. Il n'a aucun lien avec Discord.

*Mis à jour le 2 janvier 2027.*

## Ce que le bot garde

- **Les réglages de chaque serveur** : la langue, les salons et les rôles choisis.
- **Les messages libres** : leur texte, leur image s'il y en a une, et les rôles à prévenir.
- **Le règlement du serveur** : son texte et, s'il y en a une, son image.
- **Les panneaux de rôles** : leur texte, leur image s'il y en a une, et les rôles proposés.
- **Les vocaux ouverts par le bot** : l'identifiant de leur propriétaire, effacé avec le vocal.
- **Les membres du serveur, seulement si le message de départ est activé** : leur identifiant et leur date d'arrivée, pour annoncer un départ manqué pendant une panne. Effacés quand la personne part, ou quand le message de départ est désactivé.
- **Les tickets** : l'identifiant de la personne qui l'a ouvert et le sujet choisi, effacés avec le salon. Ce qui y est écrit reste sur Discord, le bot n'en garde rien.
- **Qui est en vocal, seulement si le serveur note le vocal** : l'identifiant de la personne, le salon et l'heure d'entrée, effacés à la sortie.
- **Les sanctions données avec `/mod`** : l'identifiant de la personne et celui du responsable, la sanction, la raison et la date. Gardées un an. Un bannissement temporaire garde aussi sa date de fin, effacée quand il se termine.
- **Les bots surveillés, si le serveur en a choisi** : leur identifiant et l'heure de leur panne, effacée à leur retour.
- **Les annonces écrites avec `/mod`** : le texte des 25 dernières, pour pouvoir les corriger. Effacé avec l'annonce. Le journal du serveur en garde l'ancien texte quand elles sont corrigées.
- **Les sondages en cours** : la question, les choix, et qui a voté quoi. Effacés quand le sondage se termine ou s'annule : le message ne garde que le nombre de voix.
- **Les suggestions** : le texte, l'identifiant de la personne qui l'a écrite, et qui a voté pour ou contre. Les votes s'effacent dès que l'équipe répond, le reste quand la suggestion est refusée, faite ou supprimée. Le message garde l'auteur, la réponse et les totaux.
- **Les signalements en attente, si le serveur les a allumés** : l'identifiant de la personne qui signale et celui de l'auteur du message, la raison, et le début du message signalé. Effacés dès que l'équipe répond. Le message posté dans le salon de l'équipe garde tout cela et la réponse.
- **Les salons fermés avec `/mod`** : leurs droits d'avant et la raison, effacés à la réouverture.
- **Les rôles donnés d'office, si le serveur s'en sert** : l'identifiant de la personne et le rôle, pour ne pas le lui redonner si elle l'enlève. Effacés quand elle quitte le serveur.
- **Les micros coupés par le bot dans un vocal** : l'identifiant des personnes, effacé quand leur micro leur est rendu.
- **Les messages de bienvenue et de départ** : leur texte et, s'il y en a une, leur image.

Quand tu acceptes un règlement, le bot te donne un rôle. Un bouton de rôle te le donne ou te le reprend. Le bot ne garde aucune liste des personnes qui ont accepté ou pris un rôle avec un bouton.

Si un serveur a un journal, le bot lit les messages de ses salons pour y noter ceux qui sont modifiés ou supprimés. Les derniers messages restent dans sa mémoire vive, jamais dans sa base, et disparaissent quand il s'arrête. Il y garde aussi les dernières lignes du journal : si quelqu'un d'autre que le propriétaire du serveur en efface une, le bot la remet. Ceux des tickets ne sont jamais repris dans le journal. Quand un responsable efface des messages avec `/mod`, le bot relit les derniers du salon, et le journal peut en reprendre le début.

Discord envoie aussi au bot le statut (en ligne ou non) et l'activité des membres. Il ne regarde que les bots que le serveur lui demande de surveiller : le reste est ignoré et n'est jamais gardé.

## Qui peut le voir

- Tes réponses du bot sont visibles par toi seul.
- Personne ne voit dans Discord qui a voté quoi, ni pour un sondage ni pour une suggestion : seuls les totaux s'affichent.
- Une suggestion est publiée avec le nom de la personne qui l'a écrite. Un fil de discussion peut s'ouvrir dessous : le bot n'en garde rien.
- Un signalement se lit dans un salon réservé à l'équipe du serveur, avec le nom de la personne qui signale. L'auteur du message signalé n'est pas prévenu.
- Les sanctions d'une personne se lisent avec `/mod`, par les administrateurs du serveur et les rôles qu'ils ont choisis. La raison est aussi écrite dans les logs du serveur, chez Discord.
- Si un serveur a choisi un salon pour le journal du bot, ceux qui voient ce salon y lisent qui a accepté le règlement, qui a pris ou rendu un rôle, à qui le staff en a donné ou retiré un, qui a créé un vocal ou en a banni quelqu'un, et qui a changé un réglage. Selon ce que le serveur a choisi, ils y lisent aussi les arrivées et les départs avec l'âge du compte, les messages modifiés ou supprimés, les pseudos et rôles changés, les sanctions et leur raison, les changements de salons et de droits, et les passages en vocal.
- Si un serveur a installé la sauvegarde, une copie est postée au plus une fois par jour dans un de ses salons privés. Elle peut contenir les comptes bannis avec la raison, les salons, rôles et droits, l'identifiant, le nom et les rôles des membres, les réglages du bot et les sanctions. Le bot refuse un salon visible par d'autres que les administrateurs. Ni la liste des bannis ni celle des membres ne sont gardées dans la base du bot.
- Le propriétaire du bot a accès à la base, pour l'entretien et les pannes. Il voit aussi quels serveurs utilisent le bot, et le nom de qui publie ou retire un règlement ou un panneau de rôles, ou change la langue.

Rien n'est vendu et rien ne sert à de la publicité.

## Combien de temps

| Donnée | Durée |
| --- | --- |
| Règlement, messages libres et panneaux de rôles | Jusqu'à « Retirer » dans `/config` |
| Réglages d'un serveur, règlement compris | 30 jours après le départ du bot |
| Sanctions | Un an, ou 30 jours après le départ du bot ; un avertissement peut être retiré avant |
| Annonces | Les 25 dernières, jusqu'à « Retirer » |
| Votes d'un sondage | Jusqu'à sa fin |
| Suggestions et leurs votes | Votes : jusqu'à la réponse. Suggestion : jusqu'à ce qu'elle soit refusée, faite ou supprimée |
| Signalements | Jusqu'à la réponse de l'équipe |
| Rôles donnés d'office | Jusqu'au départ de la personne |
| Copies de secours du bot | Les 30 dernières |
| Sauvegardes d'un serveur, dans son salon | Les 30 dernières, un an au plus ; la dernière reste. Après « Retirer », un responsable efface celles déjà postées |
| Messages des journaux | Jusqu'à ce qu'un responsable les efface |

## Effacer tes données

Un administrateur efface le règlement, les messages libres et les panneaux de rôles avec « Retirer », dans `/config`. Pour le reste ou pour une question, écris dans l'onglet [Issues](https://github.com/TraffyOFF/Aegis-privacy/issues) de cette page. Il est public : n'y mets rien de personnel.

## Les autres services

- **Discord** : le bot fonctionne dessus, avec [ses propres règles](https://discord.com/privacy). Aucune donnée n'est envoyée ailleurs.
