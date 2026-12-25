# Journal des versions

Ce journal ne liste que les nouveautés et corrections visibles par un foyer ou un administrateur de stillfox.
Format : [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) ; numérotation : [SemVer](https://semver.org/lang/fr/).

**Gestes à faire avant une mise à jour.** Quand une version demande un geste à la main (une modification du `Caddyfile`, d'un
fichier `docker-compose.override.yml`…), sa section porte, avant « Ajouté » et « Corrigé », un titre de niveau 3 qui s'écrit
exactement `### À faire avant la mise à jour`, suivi d'une liste d'actions, une par ligne. `stillfox.sh mettre-a-jour` lit
les sections des versions comprises entre celle en service (exclue) et celle visée (incluse) : s'il y trouve ce titre, il
affiche les notes et s'arrête sans rien couper, jusqu'à ce qu'on le relance avec `--gestes-faits`. Exemple, à ne pas recopier
tel quel : un titre `## [0.9.0] - date`, puis `### À faire avant la mise à jour` et `- Ajoutez telle ligne au Caddyfile.`

## [0.9.4] - 2026-12-25

La version publiée avant celle-ci est la 0.9.0 : la mise à jour apporte aussi les 0.9.1, 0.9.2 et 0.9.3, détaillées plus
bas. En bref : l'import accepte les télécommandes à appui prolongé et demande sur quel site est la centrale ; la caméra
Myfox HD s'ajoute, se règle et se regarde en direct, avec ses enregistrements ; les alertes peuvent partir par SMS Free
Mobile ; les listes se trient et se cherchent ; les appareils sont mieux reconnus ; chaque caméra suit son site et
l'interrupteur « Caméras » ouvre leur service.

Le fichier `docker-compose.yml` permet désormais les interrupteurs « Ordres réels », « Caméras » et « Nouveaux
appareils », éteints au départ : un administrateur les allume dans Administration > Interrupteurs. Il n'ouvre ni les
prises DIO, ni l'écriture des scénarios dans la centrale, ni le chauffage, ni les volets : ce qui suit sur ces sujets n'y
est pas utilisable. Tout ce qui écrit sur myfox.me demande l'interrupteur « Écritures sur myfox.me », éteint au départ.

### Ajouté

- **Page « Caméras »** dans « Mon système » : vos caméras, celles qui attendent leur adresse MAC et la caméra inconnue
  proposée. Une corbeille supprime une caméra, même centrale absente ou en mode relais. L'administrateur peut aussi la
  supprimer depuis la fiche du foyer.
- **Enregistrements des caméras** : chacun dit de quelle caméra il vient. Ils se lisent et se téléchargent, et restent
  dans la médiathèque jusqu'à leur expiration même quand la caméra est supprimée.
- **Supprimer un appareil en mode local** : le titulaire retire un appareil, un à la fois, après confirmation
  (interrupteur « Ordres réels »). Le retrait des prises DIO reste fermé avec le fichier fourni.
- **Reprise depuis myfox.me** : après l'import, vous choisissez les appareils et les scénarios à reprendre, et le compte
  rendu dit pour chacun ce qui s'est passé. Les simulations de présence actives et les scénarios « sur niveau » sont
  repris. L'import lit le déclencheur, les conditions et les actions de vos scénarios sans rien y enregistrer.
- **Mettre à jour la reconnaissance** : 24 heures après le rattachement de la centrale, Stillfox peut relire votre compte
  myfox.me, sans rien y écrire, pour retrouver des appareils et des scénarios, à confirmer par vous.
- **Sirènes sans numéro** : Stillfox propose un numéro quand leurs réglages les distinguent, et vous pouvez départager
  deux sirènes identiques en changeant un réglage sur myfox.me.
- **Détecteurs** : l'historique nomme les alarmes d'incendie, d'inondation et de décongélation ; une alarme aide à
  retrouver le numéro d'un détecteur ; la fiche du détecteur de congélateur affiche sa dernière température.
- **Actions sur myfox.me** : régler un appareil, un contact ou une notification, essayer un scénario ou le niveau
  d'alarme, renommer le site, lire ce que myfox.me sait de votre site, commander, ajouter ou supprimer. Ces actions sont
  **fermées à la livraison**, et s'ouvrent une à une après un essai réussi.
- **Nouveaux types à l'ajout d'un appareil** : sirène extérieure, détecteur de fumée, clavier et télécommande 2 boutons
  sont préparés mais **grisés** (« Pas encore essayé ») tant que l'administrateur ne les a pas ouverts à l'essai depuis
  l'administration.
- **Messages de l'administrateur** : un bandeau sur la page d'accueil des comptes choisis, avec « J'ai lu » quand une
  lecture est attendue, et un e-mail en option. À chaque nouvelle version, un bandeau des nouveautés est préparé :
  l'administrateur le relit avant de le publier.
- **Applications personnelles** : plusieurs par compte, chacune en accès complet ou limité à la lecture d'un seul site
  (protection et températures), pour relier un outil domotique sans lui donner le droit de commander.
- **Identifiants myfox.me** : enregistrés une seule fois pour 1, 3 ou 7 jours, ils servent à la reconnaissance, à la
  reprise des scénarios et aux actions, et s'effacent d'un geste.
- **Administration** : la place totale des enregistrements de tous les foyers est bornée (20 Gio par défaut) ; le journal
  technique se filtre par foyer et par site et dit pourquoi un courriel n'est pas parti ou pourquoi un direct a échoué ;
  l'adresse donnée aux téléphones se règle dans « Applications tierces ».
- **Scénarios** : avec les prises DIO et l'écriture des scénarios ouvertes sur le serveur (le fichier fourni les laisse
  fermées), l'ajout d'une prise DIO est guidé pas à pas et la simulation de présence se crée, se modifie et se supprime
  avec l'assistant.

### Modifié

- Ajout d'un IntelliTAG : images des types d'ouvrants, passage à la suite dès que la centrale confirme le calibrage, et
  avertissement avant d'accepter un IntelliTAG annoncé qu'il faudra calibrer.
- Un réglage marqué « inconnu » peut être choisi puis enregistré.
- Scénarios sur téléphone : « Annuler » et « Enregistrer » à chaque étape, choix d'une heure pour plusieurs jours d'un
  toucher, et « Dupliquer » depuis la liste.
- Administration : « Comptes » et « Centrales rattachées » se trient, se filtrent et se cherchent.
- Un numéro d'appareil déduit par élimination n'est plus coché d'avance.
- Une application limitée est retirée quand le mot de passe change, et un compte administrateur ne peut plus créer
  d'application en accès complet.
- L'historique dit quel appareil a été ajouté, avec son type et son nom.
- Quand myfox.me est en panne, la connexion est réessayée toute seule. Un mot de passe n'est jamais renvoyé après un
  refus.

### Corrigé

- Les alarmes et les changements de protection ne sont plus perdus quand beaucoup arrivent en même temps, et un foyer
  bavard n'écarte plus ceux des autres.
- Un appareil ajouté dans Stillfox envoie de nouveau ses alertes par e-mail ; ceux déjà touchés sont rattrapés à la mise
  à jour.
- Un IntelliTAG ajouté dans Stillfox a ses réglages : température, décalage et affichage à l'accueil.
- La reprise d'un scénario ne perd plus ses appareils, son délai ni le scénario qu'il enchaîne ; en cas de doute, rien
  n'est enregistré, et un envoi non vérifié est dit comme tel.
- Une prise neuve n'est plus commandée par un scénario écrit pour une prise retirée : un tel scénario est à reprendre ou à
  réenregistrer avant d'être lancé.
- Une prise qui a perdu son numéro peut être supprimée.
- Après un import myfox.me, un site n'a plus deux centrales et une centrale connectée n'est plus dite « non connectée ».
- L'import lit les appareils d'un compte Evology sur le site Evology, et une page refusée est signalée au lieu de faire
  proposer le retrait d'appareils.
