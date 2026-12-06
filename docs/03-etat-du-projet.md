# Clora : état du projet

*Ce qui a été fait, ce qui reste à faire. Arrêté au 6 décembre 2026,
version 1.14.0.*

---

## 1. Où en est le projet

| | |
| --- | --- |
| **Version publiée** | 1.14.0, le 6 décembre 2026 |
| **Publications** | 23 versions livrées depuis le 24 juillet 2026 |
| **Développement** | 120 commits, 61 demandes de fusion : 56 fusionnées, quatre fermées sans fusion, deux propositions de Dependabot ouvertes |
| **Tests** | 490, tous au vert (15 sont partis avec le contrôle de licence), exécutés à chaque fusion, plus trois essais de l'application de bureau, dont un qui pilote les écrans |
| **Durée** | 19 semaines, du 24 juillet au 6 décembre 2026 |
| **Langues** | Interface en français ou en anglais, au choix de chaque utilisateur |
| **Site web** | Page Clora en ligne sur safehilltechnologies.ca, remise à jour le 27 septembre |
| **Modèle** | Gratuit depuis la 1.14.0 : le contrôle de licence est retiré |

**L'application est complète et livrable.** Ce qui manque avant de la diffuser
n'est pas du code : c'est le retour des testeurs, le bouton de téléchargement sur
le site et, idéalement, un certificat.

---

## 2. Ce qui a été fait

### Phase 1 : fiabiliser les fondations
*24 au 30 juillet · publié en 1.1 · demande de fusion #1*

Le point de départ était une application fonctionnelle mais fragile. Cette phase
a corrigé ce qui, autrement, aurait fini par produire de faux chiffres.

- **Sécurisation générale** : suppression du CORS ouvert, en-têtes de sécurité,
  limitation des tentatives de connexion, secret de session tiré au hasard au
  lieu d'une valeur en dur.
- **Montants figés à l'émission**, la décision structurante du projet. Une
  facture remise à un client ne change plus de montant, quelles que soient les
  évolutions ultérieures des taux ou des prix.
- **Arithmétique monétaire alignée** entre JavaScript et SQL, avec des tests qui
  comparent les deux sur plusieurs milliers de montants.
- **Notes de crédit** et **relances automatiques**.
- **Correction d'un encaissement saisi à tort**, sans jamais effacer la ligne.
- **Rapprochement partiel** : un dépôt bancaire peut régler plusieurs factures.
- **Intégration continue** : plus aucune fusion au rouge.

### Phase 2 : rendre l'application utilisable au quotidien
*30 au 31 juillet · publié en 1.2.0 · demande de fusion #2*

- Fenêtres modales utilisables au clavier.
- Chiffres du tableau de bord rendus cliquables : le montant en retard mène aux
  factures en retard.
- Écrans de liste alignés : recherche, tri, pagination partout.
- Retour d'information unifié, fenêtres natives supprimées.
- Note de crédit dotée de son propre document numéroté.
- **Premier installateur Windows** : un fichier, un double-clic, une icône sur le
  bureau.

### Phase 3 : mettre la comptabilité à l'abri et outiller le comptable
*1er au 4 août · publié en 1.3.0 et 1.3.1 · demandes de fusion #3 et #4*

- **Sauvegardes automatiques** et restauration contrôlée.
- **Journal d'audit inaltérable**, garanti par la base de données elle-même.
- **Registres de ventes et d'encaissements** exportés au format qu'attend
  l'Excel francophone.
- **Balance âgée** : les créances ventilées par ancienneté du retard.
- **Conditions de paiement** attachées au client, figées sur la facture.
- **Préparation de la remise de taxes** par trimestre.
- **Vérification des mises à jour**, sans rien installer à l'insu de
  l'utilisateur.
- Nouveau logo, décliné sous les deux formes que l'application exige.
- Passage sous licence propriétaire, et lien de téléchargement permanent pour le
  site web.

### Phase 4 : ouvrir l'application à ses vrais utilisateurs
*22 au 23 août · publié en 1.2.1 et 1.4 · demandes de fusion #5, #6, #7*

- **Envoi de courriels configurable depuis l'application.** Auparavant, la
  configuration passait par un fichier enfermé dans l'archive du paquet :
  aucune installation réelle ne pouvait envoyer de courriel.
- **Multi-entreprise** : un fichier de base par dossier, pour qu'un comptable
  puisse suivre vingt clients sans risque de mélange.
- **Import de clients et d'articles depuis un tableur**, avec choix des colonnes
  à l'écran et aperçu avant écriture.

### Phase 5 : vendre
*23 au 30 août · publié en 1.5.0 · demandes de fusion #8, #9, #10*

- **Licence perpétuelle et maintenance annuelle**, vérifiées hors ligne par
  signature Ed25519. Jamais activées, elles sont retirées en phase 23 : Clora
  est désormais gratuit.
- **Paiement des factures en ligne** par carte et par débit préautorisé, sans que
  l'argent transite jamais par Clora.
- **Page de tarification** sur le site web.

### Phase 6 : préparer les tests utilisateurs
*5 septembre · publié en 1.5.1 · demandes de fusion #11, #12*

- **Expiration des liens de paiement dormants** après quatre-vingt-dix jours,
  pour que des factures d'essai jamais réglées cessent d'être sondées chaque
  heure.
- **Consignation des idées écartées**, avec la raison du refus, pour pouvoir les
  rouvrir sans refaire l'analyse.

### Phase 7 : équiper les testeurs
*8 septembre · publié en 1.6.0 · demandes de fusion #13, #14, #15*

- **Trois documents** décrivant l'application, son architecture et l'état du
  projet, remis aussi en Word.
- **Indemnité kilométrique** au taux à deux paliers réglable par année,
  demandée par des acteurs qui évaluent Clora. Les montants sont recalculés et
  non figés, seule exception à la règle du figeage, parce que le montant d'un
  déplacement dépend du cumul de l'année.
- **Retrait des tirets cadratins** de tous les textes visibles : interface,
  courriels de relance, facture imprimée, documents et blocs du site.

### Phase 8 : premiers retours des testeurs
*12 septembre · publié en 1.7.0 · demandes de fusion #16 et #17*

- **Compte rendu de la période** en PDF, demandé par les testeurs pour lire la
  santé de leur entreprise : facturé, encaissé, dépenses, bénéfice, créances,
  clients, taxes et points d'attention, sur un mois, un trimestre ou une année.
  Chaque famille de chiffres est bornée sur sa propre date, et le document se
  présente comme un sommaire de gestion, non comme des états financiers.
