Installation de linux sur PC île de france, problème de son

J'ai réalisé une installation de Linux Mint avec un bureau Mate su rle PC Unowhy Y13 de 2022. Tout foncionne parfaitement, le PCest très rapide, l'autonomie approche les 4 heures. Même si Mate est connu pour être un bureau plutôt léger, la différence avec Windows 11 est énorme.

Il me reste un petit problème que je n'arrive ps à résoudre. Dès que je touche aux réglages du son, il se coupe. C'est comme si les paramètrage sautaient. J'ai lu des tonnes de forum, j'ai essayé tout un tas de solution, mais je crois que le problème vient du pilote lui-même. La carte son associée au processuer est la Intel Corporation Celeron/Pentium Silver Processor High Definition Audio. Le pilote est le sof-essx8336. Je pense que le pilote n'est pas encore au point

La seule solution que j'ai trouvé pour le moment est de relancer à la main ALSA

sudo alsa force-reload




Police d'icones

J'ai cru comprendre que le framework pour mon site, Foudation Zurb, n'est plus maintenu. Je voulais utiliser des icones récentes comme mastodon et bluesky, mais ça n'existe pas dans leur liste d'icones disponibles.

Dès lors j'ai deux solutions. Passer sur Bootstrap ou me créer ma propore police d'icones.

Comme je n'ai pas la force de tout refaire, j'ai choisi la deuxième solution. Et finalement, c'est très très faclle

J'ai commencé par récupérer les icones au format svg, je les ai tout simplement téléchargés sur le site de bootstrap
Et puis j'ai créé ma police sur le site fontello



