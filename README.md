# Roue de la fortune Chicken Square

- `/` : la roue (avis Google → code caissier → lancer → gain récupérable tout de suite)
- `/caisse` : liste de tous les gains, recherche par numéro, validation des retraits (code caissier)

Les gains, chances, code caissier et durées sont dans Supabase (projet zizou-fidelite, table `fidelite.wheels`, shop `chickensquare`).
Site statique : aucun build, Vercel sert les fichiers tels quels.