- **Une seule période pour tout l'écran Rapports** : le compte rendu, les
  registres et le rapport de taxes portent sur les mêmes bornes.
- **Profil du dossier** choisi à la création (travailleur autonome, startup,
  PME), demandé par les testeurs pour que l'application s'accorde à leur
  situation. Le profil règle des valeurs de départ (les conditions de paiement
  proposées aux nouveaux clients) et l'ordre des **premiers pas**, une liste sur
  le tableau de bord qui se coche d'elle-même d'après le contenu du dossier.
  Aucun écran n'est masqué : un écran caché se lit comme une absence, et le
  profil se change à tout moment dans Paramètres.
- **Défaut corrigé au passage** : un dossier neuf recevait deux lignes de
  paramètres, et son nom se perdait dans la seconde. Ses factures disaient
  « Votre entreprise » jusqu'à ce qu'on retape le nom dans Paramètres.

### Phase 9 : le reproche sur le design, et la finition
*20 septembre · publié en 1.7.1 · demande de fusion #18*

Une version de correction : aucune fonction nouvelle, et rien de touché hors de
l'interface. Ni le serveur, ni la base, ni un format de fichier : une
installation en 1.7.0 passe en 1.7.1 sans aucune reprise de données.

- **Les bandes de couleur des conteneurs** retirées, remplacées par un mince
  contour gris. C'est le seul reproche retenu sur le design de la 1.7.0, et il
  cachait une cause : le contour des panneaux existait déjà, mais il était
  **blanc sur un fond perle**, donc invisible. La bande était en pratique la
  seule chose qui délimitait une carte. Un jeton corrigé a rendu leur limite aux
  cinquante-cinq conteneurs de l'application.
- **Les couleurs d'étiquette retirées des chiffres.** Cinq teintes alignées sur
  la rangée des rapports ne distinguaient pas cinq indicateurs, elles faisaient
  tableau de démonstration. Le titre nomme déjà l'indicateur.
- **Deux signalements ajoutés**, là où la couleur en portait un vrai : le
  montant en retard au-dessus de zéro, et le bénéfice net en dessous. Chacun
  porte deux marques, un triangle et le rouge, parce qu'une couleur seule ne
  signale rien à qui ne la distingue pas.
- **Les trente-quatre émojis remplacés** par les icônes dessinées déjà employées
  par la navigation. Un émoji est rendu par la police du système, donc son trait
  et sa couleur échappent au produit : le bouton « Supprimer » avait un texte
  rouge et une corbeille grise. Le drapeau de l'écran Rapports ne s'affichait
  même pas sous Windows, qui montrait deux lettres encadrées à sa place.
- **Les deux graphiques de l'écran Rapports réparés** : une étiquette de
  camembert coupée par le bord de son panneau, et un nom de client qui
  chevauchait sa barre.
- **La bulle d'aide rendue atteignable.** Elle ne répondait qu'au survol de la
  souris : rien ne l'ouvrait au clavier, un lecteur d'écran n'en voyait ni nom
  ni rôle, et sur trois de ses treize emplacements elle était rognée par le
  conteneur de défilement d'un tableau, donc invisible même à la souris.
- **Cinq contrastes mesurés et corrigés**, tous sous leur seuil : la colonne des
  taxes des dépenses, les libellés et les pourcentages du camembert, l'icône des
  bulles d'aide en thème sombre, et le bord de la bulle elle-même.
- **Six tests d'apparence** écrivent ces décisions et refusent leur retour :
  une bande de couleur, un contour de conteneur invisible, un émoji, une couleur
  d'étiquette sur un chiffre, une couleur en dur dans une cellule de tableau, et
  une bulle d'aide hors de portée du clavier.

### Phase 10 : les polices embarquées
*20 septembre · publié en 1.7.2 · demandes de fusion #19 et #20*

Une seconde version de correction, du même ordre que la précédente : rien de
nouveau, rien hors de l'interface, aucune reprise de données.

- **Inter et Outfit sont embarquées dans l'exécutable.** Elles étaient nommées
  dans la feuille de style sans être chargées nulle part : un poste Windows
  affichait Segoe UI à leur place, et le produit n'avait pas la typographie
  qu'il croyait avoir. Le défaut se cachait bien, puisque sur un poste de
  développement où Inter est installée tout paraissait normal. L'import Google
  Fonts d'origine avait été retiré pour la bonne raison, un logiciel de bureau
  devant fonctionner hors ligne, mais rien ne l'avait remplacé.
- **Le nom comptait autant que les fichiers.** Les paquets déclarent « Inter
  Variable » et « Outfit Variable » : demander « Inter », comme le faisait la
  feuille, n'aurait rien chargé du tout. Les polices embarquées mais inemployées
  auraient été le même défaut sous une autre forme.
- **Neuf fichiers, 272 Ko**, dans un installateur de cent quatre mégaoctets. La
  variante variable couvre en un fichier par alphabet les quatre graisses que
  l'application emploie, là où des fichiers fixes en auraient demandé quatre.
- **La licence voyage avec les fichiers.** Inter et Outfit sont sous SIL Open
  Font 1.1, qui autorise l'emploi commercial mais exige que sa notice
  accompagne les polices. Le dossier des dépendances n'étant pas empaqueté, les
  deux notices sont copiées dans `LICENCES-TIERCES.txt`, lui-même ajouté aux
  fichiers de l'exécutable.
- **Un septième test d'apparence** refuse le retour du défaut sous ses cinq
  formes : une famille nommée sans être chargée, un paquet absent des
  dépendances, un import manquant, une police appelée depuis un service
  distant, ou la notice de licence disparue.

### Phase 11 : l'échelle d'espacement
*20 septembre · publié en 1.7.3 · demandes de fusion #21 et #22*

La troisième version de correction d'affilée, et le dernier chantier de finition
connu. Rien de nouveau, rien hors de l'interface, aucune reprise de données.

- **L'espacement n'avait pas d'échelle.** Cinq cents déclarations de marge, de
  remplissage et d'écart employaient vingt-quatre valeurs, réparties presque
  exactement moitié-moitié entre deux grilles incompatibles : 228 sur celle de
  quatre pixels, 228 sur celle de cinq, 44 sur ni l'une ni l'autre. Deux
  systèmes cohabitaient sans que rien ne tranche, et la valeur suivante se
  choisissait au jugé.
