## Créer un tableau:
```RUBY
mon_tableau = [
    "Paris", "Toronto", "NYC"
]
```

## Nombre d’élément d’un tableau:

```RUBY
mon_tableau.size
```

## Inverser l’ordre d’un tableau:

```RUBY
mon_tableau.reverse
```

## Position d’un élément du tableau:

```RUBY
mon_tableau.[1] (renvoie la seconde valeur du tableau)
```

## Ajouter un élément au tableau:

```RUBY
mon_tableau << “nom_element”
```

## Modifier élément du tableau:

```RUBY
mon_tableau[emplacement ciblé] = “nouvelle valeur”
```

## Créer une table de hashage:

```RUBY
mon_hashage = { paris: 0, toronto: 7, nyc: 3 }
```


## Accéder à la valeur d’un élément dans un hash:

```RUBY
mon_hashage[:toronto]
```

## Accéder à la valeur d’un élément dans un hash pour l’intégrer dans une chaîne de caractère:

```RUBY
voyages.each do |voyage|
       puts "Voyage à #{voyage[:ville]} de #{voyage[:duree]} jours "
end
```

## Modifier la valeur d’un élément OU Ajouter un élément dans un hash:

```RUBY
mon_hashage.[:toronto]= 5 // mon_hashage.[:new] = 11
```





