**On peut ajouter des conditions pour réaliser différentes actions dans Ruby selon le cas à l'aide des mots-clés if, else, elsif**



## Les conditions

```ruby
trajet_minutes = 10

if trajet_minutes > 120
  puts "Prends un film avec toi"
elsif trajet_minutes < 5
  puts "Pas le temps de t'asseoir..."
else
  puts "Tu as le temps de lire au moins quelques chapitres d'un bouquin !"
end
```



## Combinez les conditions: (ET = &&) (OU = ||)



```ruby
a = 12
b = "hello"

if (a == 12 || a == 10) && b == "hello"
  puts "victory"
else
  puts "defeat"
end
```



## Les booléens:

_Par défaut, c’est “SI = TRUE”_

```ruby
if ma_variable
  puts “c’est true”
else
  puts “c’est false”
end
```