- **L'échelle est 2, 4, 8, 12, 16, 20, 24, 32, 40, 48 et 64 pixels**, et deux
  cent soixante et onze valeurs y ont été rangées, ce qui ramène vingt-quatre
  valeurs distinctes à douze.
- **La règle est la marche la plus proche, et la plus petite à égalité.** Ce
  second point n'est pas une préférence : un changement mécanique de cette
  ampleur ne doit jamais agrandir une mise en page, car un conteneur qui tenait
  tout juste peut déborder ou passer à la ligne, alors que le resserrer ne casse
  rien. Les écarts vont de moins quatre à plus quatre pixels, et la valeur la
  plus fréquente de l'application, vingt pixels, ne bouge pas.
- **Les deux documents imprimés ont été mesurés**, leur hauteur décidant de la
  pagination du PDF : la facture est identique au pixel près, et le compte rendu
  perd un et demi pour cent, ce qui laisse l'un et l'autre sur le même nombre de
  pages.
- **Un huitième test d'apparence** fait tenir la règle. Il est nécessaire : les
  valeurs restent écrites en pixels plutôt qu'en jetons, parce qu'un nombre se
  lit mieux qu'une variable dans un style en ligne. Sans lui, ce serait un
  nettoyage ponctuel, et la vingt-cinquième valeur reviendrait au prochain
  écran.

### Phase 12 : les deux derniers défauts d'accessibilité
*20 septembre · publié en 1.7.4 · demande de fusion #23*

Deux défauts relevés pendant le travail sur le design, signalés à chaque version
sans être corrigés. Rien de nouveau, rien hors de l'interface, aucune reprise de
données.

- **L'anneau de focus était sous son seuil.** C'est la seule marque qu'un
  utilisateur au clavier ait de l'endroit où il se trouve, et il exige 3:1
  contre ce qui l'entoure. Les trois règles de la feuille étaient fautives, en
  miroir : la règle globale, qui couvre tout élément interactif de
  l'application, posait le turquoise, à **2,14:1** sur un panneau clair ; les
  deux autres posaient le bleu, à **1,93:1** sur un panneau sombre.
- **Les deux couleurs de marque se partagent exactement les deux thèmes.** Le
  bleu mesure 8,20:1 sur un panneau clair, le turquoise 7,40:1 sur un panneau
  sombre, et chacun échoue dans l'autre thème. Un jeton par thème les emploie là
  où elles portent, ce qui corrige les trois règles d'un coup sans rien perdre
  de l'identité.
- **`ImportModal` annonçait ce qu'elle n'était pas.** Elle déclarait
  `role="dialog"` et `aria-modal` sans employer le crochet `useModale` : le
  focus n'y restait pas, Échap ne la fermait pas, et il ne revenait pas à son
  point de départ. Annoncer une fenêtre modale sans se comporter comme telle est
  pire que de ne rien annoncer, un lecteur d'écran disant à l'utilisateur qu'il y
  est enfermé alors qu'il ne l'est pas. C'était la seule des fenêtres de
  l'application dans ce cas.
- **Un neuvième test d'apparence** refuse le retour des deux : une règle de focus
  qui nommerait une couleur hors du jeton, et une fenêtre qui annoncerait
  `aria-modal` sans le crochet.

Une observation faite en vérifiant, qui n'est pas corrigée ici : **le focus ne
se déplace pas dans une fenêtre à son ouverture**, dans aucune fenêtre de
l'application. Le piège fonctionne, la première tabulation entre bien et Échap
rend le focus à son point de départ ; le coût se limite donc à une frappe de
plus. C'est un comportement du crochet, commun à toutes les fenêtres, et non un
défaut de celle-ci.

### Phase 13 : les documents dans la langue du client
*27 septembre · publié en 1.7.5 · demandes de fusion #24, #25 et #26*

Les défauts de cette version n'ont pas été trouvés en relisant l'application,
mais en regardant ses images sur la page Clora du site, remise à jour pour la
1.7.4. Deux s'y voyaient. En les corrigeant, une facture destinée à un client
anglophone en a montré d'autres, présents depuis le début.

- **Le taux de taxe s'écrivait « 9.975 % » pour tous les clients** : point
  décimal anglais et espace française, juste dans aucune des deux langues. Il
  s'écrit désormais « 9,975 % » en français et « 9.975% » en anglais.
- **Quatre champs de recherche sur six coupaient leur texte** en plein mot :
  « Rechercher un numéro ou ur ». Chaque champ trop étroit a reçu sa propre
  largeur. Une largeur commune a été essayée puis écartée : elle faisait passer
  la barre des factures sur deux rangées à la taille d'ouverture de la fenêtre.
  La recherche des dépenses change de texte, « Rechercher une dépense… » :
  l'ancien oubliait la description, que la recherche interroge aussi.
- **La facture anglaise gardait trois traces du français** : « TVH » au lieu de
  « HST », l'espace française devant le deux-points (« Issue Date : ») et le
  signe « N° ». Les mêmes se retrouvaient dans l'objet du courriel, les notes de
  crédit et les numéros d'inscription du pied de page, et le PDF joint
  s'appelait « Facture_… ».
- **Les instructions de paiement ont une version anglaise.** Elle est
  facultative : vide, le texte français s'imprime, comme avant.
- **La page de paiement Stripe suit la langue du client** : « Invoice SHT-… »
  et un message de confirmation en anglais. Un lien déjà créé n'est pas refait
  pour changer de langue, puisqu'il est peut-être déjà dans le courriel du
  client.
- **Huit tests de plus**, dont un nouveau fichier qui relit le gabarit des
  documents pour qu'aucun libellé n'y soit plus écrit en dur. Chacun a été lancé
  sur l'ancien code et y échoue, sauf celui du lien Stripe conservé, qui protège
  une décision et non un défaut.

### Phase 14 : l'interface anglaise
*11 et 12 octobre · publié en 1.8.0 · demandes de fusion #28, #29 et #30*

La 1.7.5 avait mis les documents dans la langue du client ; l'interface, elle,
restait en français. Un utilisateur anglophone ne pouvait donc pas travailler
dans Clora. C'est la première fonction nouvelle depuis la 1.7.0, d'où le
numéro mineur.

