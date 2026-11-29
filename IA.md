# TP 1 — Utilisation de ChatGPT

J’ai demandé à ChatGPT de m’expliquer le TP, de poursuivre l’implémentation, de lancer les essais et de rédiger le courriel de rendu. L’adaptateur JSON, le squelette du client REST et l’exemple d’exception viennent du cours. ChatGPT a complété le client, adapté le backing bean et la page JSF, et proposé le rôle « Dépanneur Wi-Fi à la maison ».

Les demandes ci-dessous sont reformulées en français à partir de mes messages d’origine.

## 1. Comprendre le sujet et préparer les étapes

**Problème rencontré.** Je voulais comprendre le but du TP et l’ordre des étapes.

**Raison de l’utilisation de l’IA.** J’ai demandé une explication et un plan de travail.

**Demandes reformulées en français**

1. J’ai déjà fait cette étape dans un autre contexte. Explique-moi maintenant le but du TP 1.
2. Comment allons-nous faire ? Donne-moi les étapes pour terminer le TP.

**Réponse de l’IA (extraits)**

> F TP 1, kaytsift question l Gemini b requete HTTP, w kayrje3 jawab dyalo l'interface.

> Ghadi nchra7o `system_instruction`, `contents`, `role`, `parts` w `text`, w 3lach l'historique kayt3awed ytsift.

**Ce que vous avez appris.** J’ai compris que l’application envoie ma question à Gemini par une requête HTTP. Pour continuer une conversation, elle renvoie aussi les messages précédents.

## 2. Implémenter l’appel à Gemini et le mode debug

**Problème rencontré.** L’application du TP 0 devait appeler Gemini et afficher les échanges JSON.

**Raison de l’utilisation de l’IA.** J’ai demandé à ChatGPT de continuer la réalisation. Son intervention a inclus l’écriture du code.

**Demande reformulée en français.** Continue.

**Réponse de l’IA (extrait)**

> Code dyal TP 1 tkteb f projet jdid: appel Gemini, affichage JSON w role bonus **“Depanneur Wi-Fi a la maison”**.

**Ce que vous avez appris.** J’ai compris que le programme lit la clé dans `GEMINI_KEY`. Le mode debug permet de voir le JSON envoyé et celui reçu, ce qui aide à vérifier la structure des messages.

## 3. Configurer et tester l’application

**Problème rencontré.** Il restait à tester l’application dans Payara avec une clé Gemini et à vérifier les deux cas d’erreur de l’énoncé.

**Raison de l’utilisation de l’IA.** J’ai demandé à ChatGPT de lancer les essais. ChatGPT a configuré la clé déjà existante, effectué les appels et restauré les fichiers modifiés pour les essais.

**Demande reformulée en français.** Fais ces étapes. Si tu as besoin que je fasse quelque chose, dis-le-moi.

**Réponse de l’IA (extrait)**

> Jouj erreurs tsajlo mn Gemini: **cle invalide** w **role `system` ma m9boulch**. Rje3t les fichiers s7a7 b Git, w build final daz.

**Ce que vous avez appris.** J’ai compris qu’une clé invalide bloque l’accès à l’API, alors qu’un rôle invalide pose un problème dans le JSON de la requête. `git restore` permet de retrouver la version qui fonctionnait après ces essais.

## 4. Préparer et envoyer le courriel

**Problème rencontré.** Il fallait rassembler les réponses et les résultats des essais dans le corps du courriel en français.

**Raison de l’utilisation de l’IA.** J’ai demandé à ChatGPT de préparer le texte et de l’envoyer.

**Demande reformulée en français.** Envoie le courriel à l’enseignant.

**Réponse de l’IA (extrait du courriel rédigé)**

> Bonjour Monsieur Grin,
>
> Voici mon TP 1

**Ce que vous avez appris.** J’ai compris que le courriel doit contenir le lien GitHub et les résultats demandés directement dans le texte, avec des explications sur ce qui a été testé.

ChatGPT a également aidé à remettre cette déclaration en forme après le retour de l’enseignant.
