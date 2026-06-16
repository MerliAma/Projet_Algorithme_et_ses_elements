Variables
    c : caractère
    longueur, nbMots, nbVoyelles : entier

Début

    longueur ← 0
    nbMots ← 1
    nbVoyelles ← 0

    Lire(c)

    TantQue c <> '.' Faire

        longueur ← longueur + 1

        Si c = 'a' OU c = 'e' OU c = 'i'
           OU c = 'o' OU c = 'u' OU c = 'y'
           OU c = 'A' OU c = 'E' OU c = 'I'
           OU c = 'O' OU c = 'U' OU c = 'Y' Alors
               nbVoyelles ← nbVoyelles + 1
        FinSi

        Si c = ' ' Alors
            nbMots ← nbMots + 1
        FinSi

        Lire(c)

    FinTantQue

    Afficher("Longueur = ", longueur)
    Afficher("Nombre de mots = ", nbMots)
    Afficher("Nombre de voyelles = ", nbVoyelles)

Fin