- **Chaque utilisateur choisit sa langue**, FR ou EN, sur l'écran de premier
  lancement, à la connexion ou dans l'en-tête. Elle est gardée par compte, et
  suit donc l'utilisateur d'un dossier et d'un poste à l'autre. Un compte neuf
  est en français.
- **Toute l'application suit** : les écrans et leurs fenêtres, les messages du
  serveur, les montants (« $1,149.75 »), le compte rendu de la période, l'écran
  d'activation de licence, et jusqu'à l'alerte de démarrage de l'application
  de bureau, qui suit la langue du système faute de compte connu à ce moment.
- **Les registres CSV d'un anglophone sont en anglais** et suivent l'usage de
  l'Excel anglophone : virgule entre les colonnes, point décimal. Le fichier
  d'un francophone n'a pas changé d'un octet.
- **Les documents ne changent pas** : ils suivent toujours la langue du client.
  Une équipe anglophone facture un client francophone en français.
- **Aucune reprise de données.** Les valeurs enregistrées (statuts, cycles,
  catégories, rôles) restent en français et ne sont traduites qu'à
  l'affichage ; seule une colonne de langue s'ajoute aux comptes, d'elle-même.
- **Le français n'a pas bougé d'un mot.** Le travail s'est fait en quatre
  étapes, et à chacune le texte de chaque écran a été relevé avant et après, puis
  comparé : identique. Cette comparaison a rattrapé une erreur en cours de
  route, la barre de « | Émise le … » effacée dans les listes de factures et de
  devis, avant qu'elle ne soit livrée.
- **Un test garde la traduction** sur tous les écrans et tous les fichiers du
  serveur : un texte sans traduction anglaise, un texte écrit en dur dans un
  écran ou un message du serveur sans équivalent le fait échouer. Dix tests de
  plus en tout.

Trois défauts corrigés en passant, tous antérieurs à cette version : les
boutons « Fermer » de l'aperçu d'une facture et du compte rendu, ainsi que
« Imprimer » du compte rendu, avaient un texte blanc sur fond blanc en mode
sombre ; et un « 0 » s'affichait sous la case « Ajouter un lien de paiement sur
mes factures » quand le paiement en ligne est désactivé.

### Phase 15 : l'accueil au lancement
*3 novembre · publié en 1.9.0 · demande de fusion #32*

Les testeurs ont demandé pourquoi rien ne se passait à l'ouverture de Clora, et
pourquoi il n'y avait pas d'accueil. Il y avait bien la liste des premiers pas,
mais elle se fermait d'un clic sans retour, et le démarrage ne montrait rien
pendant quelques secondes. Trois réponses, toutes retenues :

- **Un écran de démarrage** apparaît dès le double-clic, au logotype de Clora,
  avec « Démarrage de Clora… » et une barre d'attente. Il suit la langue et le
  thème du système, et se ferme quand l'application est prête.
- **Une visite guidée** au premier dossier ouvert par chaque compte : huit
  bulles pour un administrateur, six pour un employé, qui ne voit pas ce que
  son rôle ne lui ouvre pas. Elle se passe d'un clic ou par Échap, se retient
  par compte, et un bouton d'aide dans l'en-tête la relance.
- **Des premiers pas plus visibles** : une barre d'avancement, l'étape suivante
  mise en avant, un avis à la fermeture, et un bouton dans Paramètres pour les
  rouvrir.

Le français existant n'a pas changé d'un mot (relevé avant et après sur tous
les écrans) ; tous les nouveaux textes ont leur traduction anglaise. Trois tests
de plus.

Un défaut corrigé en passant, antérieur à cette version : en mode sombre, le
logotype bleu marine des écrans de configuration, de connexion, de choix du
dossier et de licence se voyait à peine sur le fond foncé. Ces écrans prennent
désormais la variante claire, comme le menu.

### Phase 16 : des sauvegardes fiables
*7 novembre · publié en 1.9.1 · demande de fusion #34*

En préparant le chiffrement des sauvegardes, quatre défauts ont été trouvés et
reproduits sur la 1.9.0. Ils passent avant : chiffrer une sauvegarde qui ne se
restaure pas ne protège rien.

- **Plusieurs dossiers, un seul sauvegardé.** Les dossiers qui envoyaient leurs
  copies au même endroit se gênaient : la copie du premier passait pour
  « récente » aux yeux des autres, jamais sauvegardés automatiquement, et la
  rétention de l'un effaçait les copies de l'autre. Chaque dossier a désormais
  un identifiant permanent, porté par le nom de ses sauvegardes.
- **« Restaurer » ne faisait rien sur une installation récente**, sans aucun
  message.
- **« Restaurer » pouvait écraser le mauvais dossier** sur une installation
  antérieure au multi-dossier qui en avait créé un second.
- **Changer ses identifiants ne laissait aucune trace au journal.**

La restauration montre maintenant ce que contient la copie avant de demander
confirmation, et les copies venues d'ailleurs sont listées à part. Elle a été
vérifiée de bout en bout dans l'application de bureau réelle : demande,
redémarrage automatique, base restaurée, base de secours complète. Le français
existant n'a pas changé ; 22 tests de plus.

Deux défauts corrigés en passant, antérieurs à cette version : la construction
de l'interface supprimait la propriété de flou des fenêtres et des panneaux, si
bien qu'on lisait la page à travers chaque fenêtre de dialogue ; et la
confirmation de restauration affichait « a.m.. » en anglais.

### Phase 17 : des sauvegardes chiffrées et un code de récupération
*7 et 8 novembre · publié en 1.10.0 · demande de fusion #36*

Les deux risques les plus concrets relevés en faisant le point sur la sécurité :
une comptabilité qui part en clair dans le nuage, et un administrateur seul qui
oublie son mot de passe.

- **Sauvegardes chiffrées**, au choix de l'entreprise : une clé tirée par Clora
  et imprimée sur une feuille de secours, comme la clé de récupération de
  BitLocker. Rien en clair n'atteint le dossier synchronisé, les copies déjà
  faites sont chiffrées à l'activation, et la clé n'est demandée que pour
  reprendre sa comptabilité sur un autre ordinateur. Un outil de dépannage
  déchiffre une copie sans Clora.
- **Une alerte au tableau de bord** quand les sauvegardes s'arrêtent : clé
  illisible, dossier synchronisé hors ligne, plus de trois jours sans copie.
- **Un code de récupération**, remis à la création du compte et rappelé aux
  administrateurs existants par les premiers pas. « Mot de passe oublié ? » à la
  connexion l'échange contre un nouveau mot de passe ; il ne sert qu'une fois.

