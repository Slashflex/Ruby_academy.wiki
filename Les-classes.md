### !!! Pour connaître la classe d'un objet de Ruby, il existe une méthode class  qui s'appelle ainsi :nom_de_l_objet.class   !!!

## Pour créer une classe et lui donner des attributs, on utilise les mots-clé class  et attr_accessor:

```RUBY
class Utilisateur
        attr_accessor :prenom, :nom
end

# Pour créer une instance de classe, on utilise la méthode "new"  selon la syntaxe suivante 
# :nom_de_l_objet = nom_de_la_classe.new. 
# Puis on spécifie les attributs de l'instance comme ceci : 
bob = Eleve.new
bob.prenom = "Bob"


# On peux aussi, et surtout, utiliser "initialize" au moment de l'instance:
class Animal
    attr_accessor :nom

    def initialize(nom)
        @nom = nom
    end
end

mon_chien = Animal.new("Bob le chien")


# Faire un héritage à l'aide de "<":
class Chien < Animal
    def parler
        puts  "#{nom}: Whouaf !"
    end
end
```
  


