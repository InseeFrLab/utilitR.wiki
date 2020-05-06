# Réunion avancement

## Participants

* Mathias André
* Antoine Dreyer
* Gilles Fidani
* Lino Galiana
* Gaëlle Génin
* Claire Legroux
* Romain Lesur
* Pierre Lamarche
* Olivier Meslin
* Benoit Rouppert

## CR sur l'avancement du projet

* quelques grosses fiches restent à réaliser (tidyverse, cartographie, rmarkdown)
* début de création d'un *package* pour télécharger des données d'Insee.fr, qui contient également les données utilisées comme exemple dans la documentation.
* la partie 1 reste à faire (R à l'Insee), plus tard après déploiement d'AUS V3.

Les objectifs que le groupe s'est fixé

+ fin partie 3 d'ici début juin (hors fiche carto)
+ fin juin pour la partie 1
+ diffusion de la doc en septembre

Une interrogation sur le blocage de la rédaction de la partie 1 dû au fait qu'AUS V3 n'est pas encore en prod (il le sera fin juin, des tests seront lancés avant).

Certains détails techniques peuvent modifier les préconisations (clé ssh, Rstudio, ...). De plus, il y a un réel besoin d'être connecté à l'environnement, pour faire des captures d'écran, simuler l'expérience utilisateur (UX).

La plus value des remarques et des conseils est souligné. Il faudrait peut être aller plus loin, et identifier notamment les usages des agents. Une question sur la position du guide des bonnes pratiques (en fin de doc) est posée. Il sera relativement aisé de réorganiser le document après coup. La nécessité de distinguer petites et grosses fiches semble également faire consensus.

Il faudrait également veiller à faire la distinction entre les bonnes pratiques d'ordre général, et les bonnes pratiques sur des opérations particulières, comme les jointures par exemple.

Il faut signaler dans le document qu'utilitR est réalisé (notamment) par des membres de LS2, qu'il s'agit d'un travail collaboratif, qui a vocation à évoluer. Il faut veiller à facilité la mise en relation des membres du réseau avec tous les agents désireux de prendre contact avec eux.


La question de la diffusion papier est posée. Le document pdf laisse l'opportunité aux agents d'imprimer, selon leurs besoins et leur mode de travail.

## Public cible

La nécessité d'une url stable, sur un gitlab insee.fr par exemple, est soulignée et largement acceptée.

Une discussion s'est engagée sur la reprise d'éléments soumis à licence (formation de Julien Barnier et supports de formation du MTES). Il serait peut être intéressant de voir + loin que la licence : si le projet est utile pour toute la communauté (hors Insee), il serait judicieux de le diffuser largement, de le rendre public (au moins partiellement, certaines partie n'ayant pas vocation à sortir de l'Insee).

La question de l'infrastructure pour le déploiement de la documentation est également posée : sur le gitlab "de prod" qui commence à être déployé ? celui qui a vocation a reprendre les éléments de gforge ? Il existe plusieurs supports potentiels de diffusion. Il faut pour cela se renseigner sur les procédures d'alimentation du gitlab / github Insee. Pour gitlab, une demande est à adresser à Mylène Chaleix, cc Juliette Fourcot, Franck Cotton et Denis Marchal

## Démarche du projet

La démarche atypique (*bottom up*) est mise en avant. Celle ci repose notamment sur une procédure de revue par les pairs.

Des questions se posent sur la maintenance et la mise à jour du projet. Il serait également intéressant que cette initiative donne lieu à une appropriation par la hiérarchie.

La question de l'organisation de la gouvernance et la supervision du projet est importante.

La démarche a rencontré un franc succès, les participant ont (unanimement?) apprécié cette façon de collaborer, et souhaitent l'encourager à l'avenir (pas seulement pour R, mais pour d'autres projets).

2 visions du projet. Il s'agit à la fois d'un produit de documenation, mais aussi d'une sorte de POC, une initiative qui "part d'en bas".

Il faudrait mettre en avant le principe de cette démarche, et trouver des moyens de promouvoir ce type d'initiative (voir de les encourager). Ce serait dommage de ne pas capitaliser dessus.

Le niveau d'exigence / d'approbation que s'impose le groupe est relativement élevé. Il pourrait être intéressant de réfléchir au principe de démarche *inner source* (mettre en oeuvre les pratiques de l'*open source* au sein d'une organisation). Ceci suppose une structuration qui reste à penser et à mettre en place pour les projets qui suivent ce mode de dvpt. Des difficultés de coordination / urbanisation des projets qui se recouvrent parfois sont à anticiper.

Un équilibre est à trouver : il faut à la fois ancrer la démarche pour la rendre visible, "l'institutionnaliser", sans pour autant casser la démarche collaborative.

*off record* : il ne faudrait pas que le COPS s'approprie le sujet. Le faire porter par LS2 semble plus pertinent (profiter de la liberté du réseau).

Le réseau LS2 doit faire la publicité d'utilitR, faire connaitre le projet.

La question de l'adossement par l'Insee de ce projet est posée, afin de le rendre plus officiel. Si LS2 est adossé, ça le rend officiel. Si on veut aller + loin, il faut inclure la formation (en faire éventuellement un support de cours). Dans ce cas, utilitR devient une référence. La documentation pourrait être fournie par l'Insee avec tampon LS2. En discuter avec la formation permettrait déjà d'engager des échanges. Il est fait mention d'une initiative un peu similaire à l'université de Rennes. On peut également imaginer la présentation du projet lors de séminaires, en faire un sujet de présentation.

Se pose également la question de la reconnaissance du réseau LS2.

LS2 est un réseau **de l'Insee**. On pourrait envisager de créer un logo LS2 qui mentionnerait l'institut. Cela permettrait déjà d'identifier des contacts. LS2, c'est l'animation d'un réseau avec son coté informel. LS2 permet de sortir du cadre de travail de son unité. Le réseau ne peut vivre qu'au travers de ses membres et de leur dynamique. Il pourrait y avoir une plus grande reconnaissance du réseau grace à utilitR, et réciproquement.

Pour autant, il ne faut pas oublier l'origine du projet, en auto saisine. Il y a un enjeu de définir un objectif et de le formaliser. LS2 pourrait être MOA d'utilitR. Il y a une certaine importance à "l'inscrire dans le marbre" et à communiquer dessus. Les directions de l'Insee verraient ainsi qu'avoir un pied dans le réseau permet d'avoir un impact sur certains sujets (pas seulement R, mais d'autres à venir).

Un comité de pilotage **horizontal** semble nécessaire pour la bonne gestion du projet. Attention toutefois au vocable MOA/MOE, généralement associé à une démarche *waterfall* (descendante), en orthogonalité avec la démarche du projet utilitR. L'usage du vocable peut cependant constituer une forme de cheval de troie, et rendre les choses intelligibles. Il faut passer d'une logique où une MOA est seule propriétaire, à un projet qui vise la création d'un "bien commun". La difficulté du glissement sémantique est signalée.

On pourrait presque penser cela comme une assemblée de copropriétaire (en faisant abstraction de la pénibilité de ce type de réunion). Dans une communauté open source, tout le monde est propriétaire de ce qui est produit. Il faut pour cela être au clair sur nos objectifs. Nous avons contractualisé que nous donnons 5 à 10 % de notre temps de travail pour LS2. Il est important de le signaler, car cela permet de lever une grande partie des ambiguités et des difficultés de ce type de collaboration (arbitrage entre travail de l'unité de rattachement, et travail pour le réseau). LS2 est la pour aider les initiatives à vivre, mais il faut que le projet écrive ses propres règles de gouvernance (ce qui a déja été initié).

Un référence au projet `Opposum` est faite concernant le mode de gouvernance transversale (à compléter, je n'ai pas bien compris)

La généralisation de la démarche devrait être reportée à plus tard. Il faut dans un premier temps faire vivre le projet. Il pourra servir d'exemple par la suite.

Concernant l'appel à de nouvelles candidatures, on notera que la relecture est déjà une forme de contribution, tout comme l'expression d'un avis sur une *issue*.

Point d'attention : ne pas se fixer trop d'objectifs, ou d'objectifs trop ambitieux.

Il est également important de réfléchir à l'articulation entre utilitR et USSR. Il ne faudrait pas que le projet génère des conflits.

## Appropriation par les agents.

Une documentation avec le logo Insee, versionnée et millésimée est de nature à rassurer les agents. Il serait également utile de se renseigner pour une éventuelle diffusion sur EPSILON (site documentaire/archivage). Le concept de document à lucarne est avancé.

## Divers

Une activité de convivialité réunissant les membres du projet est envisagée, afin de saluer les efforts individuels et collectifs, et créer du lien entre les participants. Les modalités restent à définir.

## Réunion suivante

La date du 10 juin est annoncée, et devrait faire l'objet d'une confirmation dans les jours à venir.