Le français existant n'a pas changé ; 18 tests de plus.

Un défaut corrigé en passant, introduit par la 1.9.1 : en rétablissant le flou
des panneaux, la 1.9.1 avait fait d'eux le cadre des fenêtres ouvertes depuis
l'intérieur. Les deux fenêtres des dépenses (« Ajouter une dépense »,
« Inscrire un déplacement ») restaient enfermées dans le panneau de la liste au
lieu de couvrir l'écran. Tant qu'une fenêtre est ouverte, les panneaux derrière
elle perdent désormais leur flou, que le voile de la fenêtre remplace.

### Phase 18 : la vérification d'ensemble
*11 et 12 novembre · publié en 1.10.1 · demande de fusion #38*

Une relecture complète du logiciel, faite pour répondre à une question simple :
est-il irréprochable ? La suite de tests, l'analyse statique et la compilation
étaient propres. Six défauts sont pourtant sortis d'essais menés dans la vraie
application de bureau et à l'heure de Montréal, deux conditions que les tests
ne reproduisaient pas.

- **La fermeture plantait, et la sauvegarde de fin de journée n'avait jamais
  lieu.** Electron n'attendait pas le travail de fermeture : le processus
  s'arrêtait pendant que la copie démarrait. La fermeture est désormais retenue
  le temps de la sauvegarde, quinze secondes au plus.
- **Le soir, « aujourd'hui » devenait demain.** Les dates du jour étaient lues
  en heure universelle. Dès 19 h ou 20 h au Québec, une pièce était datée du
  lendemain, une facture due le jour même passait en retard, et le 30 du mois
  une facture partait dans la série et la période de taxes du mois suivant.
- **Quitter avant de créer son compte faisait perdre le nom de l'entreprise.**
  Au lancement suivant, le dossier s'appelait « Mon entreprise », sans nom sur
  ses factures ni profil.
- **La facture envoyée par courriel était en A4** au lieu du format lettre.
- **Toutes les factures commençaient par « SHT »**, les initiales de l'éditeur.
  Le préfixe se règle maintenant par dossier ; les dossiers existants gardent
  le leur, les nouveaux reçoivent « FAC ».
- **Des avis de sécurité étaient ouverts** sur des dépendances livrées, sans
  aucune surveillance. Les mises à jour sans rupture sont faites, et Dependabot
  veille.

Pour que ces défauts ne reviennent pas sans bruit, l'intégration continue lance
désormais la vraie application de bureau et rejoue la suite à l'heure de
Montréal. 17 tests de plus.

Ce que la relecture a relevé sans le corriger est consigné à la section 4.

### Phase 19 : Electron 45 et le coffre des secrets
*12 novembre · publié en 1.11.0 · demande de fusion #49*

Electron 42, sur lequel tournait Clora, n'était plus parmi les trois versions
majeures maintenues. Dependabot, activé en 1.10.1, a proposé la 45 avec huit
autres mises à jour ; celles-ci ont été relues, essayées en conditions réelles
(dont de vrais envois de courriel) et fusionnées. Electron a été traité à part,
parce qu'il touchait le coffre des secrets.

- **Le coffre passe aux nouvelles fonctions d'Electron.** La 45 déclare
  obsolètes celles sur lesquelles il reposait, et la 46 les retire. Les
  remplaçantes relisent ce que les anciennes ont chiffré : le mot de passe du
  courriel, la clé Stripe et la clé des sauvegardes d'une installation existante
  restent lisibles.
- **Un secret est rechiffré quand le système le demande**, à sa première
  lecture, pour ne pas être perdu le jour où une ancienne clé ne serait plus
  reconnue.
- **Electron 45**, sans autre changement de code.

Un second essai lance la vraie application à chaque fusion : il pose des
secrets, ferme, relance, et vérifie qu'ils sont relus à l'identique. 12 tests
de plus.

**Éprouvé sous Windows le 12 novembre**, avant toute publication : une
fabrication d'essai installée par-dessus la 1.10.1, sur un poste réel, après
copie du dossier de données. Les secrets déjà enregistrés ont été relus, et le
reste du parcours prévu (courriel de test, choix du dossier de sauvegarde,
aperçu et impression d'une facture, copie du jour à la fermeture) s'est déroulé
sans défaut. C'était la seule vérification que Linux ne pouvait pas donner : le
coffre y est celui du système, non celui de Windows.

### Phase 20 : traçabilité et durcissement
*12 novembre · publié en 1.12.0 · demande de fusion #51*

Le premier lot de ce que la vérification d'ensemble avait relevé sans le
corriger.

- **Le journal d'audit couvre ce qui lui échappait** : dépenses ajoutées,
  modifiées ou supprimées, abonnements, dépôts bancaires imputés ou écartés,
  factures modifiées. Une dépense supprimée y laisse de quoi la reconstituer.
- **L'envoi d'une facture est daté et consigné.** Une facture non payée reste
  modifiable après son envoi ; le formulaire prévient alors que le client a
  l'ancienne version en main, et le journal le note.
- **Un journal de fonctionnement**, dans le dossier de données, garde ce que
  l'application signale, et **un diagnostic se télécharge** depuis Paramètres
  pour le soutien, sans donnée comptable ni secret.
- **Le serveur local refuse tout hôte étranger** et envoie une politique de
  sécurité de contenu ; la fenêtre ne quitte plus l'application et refuse
  toute demande de permission.
- **Un rappel au tableau de bord** tant que les sauvegardes restent sur le même
  disque que la comptabilité.

Vérifié dans la vraie application : les onze écrans, le PDF envoyé par
courriel, une tentative de sortie de la fenêtre et un script injecté, tous deux
bloqués. 17 tests de plus.

### Phase 21 : le niveau référence
*13 novembre · publié en 1.13.0 · demande de fusion #52*

Le second lot relevé par la vérification d'ensemble : ce qui sépare un bon
logiciel de facturation d'une référence.

- **Une date de verrouillage.** Une fois la déclaration de taxes produite,
  l'administrateur clôt la période dans Paramètres : plus aucune facture,
  dépense, note de crédit ni aucun encaissement de la période ne bouge. Une
  facture close s'encaisse toujours et se corrige par une note de crédit. C'est
  SQLite qui fait respecter la règle, comme pour le journal d'audit.
- **Les reçus joints aux dépenses.** Une photo ou un PDF, gardés à côté de la
  base et déposés une fois chacun dans le dossier des sauvegardes, chiffrés si
  elles le sont. Une comptabilité restaurée sur un autre poste retrouve ses
  reçus d'elle-même.
- **De vrais PDF.** Factures, devis, notes de crédit et compte rendu sortent en
  texte réel, au format lettre, imprimés par Chromium : le texte se sélectionne
  et se lit par un lecteur d'écran. La bibliothèque qui les dessinait en image
  est retirée, et l'interface s'allège de près d'un mégaoctet.
- **Renommer et archiver.** Un client s'archive (ou se supprime, s'il ne porte
  aucun document) ; un dossier se renomme ou s'archive depuis l'écran de choix.