- Un redémarrage du serveur ne déconnecte plus les comptes connectés avec Google.
- Sur une installation locale, une caméra du même réseau que le serveur est détectée et peut être ajoutée.
- Caméras partagées à une même adresse : un titulaire n'en obtient plus une par sa seule adresse MAC. Un ancien
  enregistrement dont le site ne peut pas être établi n'est plus lisible.
- Une caméra suspendue par l'administrateur ne peut plus être retirée puis rajoutée par le titulaire.
- Journal des trames : les mots de passe ne sont plus lisibles que par le titulaire du foyer et l'administrateur.
- Après une déconnexion ou un changement de compte, « Précédent » ne réaffiche plus les pages de l'ancien compte.
- Un redémarrage de la centrale est signalé dans les alertes et l'historique.
- Après la modification d'un scénario, « Terminer » ramène à la liste.
- Le code d'association d'un téléphone s'affiche même si l'adresse de l'API manquait à l'installation.

## [0.9.3] - 2026-12-21

### Ajouté

- **Actions sur myfox.me** : l'administrateur règle le nombre de séances qu'un foyer peut lancer en 24 heures (6 par
  défaut) et voit les séances de chaque foyer. Au plafond, l'écran indique le nombre et l'heure où une séance se libère.
- **Interrupteur « Caméras »** (Administration, Interrupteurs), éteint par défaut : il ouvre ou ferme la photo, le direct,
  les enregistrements et les réglages des caméras en mode local. Il n'est utilisable que si le serveur est lancé avec
  l'option `--camera-local`, que le fichier `docker-compose.yml` fourni n'active pas.
- **Vos caméras** : dans « Reconnaître mes appareils », une caméra vue depuis l'adresse de votre foyer vous est proposée ;
  vous la nommez et l'ajoutez, ou répondez que ce n'est pas la vôtre.
