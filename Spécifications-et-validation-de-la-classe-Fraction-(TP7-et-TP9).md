### Vandermeulen Arnaud 2TM1

## TP7 : Classe Fraction

Voici le [lien](https://github.com/Nineuja/DEV1/blob/main/TP7.py) du code de l'implémentation de la classe fraction. Les surcharges d'opérateurs supplémentaires (Bonus) n'ont pas été implémentées

Les fractions sont simplifiées directement à l'initialisation. Donc en aucun cas, une fraction ne devrait apparaître sous une forme non simplifiée.

## TP9 : Validation

## J'ai générer une grosse partie des tests grâce à ChatGpt en filtrant les tests par moi même. Le tableau en MarkDown est aussi généré par ChatGpt sur une base faites main. Les tests de TypeError ne sont fait qu'au niveau de l'init, suivant les pré-conditions et les erreurs de divisio par zéro sot déjà gérées, en amont, dans l'init.

| **Méthode**              | **Valeurs de test**                   | **Retour des tests**                     |
|--------------------------|---------------------------------------|------------------------------------------|
| **__init__()**           | Fraction(34, 58)                      | Fraction(17, 29)                         |
|                          | Fraction()                            | Fraction(0, 1)                           |
|                          | Fraction(-27, -29)                    | Fraction(27, 29)                         |
|                          | Fraction(13, -21)                     | Fraction(-13, 21)                        |
|                          | Fraction(3, 0)                        | ValueError                               |
| **__str__()**         | Fraction(34, 58)                      | "17/29"                                  |
|                          | Fraction(1, 4)                        | "1/4"                                    |
|                          | Fraction(-1, 2)                       | "-1/2"                                   |
|                          | Fraction(4, 4)                        | "1"                                      |
|                          | Fraction(1, -5)                       | "-1/5"                                   |
|                          | Fraction(-1, -2)                      | "1/2"                                    |
|                          | Fraction(0, 10)                       | "0"                                      |
| **as_mixed_number()**| Fraction(7, 3)                        | "2 and 1/3"                              |
|                          | Fraction(6, 3)                        | "2"                                      |
|                          | Fraction(1, 3)                        | "0 and 1/3"                              |
|                          | Fraction(-7, 3)                       | "-3 and 2/3"                             |
|                          | Fraction(-9, 3)                       | "-3"                                     |
|                          | Fraction(0, 3)                        | "0"                                      |
| **__add__()**            | Fraction(3, 5) + Fraction(2, 5)       | Fraction(1, 5)                           |
|                          | Fraction(3, 4) + Fraction(0, 3)       | Fraction(3, 4)                           |
|                          | Fraction(-1, 2) + Fraction(1, 4)      | Fraction(-1, 4)                          |
|                          | Fraction(3, 5) + 4                    | TypeError                                |
| **__truediv__()**            | Fraction(3, 4) / Fraction(0, 5)       | ValueError                               |
|                          | Fraction(3, 4) / 2                    | TypeError                                |
|                          | Fraction(3, 4) / Fraction(2, 5)       | Fraction(15, 8)                          |
|                          | Fraction(3, 4) / Fraction(-2, 5)      | Fraction(-15, 8)                         |
| **__eq__()**             | Fraction(2, 3) == Fraction(2, 3)      | True                                     |
|                          | Fraction(2, 3) == Fraction(3, 4)      | False                                    |
|                          | Fraction(0, 5) == Fraction(0, 10)     | True                                     |
|                          | Fraction(2, 3) == Fraction(-2, 3)     | False                                    |
|                          | Fraction(2, 3) == 4                   | TypeError                                |
| **is_integer()**     | Fraction(8, 4)                        | True                                     |
|                          | Fraction(3, 1)                        | True                                     |
|                          | Fraction(5, 3)                        | False                                    |
|                          | Fraction(-8, 4)                       | True                                     |
| **is_proper()**      | Fraction(1, 2)                        | True                                     |
|                          | Fraction(-2, 5)                       | True                                     |
|                          | Fraction(5, 3)                        | False                                    |
|                          | Fraction(1, 1)                        | False                                    |
|                          | Fraction(-2, 2)                       | False                                    |
|                          | Fraction(0, 10)                       | True                                     |
| **is_adjacent()**    | Fraction(1, 2) is_adjacent_to(Fraction(3, 2)) | True                               |
|                          | Fraction(-1, 3) is_adjacent_to(Fraction(5, 6)) | False                              |
|                          | Fraction(1, 2) is_adjacent_to("Not a fraction") | TypeError




### voici le [Lien vers les tests unitaires](https://github.com/Nineuja/DEV1/blob/main/Test_TP9.py)

J'ai donc effectué un code coverage qui ne couvre que 67% de ma classe fraction au vu des demandes précises de test.

![Capture](https://github.com/user-attachments/assets/8821e063-fee8-4552-a8e3-eeba91353dad)

Mes résultats :

![Capture](https://github.com/user-attachments/assets/e2daed58-e96a-4590-a2b8-c1a02a114f10)

###[Lien de la vidéo](https://youtu.be/h3cASTePX2M)