- **Les écrans sont essayés.** Un essai pilote l'application comme un
  utilisateur, du premier lancement à l'envoi d'une facture, jusqu'à la clôture
  d'une période et l'archivage d'un client.

Vérifié dans la vraie application : les trois parcours, le PDF d'une facture et
d'un compte rendu de trois pages, et les écrans à 1 280 pixels. Deux défauts
d'affichage vus en chemin sont corrigés. 26 tests de plus.

### Phase 22 : les reçus au comptable
*13 novembre · publié en 1.13.1 · demande de fusion #54*

Les deux petites suites que la phase 21 laissait ouvertes.

- **Les reçus d'une période en une archive.** Depuis Rapports, un clic remet
  au comptable les reçus des dépenses du mois, du trimestre ou de l'année,
  nommés par leur date et leur fournisseur, avec un index qui relie chaque
  fichier à sa dépense. Un reçu introuvable est signalé dans l'index plutôt
  que de faire échouer l'archive.
- **La clôture depuis le rapport de taxes.** Une période terminée se verrouille
  juste après avoir produit sa déclaration, sans passer par Paramètres, et le
  rapport d'une période close le dit.

Vérifié dans la vraie application, et l'archive ouverte par un lecteur ZIP
indépendant, noms accentués compris. 3 tests de plus.

### Phase 23 : Clora gratuit
*6 décembre · publié en 1.14.0 · demandes de fusion #60 et #61*

Après le bilan du 17 novembre, la décision est prise de ne pas vendre Clora :
il devient gratuit, sans essai, sans clé et sans limite de durée.

- **Le contrôle de licence est retiré**, avec tout ce qui le servait : le
  service et sa route, l'intergiciel qui répondait 402, l'écran d'activation, la
  section de Paramètres, le script d'émission des clés et la date de version
  écrite à la compilation. Il n'avait jamais été activé.
- **Le registre des comptes supprime sa table `licence`**, devenue sans usage.
- **La licence du code** autorise désormais l'usage gratuit de l'installateur
  par toute personne ou entreprise ; le code source reste propriétaire.
- **Le bloc de téléchargement du site** annonce Clora gratuit ; le bloc de
  tarification est retiré.

Les 15 tests du contrôle de licence partent avec lui : 490 tests, tous au vert,
et les trois essais de l'application de bureau passent.

### En parallèle : le site web
*Dépôt `safehill-web1`*

- Page de présentation de Clora, annonçant le produit à venir.
- Page Clora remise à jour le 27 septembre : captures refaites sur l'interface
  actuelle, tirets cadratins retirés, deux fonctions ajoutées.
- Images rangées, allégées et converties.
- Lisibilité corrigée : 92 défauts de contraste relevés puis repris.
- Référencement complété : `robots.txt`, plan de site, images de partage.
- Politique de confidentialité réécrite selon la Loi 25 québécoise.

---

## 3. Ce qui reste à faire avant de diffuser

Clora est gratuit (phase 23) : il n'y a plus de vente à préparer, ni clé de
licence à poser. Restent trois points, dont aucun n'est du développement.

### 3.1 Terminer les tests utilisateurs
**En cours. C'est l'étape actuelle.**

Faire installer Clora par des utilisateurs réels et recueillir leurs retours.
Il manque une donnée que rien ne consigne encore : combien de testeurs s'en
servent chaque semaine.

### 3.2 Mettre le téléchargement sur le site
La page Clora de safehilltechnologies.ca dit « Bientôt disponible ». Le bloc
`docs/telechargement-site-web.html`, qui annonce Clora gratuit, se colle à sa
place ; son bouton sert toujours la dernière version.

### 3.3 Acheter un certificat de signature de code
**Facultatif, mais l'avertissement Windows fait fuir des utilisateurs.**

Sans certificat, Windows affiche « Windows a protégé votre ordinateur » à chaque
installation. Rien n'est cassé, mais une personne qui découvre le logiciel peut
s'arrêter là.

**Un piège à régler avant l'achat :** depuis juin 2023, la clé privée d'un
certificat de signature de code doit résider sur du matériel certifié : une clé
USB, ou un service infonuagique. **Un exécuteur GitHub n'a pas de port USB.**
Acheter un certificat livré sur jeton matériel sans avoir prévu ce point rendrait
la signature impossible depuis le workflow de publication actuel.

Deux issues : un service de signature infonuagique (eSigner chez SSL.com, par
exemple), ou un exécuteur auto-hébergé sur une machine Windows qui porte le
jeton.

À noter : aucun certificat ne fait disparaître l'avertissement du jour au
lendemain : la réputation se construit avec les téléchargements. Depuis 2024,
Microsoft traite de la même façon les certificats de validation
d'organisation et les certificats EV, plus chers : payer un EV n'écarte plus
l'avertissement d'emblée.

---

## 4. Ce qui reste à faire, sans bloquer

### Dans l'application

| Sujet | Effort estimé | Pourquoi |
| --- | --- | --- |
| **Frais Stripe repris en dépenses** | Petit | Les frais sont prélevés sur le versement, pas sur la facture. La dépense reste à saisir à la main |
| **Rapprochement bancaire : fenêtre de dates** | Environ une journée pour les trois | ± 3 jours entre l'échéance et le dépôt, au lieu d'aucune considération temporelle |
| **Rapprochement : tolérance de montant** | | Pour absorber des frais retenus ou une conversion, là où seul le montant exact est reconnu |
| **Rapprochement : classement des candidats** | | Plusieurs propositions ordonnées, au lieu d'une correspondance binaire |

#### Relevé par la vérification d'ensemble du 12 novembre