- **Administration des caméras** (fiche d'un compte, onglet « Caméras ») : accepter une caméra en attente, la suspendre et
  la réactiver sans perdre son historique, l'autoriser d'avance par son adresse MAC, la lier à son appareil.

### Modifié

- Chaque caméra suit le mode de son site, et un site peut en avoir plusieurs. Après la mise à jour, une caméra dont le site
  ne peut pas être déterminé est mise « en attente » : l'administrateur la réactive. Ses photos et enregistrements sont
  conservés.
- Retirer une caméra de la centrale conserve son historique.
- La carte « Caméras » indique l'état de chaque caméra, et chaque refus dit quoi faire.

### Corrigé

- Deux caméras sur un même site sont distinguées ; si rien ne permet de savoir laquelle est laquelle, l'administrateur
  les lie à leur appareil.
- Une adresse partagée par plusieurs foyers ne propose plus ses caméras à aucun d'eux.
- Aide : le calcul du mot de passe d'origine d'une caméra se trouve dans les « Questions fréquentes », et le lien de la
  carte « Caméras » y mène directement.

## [0.9.2] - 2026-12-19

Le fichier `docker-compose.yml` fourni avec cette version ne porte ni `--orders` ni `--camera-local` : les ordres à la
centrale (ajout et suppression d'une caméra, commande des prises, chauffage) et le service des caméras (photo, direct,
enregistrements, réglages) décrits ci-dessous n'y sont pas utilisables.

### Ajouté

- **Caméra Myfox HD** : ajoutez une caméra depuis stillfox (nom et adresse MAC de l'étiquette), réglez-la (définition, vie
  privée, vision de nuit, sensibilité, détection, son, délai et modes d'envoi par niveau de protection) et dessinez sa zone
  de détection sur une grille. Elle se supprime après confirmation. L'enregistrement des réglages dit si la caméra les a
  acceptés.
- **Direct d'une caméra** : l'icône « Voir en direct » de la carte « Caméras » ouvre l'image de la caméra dans une fenêtre
  (en mode local, pour qui a le droit d'écrire). Un bouton enregistre le direct (60 secondes au plus) et le son se coupe
  d'un bouton.
- **Enregistrements** : la liste des enregistrements du foyer se lit et se règle (conservation de 1, 7 ou 30 jours, 2 Go
  au plus par foyer) ; le titulaire peut en supprimer. Une alarme de caméra peut lancer un enregistrement de 100 secondes
  (option désactivée par défaut).
- **Alertes par SMS Free Mobile** : chaque contact abonné Free Mobile peut enregistrer son identifiant et la clé de l'option
  « Notifications par SMS », avec un bouton d'essai. 10 SMS par heure et par contact au plus.
- **Reconnaître mes appareils** : un appareil annoncé par la centrale sans que vous ayez lancé d'ajout vous est proposé, et
  vous l'acceptez ou le refusez. Les numéros d'appareils manquants sont déduits quand les relevés le permettent, à
  confirmer d'un clic. Les détecteurs de fumée, de monoxyde, d'inondation et de congélateur se reconnaissent aussi, avec un
  avertissement : les déclencher peut lancer une vraie alerte.
- **Après un import** : l'étape « Bilan » propose les appareils que l'import n'a pas relus, que vous retirez un par un
  (rien n'est coché d'avance) ; une section « Appareils retirés » permet de les remettre en service.
- **Prises DIO et modules encastrables** : les modules encastrables se commandent comme des prises DIO ; une prise d'un
  autre modèle annoncée pendant l'écoute vous est signalée sans faire échouer l'ajout ; le numéro de chaque prise est écrit
  pour que son ON/OFF fonctionne.
- **Chauffage** : une chaudière se met en marche et s'arrête depuis stillfox ; l'écran avertit qu'un radiateur à fil
  pilote peut ne pas suivre ce mode.
- **Médiathèque** : une photo s'ouvre en grand, avec flèches et fermeture par Échap ; le titulaire du foyer peut supprimer
  des images, une à une ou par sélection.
- **Tableaux** : contacts d'alerte, badges, journaux et listes de l'administration se trient par colonne, se recherchent,
  ont des colonnes à largeur réglable et se présentent en cartes sur téléphone. Les journaux se trient sur leur contenu
  entier.
- **Aide** : un guide « Je débute : passer de myfox.me à stillfox, étape par étape », une entrée sur la passerelle (mode
  relais, mode local) et un bloc qui retrouve le mot de passe d'origine d'une caméra à partir de son adresse MAC (calculé
  dans votre navigateur, rien n'est envoyé).
- **Alertes** : la perte radio d'un appareil n'est annoncée qu'une fois par 18 heures ; un avis « Appareil retrouvé »
  signale son retour ; « Mes alertes » avertit quand aucun contact ne peut recevoir les alertes.
- **Webhook** : le message gagne des champs (identifiant, incident, appareil, protection, détail d'une intrusion).
- **Sauvegardes** : la clé de sauvegarde est créée à l'installation et montrée une seule fois, à noter pour restaurer sur
  une autre machine.
- **Journal technique** : conservé hors des conteneurs, pendant 14 jours au lieu de 7.
- **Scénarios** : un scénario supprimé sur myfox.me peut être retiré de stillfox ; les scénarios lancés par appui long d'une
  télécommande gardent leur nom après un import.

### Corrigé

- Les réglages d'un appareil gardent les alertes SMS et le délai de chaque niveau, et l'écran dit si la centrale n'a pas
  confirmé l'enregistrement.
- Le vidage d'une centrale va plus vite (246 ordres au lieu de 278) et compare le nom retapé sans les espaces autour.
- La liaison d'une caméra n'est plus coupée à tort tant qu'elle parle ; le foyer d'une caméra à adresse partagée se choisit.
- Un foyer dont l'identifiant n'est pas une adresse électronique peut enregistrer « Mon compte ».
- Une centrale muette depuis 15 minutes s'affiche « absente » dans l'administration, et une erreur dans une section ne
  fait plus tomber la page.
- Fenêtres d'ajout d'appareil lisibles en thème sombre ; cartes des écrans d'entrée sans débordement sur téléphone.
- Une centrale attendue par le titulaire d'un autre foyer n'est plus liée ailleurs sans avertissement.

## [0.9.1] - 2026-12-16

### Corrigé

- L'import d'un foyer accepte maintenant une télécommande réglée pour lancer un scénario par un appui prolongé : il
  n'est plus refusé à cause d'elle.
- À la fin d'un import, quand la centrale attend d'être rattachée et que le foyer compte plusieurs sites, l'écran
  demande « Sur quel site est votre centrale ? » : chaque site est affiché avec son nombre d'appareils, et rien n'est
  rattaché sans votre confirmation. Avec un seul site, aucune question n'est posée.

## [0.9.0] - 2026-12-12

### Sécurité

- Les courriels d'alerte portant des noms d'appareils ne peuvent plus servir à injecter des commandes ou des en-têtes
  dans l'envoi du courriel : la bibliothèque d'envoi est mise à jour.
- Certaines écritures vers myfox.me (recalibrage d'un IntelliTAG, désactivation de l'autoprotection de la sirène
  extérieure, demande de photo à une caméra) partaient même quand les écritures étaient fermées sur le serveur ; elles
  respectent maintenant ce réglage, et une action inconnue est refusée au lieu d'être autorisée.
- La liste des actions interdites sur myfox.me est désormais unique et vérifiée à l'identique partout.
- Une plage d'adresses réservée de plus est refusée comme adresse publique de la centrale.
- La raison saisie pour une prise de contrôle d'un compte refuse les caractères invisibles ou de réécriture de sens, avec
  un message clair.
- Le journal des erreurs du navigateur ne peut plus voir son plafond horaire contourné par une inondation d'adresses.
- Les fichiers d'alertes de remplacement de la passerelle sont créés en lecture réservée à leur propriétaire.
- Le déploiement refuse de copier la base si un de ses fichiers est remplacé par un lien ou un fichier inattendu.

### Ajouté

- Capteur TAG simple : il s'ajoute depuis le site, comme sur myfox.me, sans calibrage. Il n'est plus à déclarer comme
  un IntelliTAG, et un TAG simple annoncé hors appairage est créé sous son propre modèle.
- Ajout d'une prise DIO en mode local : si la centrale n'a rien envoyé depuis sa dernière connexion, elle n'annonce pas
  le nouvel appareil ; l'écran d'attente le dit au lieu de laisser attendre sans explication.
- Reprise depuis myfox.me : les scénarios périodiques actifs se reprennent, même avec plusieurs horaires le même jour
  (quatre au plus). La simulation de présence reste exclue.
- Reprise après un import : vous cochez vous-même, un par un, les scénarios à réenregistrer sur myfox.me, et l'écran dit
  combien de réenregistrements réels votre « oui » déclenche (64 au plus). Les scénarios apportés par un premier import
  se reprennent ensuite depuis « Mes scénarios ».
- Tableaux du site : colonnes à la largeur de leur contenu et réglables à la souris ou au clavier (réglage mémorisé),
  tri sur chaque colonne, recherche sans casse ni accents (une adresse MAC se trouve sans ses deux-points), et affichage
  en cartes sur petit écran.
- Mes alertes : un avertissement s'affiche quand aucun contact ne peut recevoir les alertes (seulement un numéro de SMS
  ou d'appel vocal, que stillfox n'envoie pas), avec la marche à suivre pour les recevoir par Pushover.
- Journal des trames : l'appel d'un scénario par la centrale se lit « scénario N exécuté » ou « retour du scénario N ».

### Modifié

- Vidage d'une centrale : le titulaire du site ne tape plus de mot de passe, il retape le nom du site ; un nom faux est
  refusé avant tout ordre à la centrale. L'administrateur global qui n'est pas titulaire garde son mot de passe.
- Le journal des alertes, les alertes d'un contact, les notifications du niveau de protection, le vidage, le rapport
  d'import, la liste du pare-feu, le relevé des températures et d'autres écrans passent au tableau commun. Dans le
  journal des alertes, le tri et la recherche ne portent que sur les alertes chargées, ce que dit une phrase sous le
  tableau ; la liste du pare-feu gagne les colonnes « Site », « Foyer » et « Titulaire ».
- Réglages d'un appareil, « Mode d'envoi » : une infobulle précise que les cases SMS et Appel vocal autorisent la
  notification Pushover, et qu'aucun SMS ni appel vocal n'est envoyé.
- Journal d'administration : le texte de fin de fenêtre ne parle plus de refus quand il n'y en a pas eu.
- Déploiement : la coupure de service lors d'une mise à jour est raccourcie (objectif : moins de 30 secondes) ; un échec
  de la sauvegarde ou de son contrôle après le retour du service ne coupe plus rien et est signalé.

### Corrigé

- Vidage d'une centrale : à la fin, les appareils du site (prises DIO comprises) sont aussi retirés de stillfox, au lieu
  de rester listés comme « importés de myfox.me » et impossibles à supprimer. Ceux des vidages déjà terminés et non
  réappairés depuis sont retirés de même. L'écran annonce ce retrait, rappelle qu'un appareil retiré peut être
  réappairé par l'ajout normal et signale qu'un scénario sans réponse reste actif dans la centrale.
- Vidage : l'écran dit « Le nom ne correspond pas » puis « Nom correct » au lieu d'un bouton grisé sans raison, et le
  navigateur ne remplit plus ce champ avec une adresse électronique. Un nom retapé vide est refusé.
- Reprise des scénarios : les conditions posées par la page de myfox.me (niveau « partiel », plage horaire) ne sont plus
  perdues, le niveau de sécurité d'une action n'est plus envoyé en double, et une page dont les actions ou le
  déclencheur ne sont pas lisibles est refusée au lieu d'être réenregistrée incomplète.
- TAG simples classés par erreur en IntelliTAG lors de l'appairage : ils repassent au modèle « Capteur TAG », sans
  calibrage à faire, et gardent leur nom.
- Fin d'une alarme inondation ou panne de congélateur : elle n'est annoncée qu'aux contacts qui ont reçu le début, dans
  les 24 heures. Une fin tardive est seulement inscrite au journal des alertes. Un redémarrage du serveur entre le début
  et la fin n'efface plus rien, et une horloge de centrale décalée ne fausse plus ce délai.
- L'ouverture d'un tag ne donne plus d'alerte quand la protection est désarmée et que le tag vient d'être recalibré ou
  appairé ; armée, elle alerte toujours.
- Une copie ancienne d'une pression de détresse n'est plus renvoyée comme un nouvel appel.
- Piles : un changement de piles à 100 % est pris en compte au lieu d'être pris pour une valeur de démarrage.
- Courriels d'alerte : le détecteur de mouvement est nommé comme le fait myfox.me.
- Voyant « Secteur » : il indique secteur ou batterie d'après la dernière information de la centrale, au lieu de rester
  « État inconnu ».
- Une annonce d'appareil n'est plus perdue quand la centrale envoie une date fausse après un redémarrage (neuf prises DIO
  sur neuf perdues dans un cas réel). Deux copies de la même annonce ne créent qu'un appareil.
- Appairage : l'annonce d'une DIO d'un autre modèle que celui écouté ne fait plus échouer la séance, qui continue
  d'attendre son appareil.
- Historique : l'exécution inverse d'un scénario est notée « Lancement du scénario inverse de « nom » » au lieu d'un
  second lancement anonyme.
- Mes sites : la fiche d'un site sans statut s'ouvre et son adresse est modifiable ; Mon compte affiche l'adresse
  électronique d'un foyer créé sur stillfox.
- « Relier ma centrale » mène à l'étape 3 du parcours « Ajouter un site » pour le site existant, sans créer de second
  site, et l'alerte « Redirection DNS à faire » reste affichée aux étapes 3 et 4.
- Administration : une erreur dans une section n'abat plus toute la page ; la section touchée propose de réessayer et
  le reste reste utilisable.
- Un ordre de groupe renvoyé alors que le premier attend encore la réponse de la centrale est refusé au lieu d'être
  envoyé deux fois.
- Caméras : une adresse déclarée par deux foyers ne déplace plus l'adresse d'une caméra relayée ; les photos sont
  limitées par un budget global de disque, les plus anciennes partant d'abord.
- L'installation de la version 0.7.0 pouvait échouer sur Linux à cause d'un format d'empreintes refusé ; les versions
  suivantes sortent au bon format.

## [0.8.1] - 2026-12-07

### Sécurité

- Une faille de l'analyse JSON pouvait faire tomber le serveur sur une requête forgée ; elle est corrigée par une
  montée de dépendance.

### Corrigé

- Administration, pare-feu : l'écran de la liste du pare-feu ne s'affichait plus quand une même adresse était connue
  pour deux sites ; il fonctionne de nouveau.

### Oublié au changelog de la 0.8.0

Ces faits ont été livrés dans la 0.8.0 mais omis de son journal ; aucun code n'a changé depuis.

#### Ajouté

- Assistant de scénario : ce qui n'est pas prouvé reste fermé. Un périodique n'a qu'un horaire par jour, les
  déclencheurs « température » et « capteur » sont grisés, la simulation de présence est visible mais fermée, et le
  message du refus « bloc de scénario inconnu » est reformulé.

#### Corrigé

- L'écran « La séance a échoué » explique la raison d'un refus de la passerelle de sécurité (rien n'a été enregistré
  sur myfox.me) au lieu d'un texte générique.
- Un compte invité refusé puis validé retrouve son foyer dès la première validation et n'apparaît plus « en attente ».
- Deux refus simultanés d'invitations n'annoncent plus deux fois le compte aux administrateurs.
- L'annulation d'un vidage en attente après un changement de centrale se fait en une seule opération ; une erreur de
  base n'est plus prise pour un changement de centrale.
- Journal d'administration : deux refus de motifs différents dans la même minute ne sont plus fusionnés.
- Écran d'installation : le refus « demande invalide » ne vaut que pour la création du premier administrateur ; quand
  le serveur ne répond pas, l'écran le dit avec un bouton Réessayer au lieu d'annoncer « déjà un administrateur » ; le
  message de blocage donne les deux issues (un quart d'heure, ou redémarrage du serveur).
- « Mes groupes d'appareils » : un rechargement pendant l'envoi d'un ordre ne permet plus d'en envoyer un second.

## [0.8.0] - 2026-12-04

### Ajouté

- Réglages du capteur TAG comme sur myfox.me : un niveau ne se règle que s'il est actif, et activer le capteur en
  « Protection désactivée » demande une confirmation, car il peut y déclencher une vraie alarme.
- Reconnaissance d'une DIO : « Agir sur myfox.me » peut aussi allumer puis éteindre la DIO sur le compte myfox.me, avec
  les identifiants saisis pour la séance, jamais gardés.
- Actions sur myfox.me : le titulaire autorise, pour 1 à 7 jours, des actions réalisées pour lui sur myfox.me, laisse ses
  identifiants le temps de l'autorisation et lance un essai de réglage d'un IntelliTAG, avec compte rendu. L'écran est dans
  Mon compte, Paramètres avancés.
- Changement de titulaire du foyer depuis « Mon compte » : proposition valable 7 jours, acceptée par le compte proposé.
- Réglages de la centrale modifiables : protection, temporisations d'entrée et de sortie, durée de la sirène, mode
  silencieux, alerte de brouillage.
- Lecteurs de badges : ajout et retrait d'un lecteur NFC, activation ou désactivation d'un badge, dernier passage affiché.
- Sirène intérieure : ajout depuis « Ajouter un appareil ».
- Détecteur d'inondation : signalisation sonore et envoi par niveau de protection.
- Détecteur de panne de congélateur : choix de la consigne, −12 °C ou −18 °C.
- Photos des caméras : médiathèque, copie des photos en mode relais si le foyer l'accepte, bouton « Prendre une photo » en
  mode local.
- Journal des trames : une caméra relayée peut être choisie comme source.
- Alertes : tout désarmement prévient les contacts abonnés ; alerte « Centrale hors ligne » quand la centrale reste muette
  30 minutes ; état « liaison incertaine » sur la pastille Internet ; alerte Pushover à l'exploitant quand les courriels
  d'alerte ne partent plus.
- Administration : renvoi de l'e-mail perdu depuis la fiche d'un compte, fiche de compte refaite, suppression depuis la
  liste des comptes, interrupteur « Vidage » (éteint par défaut).
- Niveau de protection grisé, avec la raison, quand le serveur n'ouvre pas les ordres.
- Reconnaissance d'une DIO par scénario temporaire sur myfox.me, choisie par défaut.
- Scénarios : encart « Emplacements dans la centrale » et réenregistrement d'un scénario sur myfox.me.
- Import : journal de chaque import et rejeu gardé dans le paquet.
- Couleurs adaptées au daltonisme (réglage dans le menu du thème).
- Le bouton « Piles » clignote tant qu'un changement de pile reste à confirmer.
- Appairage d'un IntelliTAG sur une porte ou un garage coulissant.

### Modifié

- Ajout d'une prise DIO en mode local : même déroulé que sur myfox.me.
- Pare-feu manuel : une adresse partagée peut être inscrite par deux foyers.
- Alertes : objets et textes alignés sur ceux de myfox.me, seconde pression de détresse toujours transmise, points
  d'alerte en rouge.

### Corrigé

- Courriels : tous partent désormais en HTML.
- Retrait du support d'un IntelliTAG armé : une seule alerte ; un choc se distingue d'une ouverture.
- Import : l'écran de fin ne disparaît plus, passage aux étapes 3 et 4 après un rejeu, une seule invitation à connecter la
  centrale.
- Reprise des scénarios : arrêt sur refus de la garde corrigé, état actif relu avant l'enregistrement.
- Bandeau du haut sur deux rangées et sur téléphone, bouton « Créer un scénario » dans le cadre, rappel « Centrale non
  reliée » sous le bandeau.
- Réglages d'un appareil réservés au titulaire ; détecteur d'inondation limité aux sons 2 et 9 ; scénarios « simulation »
  refusés à la création.
- Suppression d'un compte refusée tant qu'une centrale y est rattachée.
- Contacts d'alerte avec un numéro seul : avertissement et procédure pour recevoir les alertes par Pushover.
- Vidage de la centrale : l'extinction de l'interrupteur arrête un vidage en cours.
- « Applications autorisées » ne liste plus les lignes importées de myfox.me.

- Sans myfox.me, la passerelle répond à la centrale comme le cloud : réponse de reprogrammation envoyée par défaut,
  pause de 3 s au retrait d'une DIO.

## [0.7.5] - 2026-12-01

### Ajouté

- Import en quatre étapes : connecter la centrale (suivi du rattachement en direct), importer, reconnaître les appareils,
  valider la table. On peut aussi demander la reconnaissance des appareils juste après l'import, et rattacher la centrale
  du foyer avant d'importer.
- Piles des capteurs : date et durée de chaque pile, durée moyenne, date estimée du prochain changement. Nouvel écran
  « Piles » dans Mon système et rubrique « Piles » dans les réglages de chaque appareil à piles ; un changement de piles
  est proposé quand le niveau remonte, et rien n'est enregistré sans confirmation.

### Corrigé

- Ajout d'une prise DIO en mode local : elle apparaît même si la centrale l'annonce après la fin de la recherche, elle
  accepte ON/OFF à l'accueil, la recherche dure 30 secondes comme annoncé et la prise peut être supprimée depuis stillfox.
- Les échecs d'envoi (courriels, webhook, notifications mobiles) disent leur cause dans le journal des envois et lors
  d'un essai ; la page des comptes d'envoi avertit quand l'expéditeur SMTP diffère de l'identifiant. Une page du journal
  contenant un envoi sans destinataire s'affiche de nouveau.
- Vidage de la centrale : l'écran indique avant le clic si le vidage est permis, et il couvre aussi les emplacements DIO.
- Reconnaissance des appareils : la centrale n'apparaît plus « sans numéro » ; le bouton « Reconnaître » clignote en
  rouge tant qu'un appareil n'a pas de numéro.
- Caméras relayées : deux caméras d'un même foyer ne se refusent plus la liaison, et une caméra relayée n'est plus
  prise pour une centrale en attente. Le plafond de caméras a sa rubrique dans la fiche d'un compte (administration).
- L'import n'échoue plus quand un modèle d'appareil existe déjà sous un autre libellé.
- « Mon compte » d'un foyer créé sur Stillfox s'ouvre vide et modifiable au lieu de « Indisponible ».

## [0.7.2] - 2026-11-27

### Corrigé

- Aucun changement visible : correction de l'outil de mise en service du serveur.

## [0.7.1] - 2026-11-27

### Corrigé

- L'en-tête en rail de verre n'apparaît plus sur l'accueil, et il reprend les couleurs pleines et le halo de la couleur du
  niveau de protection prévus.
- Administration, « Appareils en attente » : chaque centrale et chaque caméra en attente montre sa photo, dans un avatar
  rond qui ne s'étire plus.

## [0.7.0] - 2026-11-26

Cette version ajoute les pièces, l'appairage des prises DIO et des détecteurs depuis stillfox, les badges, le remplacement et le vidage de la centrale, l'assistance par emprunt de compte, et de nouveaux réglages d'alertes.

### Ajouté

- Pièces : un écran « Pièces » pour créer, renommer, ordonner et supprimer les pièces et y ranger vos appareils ; la fiche d'un appareil porte un champ Pièce. Vos pièces existantes sont reprises des noms de vos appareils (« Salon - Mouvement » donne la pièce « Salon »).
- Ajouter un appareil depuis stillfox : prises commandées DIO, détecteur de mouvement et détecteur d'inondation, avec des assistants pas à pas ; retrait d'une prise DIO associée par stillfox.
- Badges : apprendre et supprimer un badge depuis l'écran « Badges ».
- Remplacer la centrale d'un site : assistant en cinq étapes (nouvelle centrale, bascule, réappairage des appareils, réécriture des scénarios).
- Vider une centrale qui a déjà servi, à la déclaration d'un site ou depuis les réglages de la centrale.
- Mes alertes : deux réglages de changement de niveau, « depuis le site ou l'appli » (activé par défaut) et « par un scénario » ; les messages reprennent les libellés de myfox.me. Les alarmes d'inondation et de panne de congélateur sont alertées.
- Courbe de luminosité du capteur température et luminosité (TA 4007), sur l'Accueil et la page « Courbe ».
- Réglages d'un IntelliTAG : l'écran précise que l'enregistrement réécrit tous ses réglages.
- Assistance : un administrateur peut emprunter votre compte 15 minutes pour vous aider, avec un motif ; vous le voyez dans « Mon compte », rubrique « Accès de l'assistance », et pouvez être prévenu par courriel.
- Administration : rattacher une centrale à un site, liste des comptes paginée et recherchable, budgets d'alertes par foyer, nom affiché de l'expéditeur des courriels d'alerte, relais des caméras, indicateur « SN1 discordant ».
- Import : le détail des éléments non lus est listé.
- Page « Passerelle » : lien « Comment rediriger ma centrale vers stillfox ? ». Guide DNS complété pour les routeurs qui filtrent le port 53.
- Nouvel en-tête en rail de verre flottant teinté par le niveau de protection.
- Les commandes d'ajout et de retrait sont grisées d'avance, avec leur raison, quand le serveur ne les autorise pas.
- Installation : la signature des versions publiées est vérifiée (minisign est requis).

### Corrigé

- Les prises DIO de modèle 18 et 20 sont commandables, utilisables dans un scénario et reconnues dans « Reconnaître mes appareils ».
- Une centrale rattachée ne réapparaît plus « à traiter » dans les appareils en attente ; les centrales de plus de préfixes réseau sont reconnues.
- Le bandeau « Demande approuvée » ou « Demande refusée » reste affiché jusqu'à sa fermeture.
- Le détecteur de mouvement s'ajoute de bout en bout.
- IntelliTAG : le recalibrage n'est plus proposé à un appareil qui ne détecte que les chocs.
- Les infobulles des boutons-icônes ne débordent plus de la fenêtre.
- La reprise des scénarios, l'activation d'un scénario et les messages de changement de niveau sont fiabilisés ; ces messages ne citent plus l'adresse électronique du compte auteur.
## [0.6.5] - 2026-11-25

Cette version corrige l'affichage de la centrale après un rattachement et complète l'aide sur la redirection DNS.

### Corrigé

- Après le rattachement d'une centrale à un site neuf, « Mon système » montre la centrale (elle ne s'affiche plus avec 0 appareil) et les voyants Internet, alimentation et diagnostic sont renseignés au lieu de « Indisponible ». Les sites déjà rattachés sont réparés au démarrage.
- L'encart « Demande approuvée » disparaît dès que le site liste un appareil.
- Aide : nouvelle question « Rediriger ma centrale vers stillfox (DNS) », avec un lien vers « Ajouter une centrale ».
- Redirection DNS : cas des box SFR dans le guide (d'après des utilisateurs de ces box, pas encore essayé avec une centrale).

## [0.6.3] - 2026-11-24

Cette version améliore le rattachement des centrales, la reprise de vos scénarios depuis myfox.me et les courriels d'alerte, et corrige l'installation locale et l'installation sur un dossier vide.

### Administration

- Une rubrique « Demandes » où l'administrateur approuve ou refuse les demandes de rattachement de centrale, avec une confirmation avant d'ouvrir l'accès.
- « Lier à un foyer » devient un assistant en trois étapes, avec l'identité de la centrale visible à chaque étape.
- Deux foyers peuvent partager la même adresse publique, si l'administrateur l'a inscrite sur les deux.
- Les refus de rattachement disent la cause. Le mode du site (local ou relais) n'empêche plus de demander ou de lier une centrale.
- « Notifications des foyers » : un foyer à plusieurs sites tient sur une ligne et se déplie.

### Import depuis myfox.me

- Une case propose d'enregistrer vos scénarios sur myfox.me pour que la centrale les transmette ; l'état de la reprise s'affiche par site à la fin de l'import.
- Si le serveur refuse provisoirement le rattachement d'un site, l'import passe au suivant et le bilan l'indique.

### Scénarios

- Dans « Mes scénarios », reprise des scénarios depuis myfox.me, pour tous ou un par un. Un scénario sans contenu connu porte la pastille « À reprendre ».
- Un scénario importé sans emplacement connu peut maintenant être repris.
- Le seuil d'un scénario de température sur un capteur TA 4007 est correct (25 °C ne déclenche plus immédiatement) ; le niveau de luminosité s'affiche par son nom.

### Alertes

- Les courriels d'alerte existent aussi en version HTML, aux couleurs de l'urgence, et l'objet porte le nom du site. Les rappels de pile faible et les centrales hors ligne ou revenues partent aussi en HTML.

### Interface

- Les boutons texte deviennent des icônes avec infobulle (Accueil, prises et groupes, historique, médiathèque, import…) ; une infobulle explique environ 80 boutons.
- « Mes sites » : le nom du site mène à son tableau de bord et le fuseau horaire s'enregistre dès qu'on le choisit.
- « Reconnaître plusieurs » : un seul bouton en haut de la page.
- La redirection DNS donne le nom et l'adresse IP du serveur stillfox, déduits de l'adresse par laquelle vous l'ouvrez.

### Corrigé

- Installation locale : l'import d'un compte myfox.me n'était plus refusé à tout le monde ; l'installation écrit ce qu'il faut et la mise à jour le fait pour une installation existante.
- Installation sur un dossier de secrets vide, impossible depuis la 0.5.0 : le serveur démarre désormais.
- Un site créé localement n'affiche plus « opération pas encore servie » dans « Mes alertes ».
- « Mes scénarios » : la confirmation d'un scénario repris nomme les risques et la sirène, et l'interface ne reste plus bloquée pendant un autre ordre.
- « Mes sites » : le message « Fuseau horaire enregistré. » reste affiché.

## [0.6.2] - 2026-11-20

Cette version refond la page d'administration, permet de déplacer les centrales entre sites et facilite l'import des comptes à plusieurs sites.

### Administration

- Une « Vue d'ensemble » à l'arrivée : compteurs, éléments à traiter, limites du serveur et dernières actions.
- Un menu groupé (Personnes, Centrales, Applications, Serveur) et des fiches qui s'ouvrent en feuille.
- Un pare-feu en une seule liste, avec l'écart entre ce qui est en base et ce qui est appliqué.
- Centrales rattachées : déplacer une centrale vers un autre site, échanger celles de deux sites, changer l'adresse de la maison, détacher une centrale.

### Import depuis myfox.me

- Pour un compte à plusieurs sites, un rattachement de centrale est proposé pour chaque site, l'un après l'autre, avec un bilan à la fin.

### Scénarios

- Un scénario repris de myfox.me porte la pastille « À confirmer » ; l'activer ouvre la confirmation, puis il est activé.

### Corrigé

- « Mes sites » : le champ de renommage prend toute la largeur de la carte.
- L'alerte « retour de la centrale » n'est plus envoyée à tort après un changement de centrale.

## [0.6.1] - 2026-11-19

Cette version corrige plusieurs défauts d'affichage de la 0.6.0.

### Corrigé

- Journal des trames : la colonne « Date » affiche le jour et l'heure, et non plus l'heure seule.
- « Mes sites » : la suppression d'un site est une icône poubelle à côté de « Accéder au site ».
- « Mes scénarios » : « Modifier », « Supprimer » et « Réécrire » sont des icônes avec infobulle ; l'infobulle de « Réécrire » explique le terme.
- Le bandeau de gauche n'affiche plus d'ascenseur horizontal.
- Les infobulles des icônes ne s'affichent plus en barre noire écrasée après un passage par l'Accueil ou « Mon système » ; les textes longs passent à la ligne.

## [0.6.0] - 2026-11-19

Cette version rend l'import depuis myfox.me plus complet et plus lisible, ajoute l'appairage d'un téléphone, les badges et le chauffage, enrichit les alertes et l'administration, et facilite l'installation locale.

### Ajouté

**Import depuis myfox.me**

- L'import montre sa progression (barre, pourcentage, étape en clair) et explique, par cause, les éléments qu'il n'a pas pu reprendre.
- Chaque import garde son récapitulatif ; « Mes paquets » permet de rejouer un import sans retaper le mot de passe, de télécharger, de consulter le récapitulatif ou de supprimer un paquet.
- Les capteurs de température et de luminosité et les détecteurs de fumée sont repris et s'affichent dans « Mon système ».
- Les scénarios importés se rouvrent dans l'assistant avec tous leurs paramètres ; le titulaire confirme le contenu avant de les modifier.
- « Reconnaître plusieurs appareils d'un coup » et l'écoute d'une prise DIO aident à retrouver le numéro de chaque appareil. La reconnaissance en lot écrit sur votre compte myfox.me : elle reste coupée tant qu'un administrateur n'a pas allumé l'interrupteur « Écritures sur myfox.me ».
- Après un import, l'écran enchaîne sur le rattachement de la centrale et rappelle de le faire tant qu'il n'est pas fait.
- Un bloc d'aide explique comment envoyer la centrale vers stillfox (redirection DNS par la box, Pi-hole, AdGuard Home, NextDNS, NAS Synology, OpenWrt, pfSense ou OPNsense).
- Un refus d'identifiants dit de quel côté il vient (API Somfy ou site myfox.me).

**Téléphone et badges**

- Un téléphone s'associe depuis « Mon compte » par un QR code ou un code à saisir (cinq téléphones au plus par compte) ; la liste des téléphones permet de les révoquer.
- Écran « Badges » : lecteurs, badges appris et nom de chaque badge ; le journal des alertes dit qui a changé le niveau (badge, télécommande, scénario, compte).

**Chauffage**

- Assistant d'ajout du module chauffage et du capteur de température et luminosité (TA 4007), avec le choix « Chaudière » ou « Radiateur avec fil pilote » ; la luminosité du capteur est lisible.

**Alertes et journaux**

- Dix contacts d'alerte par site au lieu de quatre.
- Nouvelles alertes : appui sur le 4e bouton de la télécommande (détresse), redémarrage de la centrale ; le texte d'un changement de niveau dit qui l'a fait.
- Le plafond d'alertes se règle par foyer (1 à 20 alertes sur 60 à 3 600 secondes).
- Le journal des trames est plus complet et mieux traduit, avec un interrupteur pour le couper.
- Une carte « Webhook (Home Assistant) » dans « Mes alertes » envoie chaque alerte à l'adresse de votre choix.

**Administration**

- Les comptes affichent leur foyer et leur dernière connexion, avec tri et recherche.
- Ajout d'une adresse du pare-feu des centrales à la main, et « Recharger la passerelle » sans redémarrage.
- Les actions sensibles (suppression d'un compte, détachement d'une centrale, pare-feu) demandent une confirmation récente par mot de passe ou connexion Google.
- Le titulaire peut renommer et supprimer ses sites ; un administrateur peut détacher la centrale d'un site.

**Installation locale**

- Installation publique à vide : plus de fichier de variables à écrire, un code d'installation lu dans le journal du serveur, et le script `stillfox.sh` pour installer, mettre à jour et revenir en arrière.
- En mode local, la centrale du réseau local n'est plus refusée et l'adresse IP publique est facultative (elle reste exigée en mode serveur).

**Autres**

- Pastille « Passerelle » à l'accueil, icônes de thème et de déconnexion en bas du menu, menu en tiroir sur téléphone, champ « Pièce » dans la fiche d'un appareil, entrée « Invitations » au menu, page Aide présentant toutes les versions.

### Corrigé

- Rattachement d'une centrale : les libellés SN1 (8 chiffres de l'étiquette) et SN2 (adresse MAC) étaient inversés.
- Alertes et historique du secteur : le sens « secteur présent » et « marche sur batterie » était inversé.
- Importer depuis myfox.me : une phrase inconnue du diagnostic ou un site refusé par myfox.me n'arrête plus l'import ; le type d'un scénario importé s'affiche correctement.
- « Mon système » montre de nouveau la centrale.
- La page Aide s'ouvre pour tout compte connecté, même sans site.
- La page des invitations est lisible en thème clair, et un compte invité en « alarme seule » peut créer son propre site.
- Une prise DIO n'est plus indiquée à tort comme exclue de l'assistant.
- La suppression d'un site n'échoue plus quand un membre d'un autre foyer figure dans son historique.

## [0.5.6] - 2026-11-14

### Corrigé

- Importer depuis myfox.me : un paquet qui contient des listes que stillfox ne sait pas encore reprendre (états, luminosité des capteurs, détecteurs de fumée et autres appareils, images, vidéos) n'arrête plus l'import. Le reste est importé, et l'écran dit ce qui n'a pas été repris. En cas d'échec, l'écran dit à quelle étape.

## [0.5.5] - 2026-11-13

### Ajouté

- Menu : entrée « Invitations » avec le nombre d'invitations en attente.

### Corrigé

- Importer depuis myfox.me : l'écran n'affiche plus « 500 Internal Error » après l'enregistrement de l'application Somfy du foyer.
- Invitations : page lisible en thème clair ; un compte qui n'a que l'alarme seule sur un autre foyer peut ajouter son propre site ; « Plus tard » sans site mène à la page d'un compte sans site.

## [0.5.4] - 2026-11-13

### Ajouté

- Administration › Centrales en attente : un administrateur ouvre pour 24 heures l'adresse d'où une nouvelle centrale doit se connecter, voit la centrale qui s'y présente, l'écarte ou la rattache à un site.
- Administration › Journaux : un journal des actions des administrateurs et un journal technique (lignes des services, suivi en direct, téléchargement), à côté du journal des envois.
- Importer depuis myfox.me : le titulaire enregistre l'application Somfy de son propre compte myfox.me (guide, remplacement, suppression) ; un refus de l'application est dit à part d'un refus du mot de passe.

## [0.5.3] - 2026-11-13

### Ajouté

- Un contact d'alerte peut recevoir un accès au site (« Alarme seule » ou « Administrateur du foyer ») ; il en est invité par courriel et accepte ou refuse l'invitation depuis une page dédiée. Un compte voit alors les sites de plusieurs foyers.
- Mon compte : l'application personnelle figure dans « Applications autorisées » et se révoque depuis cette carte.
- Administration › Comptes : fermer les sessions d'un compte, le bloquer et le débloquer.

### Corrigé

- Plusieurs centrales peuvent partager une même adresse publique au sein d'un seul foyer, sur réglage de l'administrateur.
- Administration › Comptes : « Refuser » n'apparaît plus que pour un compte en attente.
- Une décision d'administrateur sur un rattachement ne fait plus échouer la sauvegarde du foyer.

## [0.5.2] - 2026-11-12

### Corrigé

- Connecté avec Google, on peut de nouveau choisir ou changer son mot de passe : une connexion Google de moins de 10 minutes remplace le mot de passe actuel.
- Administration : les interrupteurs et la suspension d'une application personnelle ne demandent plus de mot de passe après une connexion Google récente ; au-delà, le site invite à se reconnecter avec Google.
- Interrupteurs : la case reste dans la position choisie au clic.
- Mes alertes : un contact seul n'occupe plus toute la largeur.

## [0.5.1] - 2026-11-12

### Ajouté

- Applications personnelles : chaque compte peut créer sa propre application pour ses scripts, avec un identifiant et un secret (montré une seule fois, renouvelable). L'administrateur peut suspendre ou réactiver une application.
- Portail développeur sur le site (`/developpeur`) : introduction, authentification, documentation interactive de l'API, gestion de son application et conditions d'utilisation.
- Administration : onglet « Applications personnelles » et onglet « Interrupteurs » avec un huitième interrupteur, « Nouveaux appareils », qui autorise l'apprentissage de badges, de télécommandes et de touches tactiles (coupé par défaut).
- Journal des trames : une bulle « En clair » traduit chaque trame, avec le nom de l'appareil concerné.
- Contacts d'alerte : fiche de chaque contact avec toutes ses alertes à cocher, ajout et retrait de contacts (4 au plus). Le titulaire reste le contact par défaut et le dernier contact ne peut pas être retiré.
- Perte de l'alimentation secteur de la centrale, rétablissement et redémarrage : alerte et ligne d'historique (détection encore à confirmer sur une installation réelle).
- Une ligne d'historique signale un appareil qui n'est plus à portée radio de la centrale.
- Icônes plus explicites : libellés visibles dans l'en-tête, pastilles « Internet », « Secteur » et « Diagnostic » de la centrale.
- Retour plus rapide vers Somfy après une panne : nouvel essai dès 1 minute.
- Mise à l'heure de la centrale suspendue quand l'horloge de la machine paraît fausse.

### Corrigé

- « Gérer mes contacts » s'affiche de nouveau.
- Un compte relié à Google garde son mot de passe pour ses applications personnelles ; un rappel figure sur la page de connexion.
- Le bouton « Continuer avec Google » ouvre bien la connexion et a la taille du bouton « Connexion ».
- Les applications autorisées de « Mon compte » ont un nom.
- Installation : l'adresse publique mal formée ou en `http` est refusée, et l'inscription par e-mail ou Google n'est plus proposée tant que l'installation est ouverte.
- Apprentissage de badges, de télécommandes et d'IntelliTAG : il est refusé tant que « Nouveaux appareils » est coupé, et une séance est toujours refermée.
- La courbe d'un appareil ouvre le même graphique que l'accueil ; « Reconnaître mes appareils » montre la vignette de chaque appareil.
- La règle « 12 caractères au moins » du mot de passe passe au vert quand elle est remplie ; les interrupteurs des réglages d'appareil et le bouton du relais se lisent plus facilement.
- Libellé « Perte signal radio » au lieu de « Perdu par radio ».
- L'ancien portail développeur du serveur renvoie vers le nouveau.

## [0.5.0] - 2026-11-11

### Ajouté

- Installation sur un serveur vide : un écran d'installation crée le premier compte administrateur et demande l'adresse publique du site ; plus de fichier de réglages à écrire à la main, les clés secrètes sont générées par le serveur.
- Import depuis myfox.me : l'administrateur saisit d'abord l'identifiant et le secret de l'application Somfy, puis l'import continue.
- Chauffage et volets roulants : commandes de mode (jour, nuit, arrêt, hors gel) et d'ouverture, fermeture ou position favorite, à activer par l'administrateur.
- Administration : interrupteurs pour autoriser ou couper les commandes réelles, les appareils DIO, les scénarios et la mise à l'heure des centrales (tout est coupé après la mise à jour).
- Administration : onglet « Journal des envois » listant chaque e-mail, notification mobile et alerte HTTPS envoyé, avec son résultat, sur 90 jours ; les destinataires y sont masqués.
- Administration : bouton « Envoyer un essai » pour les comptes d'envoi e-mail et Pushover, et aide pour créer l'application Pushover.
- Adresse du site facultative, modifiable aussi dans « Mon compte ».
- Le mode d'alerte réglé sur un appareil est respecté : un canal désactivé n'envoie plus l'alarme de cet appareil.
- Sauvegarde nocturne chiffrée de l'ensemble du serveur, avec une commande de restauration.
- Scénarios : proposition d'emplacements à confirmer pour les scénarios d'un nouveau foyer.
- Nouvel habillage sur tous les écrans, en clair et en sombre : accueil avec bandeau « Ma protection », registre des appareils avec recherche, scénarios, alertes, historique, administration, aide et médiathèque.
- Fenêtres accessibles au clavier (Échap, focus conservé) et site qui ne charge plus aucun fichier venant de myfox.me.

### Corrigé

- Un scénario écrit par myfox.me avec des actions de volets n'est plus effacé en silence quand on le modifie ou le réactive : il est refusé avec un message clair.
- Plusieurs foyers : les alarmes, l'historique et les ordres de chaque foyer restent chez ce foyer, et un serveur ambigu prévient les administrateurs au lieu de se tromper de foyer.
- Import : un travail d'import s'annule si le titulaire change ou si son compte n'est plus actif.
- La page d'accueil du portail développeur répond au lieu d'une erreur 404.
- Le titre de l'en-tête n'est plus coupé sur un écran de taille moyenne, et une session expirée ne renvoie plus qu'une seule fois vers la connexion.
- Les réglages de la centrale s'ouvrent avec son identifiant propre, comme sur myfox.me.

## [0.4.1] - 2026-11-10

### Ajouté

- Mot de passe oublié : lien de réinitialisation par e-mail, valable 30 minutes et utilisable une seule fois.
- Alertes envoyées pour de bon par e-mail et par notification mobile (Pushover).
- Chaque contact d'alerte renseigne sa propre clé Pushover dans « Gérer mes contacts », avec une aide pour la trouver.
- « Mes alertes » : case pour être prévenu des changements de niveau de protection faits depuis le site ou par un scénario (désactivée par défaut).
- Administration : onglet « Notifications » pour régler les comptes d'envoi (e-mail, Pushover).
- Administration : onglet « Notifications des foyers » pour régler les contacts et les niveaux d'un foyer.
- Alertes transmises aussi à une adresse HTTPS par foyer, par exemple pour Home Assistant, avec un envoi d'essai.
- Page « Passerelle » : l'état de la centrale s'affiche (connectée par le relais, connectée directement, ou déconnectée).
- Import depuis myfox.me : les appareils des groupes sont repris avec leurs groupes.
- Appairage d'un IntelliTAG : le support (fenêtre, porte coulissante…) est mémorisé.
- Nouvel habillage : barre latérale, niveau de protection toujours visible en haut de page, thème clair ou sombre, menu repliable sur petit écran.

### Corrigé

- Un IntelliTAG en détection par vibration n'affiche plus de demande de recalibrage, comme sur myfox.me.
- Plusieurs foyers sur un même serveur : les ordres de chaque foyer ne vont plus qu'à sa propre centrale.

## [0.4.0] - 2026-11-09

### Ajouté

- Scénarios : créer, modifier, activer, désactiver, lancer et supprimer un scénario depuis le site, avec un assistant en quelques étapes.
- Créer un site sans import, puis y rattacher sa centrale en indiquant son adresse MAC ; l'administrateur approuve la demande.
- Réglages d'un appareil : « Paramétrer mon appareil » enregistre les changements (nom, sensibilité, décalage de température, niveaux de détection).
- Un réglage dont la valeur est inconnue s'affiche « inconnu » au lieu d'une valeur fausse.
- Alerte « centrale hors ligne » et rappel de pile faible, envoyés aux contacts du foyer.
- La passerelle répond elle-même à la centrale quand le service de Somfy ne répond plus.
- Groupes d'appareils : créer un groupe, régler ses membres, allumer ou éteindre un groupe électrique.
- Autoprotection : confirmation pour la sirène extérieure.
- Catalogue « Ajouter un appareil » : toutes les familles affichent toutes leurs tuiles ; attente du geste de calibrage allongée à 60 secondes.
- « Ajouter un site » s'affiche en pleine page.
- Administration : onglet « Pare-feu des centrales » pour autoriser l'adresse d'une nouvelle centrale.
- « Reconnaître mes appareils » plus fiable : un appareil n'est proposé qu'après deux écoutes concordantes, et l'assistant dit quand un seul appareil a parlé.
- L'historique reprend le nom de l'appareil dès qu'il est relié à son numéro dans la centrale.
- Volets RTS et modules de chauffage reconnus par la passerelle.
- Limite de tentatives de connexion par adresse.
- Les journaux d'un foyer supprimé sont effacés au bout de 30 jours.
- Pied de page : année en cours et version réelle du site.

### Corrigé

- Un module de chauffage dont l'accusé de réception était pris à tort pour un refus est désormais bien reconnu.
- La page de connexion ne se recharge plus en boucle quand la session a expiré.

## [0.3.0] - 2026-11-06

### Ajouté

- « Continuer avec Google » à la connexion et à l'inscription.
- Changer son mot de passe ; révoquer l'accès d'une application.
- Commandes réelles vers la centrale : armement, désarmement, prises, appareils.
- Ajouter un appareil (télécommande, IntelliTAG), le retirer, le recalibrer, le supprimer depuis le site.
- Désactiver l'autoprotection de la sirène extérieure ; groupes d'appareils.
- Icônes Internet et alimentation de l'en-tête alimentées par l'état réel de la centrale.
- Diagnostic : « connexion perdue » en tête quand la centrale ne répond plus depuis plus de deux minutes.
- Historique : défaut de la centrale, installation d'un appareil, recalibration et suppression apparaissent dans le journal.
- Plusieurs foyers sur un même serveur, chacun reconnu à l'adresse publique et à l'adresse MAC de sa centrale.
- Import de myfox.me répétable jusqu'au 31 mars 2027, avec un rapport des écarts.
- Détection d'une centrale coupée en 40 secondes au plus.
- Plus aucune donnée n'est demandée à myfox.me en dehors de l'import.

### Corrigé

- Plus de commande simulée présentée comme réelle : une commande sans effet réel est refusée au lieu de répondre « OK ».

## [0.2.0] - 2026-11-05

### Ajouté

- Inscription en libre-service par e-mail, avec validation par l'administrateur.
- Administration des comptes.
- Rapport d'import lisible : ce qui a été lu et ce qui était déjà présent.
- « Mes alertes » relié aux vraies règles : niveaux de protection, contacts, journal des alertes.
- Journal des trames : recherche, pagination (25 à 200 trames par page), colonnes redimensionnables.
- Page « Passerelle » dans « Mon système » ; le relais peut être coupé et rétabli depuis le site.
- Le tableau de bord suit l'alarme en direct (armement à la télécommande pris en compte sans recharger).
- Alertes « défaut d'accessoire » (perte radio) et « pile faible ».
- Adresse radio des appareils dans la liste de la centrale.
- Lien vers le portail développeur de l'API.

### Corrigé

- Une pile ou une perte radio mal lue dans le diagnostic ne s'affiche plus à tort.
- Un diagnostic ancien n'écrase plus un état plus récent.
- Un mot de passe d'inscription est limité à 256 caractères, comme sur le site.
- « Reconnaître mes appareils » : l'écoute se termine dès qu'un appareil candidat a parlé.

## [0.1.0] - 2026-11-04

### Ajouté

- Première version à installer : relais vers Somfy en mode « ombre », base et site hébergés sur son propre serveur.
- Import des foyers depuis myfox.me : écran « Importer depuis myfox.me », paquet téléchargeable.
- « Reconnaître mes appareils » : assistant pour retrouver le numéro de chaque appareil dans la centrale.
- Page « Passerelle » : mode du relais, dernière trame reçue.
- Alertes par e-mail et notification mobile.
- Sauvegardes quotidiennes chiffrées, une par foyer.
- Versions du site et de l'API dans le pied de page.

## [0.0.9] - 2026-11-02

_Approximatif : cette section a été reconstituée après coup et peut être incomplète._

### Ajouté

- Plusieurs foyers sur un même serveur, avec comptes, mots de passe protégés et droits par site.
- Les événements de la centrale alimentent le niveau de protection, le diagnostic, la température et l'historique.
- Contacts, alertes, notifications et noms d'appareil modifiables.
- Scénarios et factures de myfox.me repris à l'import.

### Corrigé

- Compte verrouillé ou service indisponible : le site l'indique au lieu de fermer une session valide.

## [0.0.8] - 2026-11-01

_Approximatif : cette section a été reconstituée après coup et peut être incomplète._

### Ajouté

- Premières écritures (niveau de protection, scénarios) essayées sur une base d'essai.

## [0.0.7] - 2026-11-01

_Approximatif : cette section a été reconstituée après coup et peut être incomplète._

### Ajouté

- Serveur local qui rejoue l'API de myfox.me : les 38 appareils du foyer, dont les capteurs TAG absents de l'API officielle.

### Corrigé

- Un scénario à la demande sans état d'activation ne fait plus échouer la liste des scénarios.

## [0.0.6] - 2026-11-01

_Approximatif : cette section a été reconstituée après coup et peut être incomplète._

### Ajouté

- Le site affiche les données que l'API officielle ne donne pas (nom du titulaire, crédits, diagnostic, contacts, réglages, factures).

### Corrigé

- Le contenu des scénarios est lu comme sur myfox.me.

## [0.0.5] - 2026-10-15

_Approximatif : cette section a été reconstituée après coup et peut être incomplète._

### Ajouté

- Page de connexion, « Mon compte » (identité, facturation, factures), « Mes alertes » et « Aide » avec ses notes de version.
- « Paramétrer mon appareil » et écrans de scénarios, en lecture seule.
- « Mon historique » : dates choisies au sélecteur, affichage dès la première tranche lue.

### Corrigé

- Graphique de température : l'infobulle n'est plus vide sur certains relevés.

## [0.0.4] - 2026-10-14

_Approximatif : cette section a été reconstituée après coup et peut être incomplète._

### Ajouté

- « Mon système », « Mon historique » sur un an, « Mes scénarios », « Mes sites », « Mes graphiques » de température.

### Corrigé

- Les interrupteurs de scénario du tableau de bord répondent de nouveau au clic.

## [0.0.3] - 2026-10-14

_Approximatif : cette section a été reconstituée après coup et peut être incomplète._

### Ajouté

- Tableau de bord au gabarit de myfox.me : protection, scénarios, prises, données sans API signalées par un badge.

## [0.0.2] - 2026-10-14

_Approximatif : cette section a été reconstituée après coup et peut être incomplète._

### Ajouté

- Première lecture réelle du compte (connexion, listes, températures, historique), en lecture seule.

## [0.0.1] - 2026-10-13

_Approximatif : cette section a été reconstituée après coup et peut être incomplète._

### Ajouté

- Première version : fondations de la reconstruction de l'interface myfox.me.
