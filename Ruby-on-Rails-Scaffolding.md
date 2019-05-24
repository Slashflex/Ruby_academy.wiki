## Scaffolding

* Générer votre table ainsi que ses fichiers (model, view, controller):
```RUBY
rails g scaffold author name:string birthdate:date
rake db:migrate
```

* le redirect_to @author, qui déduit tout seul la route /authors/#{@author.id}. 
* les notices : c’est un moyen de remplir automatiquement la variableflash[:notice] ;
* le status: :created, qui envoie un code de réussite au navigateur.
```RUBY
#authors/controllers/authors_controllers.rb, dans la définition de create
format.html { redirect_to @author, notice: 'Author ... created.' }
format.json { render :show, status: :created, location: @author }
```

* Générer des Foreign_key:
1- Notez le motreferences, curieusement au pluriel – mais c’est comme ça. Rails comprendra que vous voulez un attribut author_id en faisant cela.
```RUBY
rails g scaffold book title:string content:text author:references
```

_Si vous n'avez pas besoin du contrôleur et des vues, mais seulement du modèle et de la migration, vous pouvez utiliser la commande rails g model au lieu derails g scaffold. N'oubliez pas votre rake db:migrate ensuite, dans un cas comme dans l'autre !_

## <select><option>

https://apidock.com/rails/ActionView/Helpers/FormOptionsHelper/options_from_collection_for_select
https://stackoverflow.com/questions/40467035/rails-select-tag-undefined-method-map-for-nilnilclass