Les deux lots qu'elle avait relevés sont faits : traçabilité et durcissement
(phase 20), puis verrouillage, reçus, PDF, archivage et essais des écrans
(phase 21). Les deux petites suites que la phase 21 laissait ouvertes le sont
aussi, en 1.13.1 (phase 22) : les reçus d'une période se remettent au comptable
en une archive, et la période se verrouille depuis le rapport de taxes. Il ne
reste rien de ce que la vérification avait relevé.

> **Réserve sur une quatrième idée** souvent proposée : la détection des
> inversions de chiffres n'a presque aucune valeur ici. Elle attrape les
> coquilles humaines, or les deux côtés du rapprochement sont produits par des
> machines : le montant vient de la facture calculée par le logiciel, le relevé
> vient de la banque. Personne ne retape rien.

### Sur le site web

| Sujet | Pourquoi |
| --- | --- |
| **La version anglaise est invisible pour Google** | Les traductions vivent dans un objet JavaScript et ne s'affichent qu'au clic : les moteurs n'indexent que le français. Correction : de vraies pages `/en/`. À revoir au lancement, quand le référencement anglophone commencera à coûter quelque chose |
| **Tailwind chargé par CDN** | Environ 400 Ko de JavaScript qui compilent le CSS dans le navigateur du visiteur, à chaque visite. Corriger impose une étape de compilation, écartée pour garder le site modifiable à la main |
| **Code dupliqué dans dix pages** | Nav, pied de page et logique thème/langue recopiés : ajouter une entrée de menu touche sept fichiers |

### Administratif

- **Faire relire la politique de confidentialité** par quelqu'un de compétent en
  Loi 25. Deux éléments restent à compléter dans le fichier : le nom de la
  personne responsable de la protection des renseignements, et les durées de
  conservation.
- **Mettre le site à jour** après chaque publication, si le lien de
  téléchargement doit apparaître. Le nom de fichier fixe rend cette étape
  indolore : `/releases/latest/download/Clora-Installateur.exe` sert toujours la
  dernière version.

---

## 5. Ce qui n'a jamais été vérifié sur un vrai Windows

Par honnêteté, ces points sont éprouvés par des tests automatisés mais n'ont
jamais été observés sur une machine réelle :

- **Le bandeau de mise à jour, cas positif.** Il n'a jamais été observé sur un
  vrai Windows : jusqu'à la 1.5.1, aucune version plus récente n'existait à
  annoncer. La 1.14.0 en offre l'occasion sur toute installation restée en
  1.13.1.
- **Le redémarrage après restauration d'une sauvegarde.** Vérifié de bout en
  bout dans l'application de bureau sous Linux depuis la 1.9.1 : la restauration
  s'applique et l'application redémarre seule. Reste à le voir sous Windows.

Ce sont deux choses à regarder pendant les tests utilisateurs.

La phase 21 en ajoute quatre, éprouvées sous Linux dans la vraie application :

- **Un reçu ouvert dans la visionneuse de Windows**, par le bouton « Ouvrir » de
  la fenêtre des pièces justificatives, photo comme PDF.
- **Le PDF d'une facture envoyée par courriel**, ouvert chez le destinataire :
  polices, logo, accents, et texte sélectionnable.
- **Le compte rendu téléchargé** : l'enregistrement doit proposer de choisir
  où ranger le fichier.
- **Une sauvegarde avec des reçus**, dans un dossier OneDrive : le sous-dossier
  `clora-pieces-…` doit y apparaître, et ses fichiers être chiffrés si la
  protection est active.

Deux autres points figuraient ici et n'y sont plus, observés le 12 novembre sur
un poste Windows, lors de l'essai d'une fabrication installée par-dessus la
1.10.1 :

- **La sauvegarde à la fermeture.** Jusqu'à la 1.10.0, elle n'avait jamais lieu.
  La copie du jour était bien là après la fermeture de Clora.
- **Les secrets après le passage à Electron 45.** Les secrets déjà enregistrés
  ont été relus par le nouveau coffre.

Un seul poste a fait cet essai : il reste à le confirmer chez les autres
testeurs à la publication, chacun gardant sa feuille de secours sous la main.

---

## 6. Ce qui a été volontairement écarté

Ces décisions ont été prises après analyse. Elles sont consignées pour ne pas
être rediscutées sans raison nouvelle, et rouvertes si une raison nouvelle
apparaît.

### Le réconciliateur financier hors-ligne
*Proposé par des collègues, écarté.*

Un utilitaire qui rapproche **deux fichiers quelconques** avec des tolérances
paramétrables. L'idée est bonne, mais **ce n'est pas le même acheteur** : le
client de Clora est une PME qui émet ses factures ; le client du réconciliateur
est un comptable qui arbitre entre des données qu'il n'a pas produites. Cette
personne n'achètera pas une licence de facturation pour obtenir un écran.

