### !!! Pour exécuter un fichier Ruby à partir de la console, placez votre console dans le répertoire contenant le fichier et tapez !!!
### ruby nom_du_fichier.rb


## Boucle pour parcourir un tableau:
```RUBY
jours_ouvres = [
    "lundi", "mardi", "mercredi", "jeudi", "vendredi"
]
i = jours_ouvres.size
jours_ouvres.each do |jour|

    if jour == "vendredi"
        puts jour + " : Bon weekend !"

    elsif jour == "lundi"
        puts jour + " : Bon courage !"
    else
puts jour + " : Weekend dans #{i} jours !"
    end
    i -= 1
end```
