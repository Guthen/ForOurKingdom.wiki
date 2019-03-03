## Comment créer une unité ?
Pour créer une unité, il faut tout d'abord une image (avec l'extension .png) et en taille : 32x32 pixels.
Une fois l'image créée, il faut l'importer dans le dossier du jeu suivant : "images/units/".

L'importation est faîtes, au démarrage, le jeu va automatiquement importer l'image. Il faut désormais créer l'unité, pour ce faire, il faut se rendre dans le dossier : "units" et créer un script en .lua comportant le nom de l'unité. 
Une fois le fichier créé, ouvrez-le et vous copier-collez le script suivant :

`return`
`{`

	img = Image["NomDeL'Image"], -- son nom d'image (sans l'extension)

	deadImg = Image["NomDeL'Image"], -- son image à la mort de celui-ci (optionnel) (fonctionne seulement si dieToFirstKill = true)

	name = "NomDeL'Unité", -- son nom dans le jeu

	hp = 100, -- ses points de vie

	dmg = 10, -- ses points de dégats infligés

	spd = 1, -- sa vitesse (1 = normal, inférieur à 1 = lent, supérieur à 1 = rapide)

	attackRate = 1, -- en combien de secondes attaque t'il

	cost = 3, -- combien l'unité coûte en or

	isFly = false, -- s'il vole 

	targetFly = true, -- s'il peut attaquer les unités volantes

	targetGround = true, -- s'il peut attaquer les unités terrestres

	followTarget = false, -- s'il peut suivre sa cible (optionnel)

	attackBase = true, -- s'il peut attaquer la base adverse (optionnel)

	canBeTarget = true, -- s'il peut être pris pour cible (optionnel)

	dieToFirstKill = false, -- s'il meurt à son premier "kill" (optionnel)

	fxOnDead = false, -- si quand il meurt, laisse apparaître un 'fx' 

	animSpd = .07, -- temps en secondes avant de passer à la prochaine image si vous avez une animation (optionnel)

        range = 0, -- la portée (en case) de l'unité (supérieur à 0, l'unité attaque à distance; si égal à 0 l'unité est attaque au combat rapproché) (optionnel)

	onSpawn = function() -- fonction exécuté à l'appariton de l'unité (optionnel)
	end,

	onDestroyed = function() -- fonction exécuté à la mort de l'unité (optionnel)
	end,

        onEnemyKilled = function() -- fonction exécuté quand votre unité tue une autre unité (optionnel)
        end,
`}`

Vous avez juste à modifier les valeurs précédentes en suivant les instructions et à essayer l'unité en jeu.
À noter que les valeurs où le commentaire indique : "(optionnel)" sont complètements facultatives et peuvent être enlevés si vous ne les utilisez pas.

Si votre unité n'apparaît pas en jeu, allez dans le script : "lua/players.lua" et ajoutez le nom de votre unité dans les variables "self.P1.units" et "self.P2.units" en n'oubliant pas les guillemets ainsi que les virgules.

Si vous avez des erreurs provenant de votre script d'unité, vérifiez que vous n'avez pas oublié des virgules ou que vous n'avez pas laissé des valeurs vides.