S'y ajoute l'échelle (100 000 lignes contre 5 000 aujourd'hui) et le calendrier :
ouvrir un second produit avant d'avoir vendu le premier serait prématuré.

Ce qui reste juste dans l'intuition : le refus du nuage par les départements
financiers est réel. C'est exactement l'argument qui porte déjà Clora.

*Analyse complète dans [`Plan/idees-en-attente.md`](../Plan/idees-en-attente.md).*

### La mise à jour automatique
Écartée tant que l'application n'est pas signée. `electron-updater` exécuterait
un binaire dont l'origine n'est vérifiée par rien. Sur un logiciel qui détient la
comptabilité d'une entreprise, ce n'est pas acceptable. Redeviendra envisageable
le jour où un certificat existe.

### Le multi-entreprise par colonne
Une colonne `entreprise_id` aurait imposé de filtrer 81 requêtes. Un seul `WHERE`
oublié aurait montré les factures d'un client à un autre. Un fichier par dossier
rend le cloisonnement physique.

---

## 7. Les décisions structurantes, en résumé

Pour qui reprendrait le projet, voici ce qui ne doit pas être défait sans mesurer
ce qu'on perd :

1. **Les montants sont figés à l'émission.** Ne jamais recalculer une pièce
   comptable à la lecture.
2. **Les montants dérivés ne sont pas stockés.** Un solde conservé finit par
   diverger sans que rien ne le signale.
3. **Le journal d'audit est en ajout seul, garanti par la base**, pas par
   l'absence d'une route.
4. **Un fichier de base par dossier d'entreprise.**
5. **Aucun appel sortant, sauf la vérification de version**, et elle se coupe.
6. **L'argent ne transite jamais par Clora.** Être intermédiaire de paiement
   relèverait d'un tout autre régime réglementaire.
7. **La compilation a lieu sous Windows**, parce que `sqlite3` est natif.

---

## 8. Prochaine étape

**Faire installer la 1.14.0 par les testeurs, mettre le téléchargement sur le
site, et compter qui s'en sert.**

La 1.14.0 rend Clora gratuit. Pour les testeurs, rien ne change à l'usage : le
contrôle de licence n'avait jamais été activé, et aucun écran qu'ils
connaissent ne disparaît. Ceux qui restent en 1.13.1 devraient voir le bandeau
de mise à jour : c'est l'occasion de l'observer enfin sur un vrai Windows
(section 5). Il faut ensuite coller le bloc de téléchargement sur le site, à la
place de « Bientôt disponible », et suivre le nombre de téléchargements et
d'utilisateurs encore actifs après un mois.

La 1.13.1 ajoute deux gestes à l'écran Rapports : les reçus de la période en
une archive, et la clôture de la période depuis le rapport de taxes. Il faut
demander à un testeur d'ouvrir l'archive dans l'explorateur de Windows : les
noms de fichiers accentués doivent s'y lire correctement.

La 1.13.0 change ce qu'ils voient : un trombone pour joindre les reçus aux
dépenses, une section « Clôture des périodes » dans Paramètres, l'archivage des
clients et des dossiers, et des PDF dont le texte se sélectionne. Il faut leur
demander d'ouvrir un reçu joint, de regarder le PDF d'une facture qu'ils
s'envoient à eux-mêmes, et de vérifier que les reçus apparaissent dans leur
dossier de sauvegarde (section 5). Rien ne se verrouille tant qu'ils ne posent
pas eux-mêmes une date.

La 1.12.0 ne change presque rien à ce qu'ils voient : un avertissement avant de
modifier une facture déjà envoyée, un rappel au tableau de bord tant que leurs
sauvegardes restent sur le même disque, et un bouton « Télécharger le
diagnostic » dans Paramètres, à utiliser quand ils signalent un problème. Le
reste se passe dans le journal d'audit et dans le durcissement du serveur
local. Il faut leur demander si un lien, un aperçu ou une impression a cessé de
fonctionner : c'est là que la nouvelle politique de contenu se ferait sentir.

La 1.11.0 passe à Electron 45 et change la façon dont le coffre du système garde
leurs secrets. Un poste Windows l'a essayée avec succès ; il faut leur demander
de vérifier, après la mise à jour, qu'aucune alerte de clé illisible n'apparaît
et qu'un courriel de test part, feuille de secours sous la main.

La 1.10.1 corrige six défauts sortis d'une relecture complète, dont deux qui
touchaient leur quotidien sans qu'ils puissent le deviner : la sauvegarde de fin
de journée n'avait jamais lieu à la fermeture, et toute pièce saisie le soir
était datée du lendemain. Il faut leur demander de **vérifier les dates des
pièces saisies après 19 h** depuis qu'ils utilisent Clora, surtout en fin de
mois, et de regarder, après avoir fermé l'application, si une copie du jour est
bien apparue dans leur dossier de sauvegarde (voir la section 5). Leurs factures
gardent le préfixe « SHT » ; ils peuvent désormais le remplacer dans Paramètres.

La 1.10.0 leur propose de protéger leurs sauvegardes par une clé et remet à
chaque administrateur un code de récupération : il faut s'assurer qu'ils
impriment bien la feuille de secours, et qu'elle se comprend sans aide. Elle
corrige aussi les fenêtres des dépenses, déplacées par la 1.9.1.

La 1.9.1 a rendu la restauration sûre : jusque-là, il fallait leur demander de
ne pas s'en servir. Un essai de restauration sur un vrai Windows, avec des données
de test, reste à faire par l'un d'eux (voir la section 5).

La 1.9.0 répondait à leur dernière question, l'absence d'accueil au lancement.
Il reste à savoir si la réponse leur convient : l'écran de démarrage apparaît-il
assez tôt sur leur machine, la visite guidée les aide-t-elle ou est-elle de
trop, et les premiers pas sont-ils désormais remarqués.

Leurs trois premières demandes sont livrées : le compte rendu de la période, le
profil du dossier, et le sérieux du design. Le reste (le certificat, les
améliorations du rapprochement bancaire) attend la suite de ce
retour, et devrait être priorisé par lui.

**Côté développement**, les deux protections décidées après le point sécurité
sont livrées en 1.10.0, et les défauts de la vérification d'ensemble corrigés en
1.10.1. Restent, dans l'ordre : le certificat de signature, puis les mises à
jour automatiques qu'il rendra possibles ; la relecture juridique et comptable.
Ce que la vérification a relevé sans le
corriger attend une décision, point par point (section 4). Le passage à
Electron 45 est fait, éprouvé sous Windows et livré en 1.11.0. Le premier lot
relevé par la vérification d'ensemble, traçabilité et durcissement, est livré
en 1.12.0. Le second (verrouillage des périodes, reçus joints, vrais PDF,
renommage et archivage, essais des écrans) est livré en 1.13.0. Ses deux
petites suites (les reçus d'une période en archive, la clôture depuis le
rapport de taxes) sont livrées en 1.13.1.

**Tout ce qui avait été relevé en corrigeant le design est fait** : les polices
embarquées en 1.7.2, l'échelle d'espacement en 1.7.3, l'anneau de focus et la
dernière fenêtre non conforme en 1.7.4.

En 1.7.4, ce document affirmait qu'il ne restait aucun défaut identifié. La
1.7.5 a prouvé le contraire : ses défauts ne se voyaient que sur le document
d'un client anglophone, et aucun testeur ne les avait signalés, sans doute parce
qu'ils facturent en français.

La 1.8.0 déplace la question. **Il faut maintenant qu'un testeur travaille en
anglais**, idéalement quelqu'un dont c'est la langue : une traduction relue par
son auteur dit ce qu'il voulait dire, pas forcément ce qu'un comptable
anglophone attend de lire. Les écrans les plus denses (Paramètres, Rapports, le
compte rendu) sont ceux où un terme mal choisi se remarquera d'abord. Un testeur
qui ouvre un registre CSV anglais dans son Excel dira aussi si le format tient
chez lui.

---

*Document maintenu par Safehill Technologies. Dernière mise à jour :
6 décembre 2026.*
