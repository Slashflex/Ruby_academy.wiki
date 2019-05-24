rails new "chemin" = créer un dossier rails

cd "chemin../" = être à la racine du dossier désiré

rails s = lancer le serveur

rails g controller pages home = génère la première page

http://localhost:3000/pages/home = lien pour vérifier que ça fonction bien (ne pas oublier rails s)

Les symboles « <% … %> » permettent d’exécuter du Ruby, et le symbole « = » est un raccourci pour puts.

Dans un contrôleur, seules les variables commençant par arobase (@) sont accessibles depuis la vue.

***

Réécriture d'url = get 'pages/home' (devient)  get 'nom désiré' => 'pages#home'

Pour modifier un url = get 'books/index' (devient) get 'books' => 'books#index' (les liens auront uniquement "books" du coup)

Dire qu'il s'agit de la racine = root 'pages#home' (pages#home = chemin vers le fichier)

Dans le cas d'un POST se déroulant au root = post "/" => "dossier#method" (form_tag "/" également)

Dire qu'il s'agit d'une route dédié à modifier la bdd = patch 'books/:id' => 'books#update'
***


Views/layouts contient l'équivalent des "template" dans lequel la variable <%= yield %> renvoie le contenu des views.

## base de donnée

Créer une table (migration) = rails generate migration TableBooks (voir dossier db > migrate)


Contenu d'une "migration"= 
* Deux étapes 

* Nous utilisons la fonction create_table, qui prend pour argument le nom de la table à créer ;

* Nous ajoutons une colonne avec la fonction add_column, qui prend trois arguments : le nom de la table sur laquelle ajouter la colonne, le nom de la colonne et son type.
```RUBY
class TableBooks < ActiveRecord::Migration
  def change
    create_table :books
    add_column :books, :title, :string
  end
end
```

Pour valider la migration = rake db:migrate

Pour exploiter notre base de données avec Rails, pour ajouter et supprimer des lignes = Créez un fichier dans app/models/nomausingulierdelatable.rb (on dit que ce fichier est un modèle)

```RUBY
class Book < ActiveRecord::Base
end
```

***

Pour vérifier que tout va bien, dans le terminal, tapez cette commande : rails console

_Cette commande est un « super irb ». C’est un irb qui inclut toutes les classes de votre site. Dans la console rails, tapez :_ Book.new

Le résultat doit être: #<Book id: nil, title: nil>

Rails a bien fait la liaison avec votre base de données, c’est pour cela que l’on voit notre colonne « title » apparaître. Tapez exit pour sortir de la console rails.

***
```RUBY
rails c = ouvrir la super console ! 
nomDeLigne = nomDeTable.new
nomDeLigne.title = "titre que tu veux" OU modifier titre
nomDeLigne.save = insert et/ou sauvegarder dans la Table concerné
nomDeLigne.destroy = supprimer la ligne de la table
nomDeTable.find(id) = retourner la ligne possédant cette id
nomDeTable.find(1).destroy
nomDeTable.all = affiche toutes les lignes de cette table
```

***
```RUBY
rails c = ouvrir la super console ! 
nomDeTable.create title: "le titre que tu veux"
Book.all pour vérifier...
```

Afficher nos lignes du tableau sur la page
```RUBY
rails generate controller nomDeTable(sans majuscule) NomDeMethode

      create  app/controllers/books_controller.rb
      route  get 'books/index'
      invoke  erb
      create    app/views/books
      create    app/views/books/index.html.erb
      invoke  test_unit
      create    test/controllers/books_controller_test.rb
      invoke  helper
      create    app/helpers/books_helper.rb
      invoke    test_unit
      invoke  assets
      invoke    coffee
      create      app/assets/javascripts/books.coffee
      invoke    scss
      create      app/assets/stylesheets/books.scss
```
![](https://i.imgur.com/g2R18VA.jpg)

***
Créer un formulaire en ruby = (il se créer dans la view désiré)
```RUBY
<%= form_tag "/books", method: "post" do %>
  <input type="text" name="title" />
  <input type="submit" value="Ajouter le livre" />
<% end %>
```

Créer une route dédié aux informations entrés par l'utilisateur (POST) = post 'books' => 'books#create'
```RUBY
#Pourquoi books#**create** ? (c'est le nom de la method que nous rajoutons dans le controller)

def create
    Book.create title: params[:title]    #insert une nouvelle ligne dans la bdd avec pour titre ...      
    redirect_to "/books"                 #redirige vers la page index
end
```

_params est une variable de type Hash dont les clés coïncident avec les attributs name du formulaire, et les valeurs sont les saisies de l'utilisateur. Par exemple: params[:title]_
***

## Modification des données

route d'un lien en fonction d'un paramètre (ex: id)= 
```RUBY
get 'books/:id' => 'books#show'
Le « :id » permet de stocker la fin de la route dans params[:id].
```
dans le controller, ça donne = 
```RUBY
def show
  @book = Book.find(params[:id])
end
```
dans la nouvelle vue, ça donne = 
```RUBY
# app/views/books/show.html.erb
<h1><%= @book.title %></h1>
<p><a href="/books">Retourner à l’index</a></p>
```
Pour attribuer a un lien le paramètre d'un élément, ça donne = 
```RUBY
# app/views/books/index.html.erb
<h1>Liste des livres</h1>
<% @books.each do |book| %>
  <p><a href="/books/<%= book.id %>"><%= book.title %></a></p>
<% end %>
```
Un formulaire de modification = 
```RUBY
<%= form_tag "/books/#{@book.id}", method: "patch" do %>
  <input type="text" name="title" value="<%= @book.title %>" />
  <input type="submit" value="Modifier le livre" />
<% end %>
```
* _Notez le #{@book.id}, qui permet d’inclure une variable à l’intérieur d’une chaîne de caractères ;_
* _la method est patch, utilisée pour modifier des données, alors que post est utilisé pour la création de données ;_

pour la route, ça donne = patch 'books/:id' => 'books#update'

La fonction permettant de mettre à jour la bdd = 
```ruby
def update
    @le_livre = Book.find(params[:id])
    @le_livre.title = params[:title]
    @le_livre.save
    redirect_to "/books/#{params[:id]}"
  end
```
**version longue OU version courte**
```ruby
def update
  Book.find(params[:id]).update title: params[:title]
  redirect_to "/books/#{params[:id]}"
  #OU si c'est le root
  redirect_to root_path
end
```

***
## Supprimez des données

la route = delete 'books/:id' => 'books#destroy'

fonction du controller = 
```RUBY
#version courte - recommandé
def destroy
  Book.find(params[:id]).destroy
  redirect_to "/books"
end
```

ajouter un bouton supprimer sur la view = 
```ruby
<%= form_tag "/books/#{@book.id}", method: "delete" do %>
  <input type="submit" value="Supprimer le livre" />
<% end %>
```
_la method delete, qui coïncide avec la route._

* Au même titre que nous avons les fonctions create et update, nous ajoutons destroy ;
* Nous faisons un destroy sur notre Book pour le supprimer ;
* Nous redirigeons l’utilisateur vers la liste de livres après la suppression. Pas sur le livre en question, puisqu’il n’existe plus !
* Les liens <a> sont forcément en get. Tout le reste doit passer par un formulaire !

***

## Association des modèles
On crée une nouvelle table _TableCategories_
```ruby
$ rails generate migration TableCategories
```
Dans le fichier db/migrate/*_table_categories.rb (* = date et heure de création du fichier) on va crée la table categories et ajouter une colonne _name_
```ruby
class TableCategories < ActiveRecord::Migration
  def change
    create_table :categories
    add_column :categories, :name, :string
  end
end
```
Ensuite on crée manuelement le modèle app/models/category.rb
```ruby
class Category < ActiveRecord::Base
end
```
On oublie pas le migrate
```ruby
$ rake db:migrate
```

On peut ensuite créer des catégories dans le super irb (rails c)
```ruby
Category.create name: "France"
Category.create name: "Monde"
```

Maintenant nous allons devoir lier des livres à une catégorie
Pour cela il faut créer une nouvelle colonne dans la table livre et y stocker l'identifiant de la catégorie
```ruby
$ rails generate migration AddCategoryIdToBooks
```
Dans le fichier db/migrate/*_add_category_id_to_books.rb on voit arriver un nouveau mot clé (add_index)
```ruby
class AddCategoryIdToBooks < ActiveRecord::Migration
  def change
    add_column :books, :category_id, :integer
    add_index :books, :category_id
  end
end
```
Ne pas oublier
```ruby
$ rake db:migrate
```
Par convention un attribut permettant de se lier à une autre table porte le nom de cette table au singulier suivi de "_id" (Clé étrangère) car sa valeur est l'identifiant d'une autre table

Il faut ensuite dire que le fichier app/models/book.rb "appartient à" (*belongs_to*) une catégorie 
```ruby
class Book < ActiveRecord::Base
  belongs_to :category
end
```
et qu'une catégorie "possède plusieurs" livres (*has_many*) app/models/category.rb
```ruby
class Category < ActiveRecord::Base
  has_many :books
end
```
Dans rails console (rails c)
```ruby
book = Book.last   # Book.last récupère le dernier livre crée
book.category      # récupère la categorie d'un livre

category = Category.find(1)
category.books     # récupère la liste des livres d'une catégorie
```

En version courte cela donne 
```ruby
Book.last.category
Category.find(1).books
```

## Pour ajouter la possibilité de choisir la catégorie d'un livre lors de son ajout 
Nous devons modifier le formulaire d'ajout de livre app/views/books/index.html.erb
```ruby
<%= form_tag '/books', method: 'post' do %>
  <input type="text" name="title" />
  <input type="text" name="category_id" /> # Ajout de cet input
  <input type="submit" value="Ajouter le livre" />
<% end %>
```
Nous devons également modifier le controller dédié aux livres
```ruby
def create
  Book.create title: params[:title], category_id: params[:category_id]
  redirect_to "/books"
end
```
Nous avons juste ajouter un champ (category_id) dans le formulaire et faire en sorte qu'il soit pris en compte dans la fonction de création du controller

Nous ajoutons la "liste" de toutes les categories dans la method index du controller livre
```ruby
def index
  @books = Book.all
  @categories = Category.all
end
```
Ajout d'un menu déroulant de choix app/views/books/index.html.erb
```ruby
<%= form_tag '/books', method: 'post' do %>
  <input type="text" name="title" />
# Ajout d'une balise select -> option affichant le nom de la catégorie et prennant en value son "id"
  <select name="category_id">
    <% @categories.each do |category| %>
      <option value="<%= category.id %>"><%= category.name %></option>
    <% end %>
  </select>
  <input type="submit" value="Ajouter le livre" />
<% end %>
```
Afficher la catégorie de chaque livre app/views/books/index.html.erb
```ruby
<h1>Liste des livres</h1>
<% @books.each do |book| %>
  <p>
    <a href="/books/<%= book.id %>">
      <% if book.category %>
        <%= book.title %> (<%= book.category.name %>)
      <% else %>
        <%= book.title %>
      <% end %>
    </a>
  </p>
<% end %>
```
Si aucune catégorie n'a été renseignée lors de la création d'un livre nous obtiendrions une erreur, c'est pourquoi la conditions "if" est présente

***

## Les validations de formulaire

Par exemple pour vérifier qu'un titre de livre n'est pas vide lors de sa création, on va mettre à jour le modèle app/models/book.rb
```ruby
class Book < ActiveRecord::Base
  belongs_to :category

  validates :title, presence: {
    message: "Le titre doit être renseigné."
  }

  validates :title, uniqueness: {
    message: "Ce titre est déjà pris."
  }
end
```
Ces lignes garantissent (validates) que les futurs livres créés auront un titre (presence:) et qu’il sera unique (uniqueness:).
```ruby
# On essaye de générer une erreur avec un titre vide
book = Book.create title: ""
```
Il est possible de consulter les erreurs dans rails console
```ruby
book.errors.to_hash
# => {:title=>["Le titre doit être renseigné."]}

# Commandes synonymes :
book.errors[:title][0]
# ou
book.error[:title].first
```
S'il n'y a pas d'erreur, le résultat sera *nil*

## Les scopes

Quelques commandes utilisants des scopes:
```RUBY
Table.first #ressort le premier élément du tableau
Table.last #ressort le dernier élément du tableau
Table.where(foreign_key: id) #ressort les éléments du tableau possédant cette foreign_key
```

Pour créer son propre scopes: 
* direction le model du tableau
```RUBY
scope :french, -> {where(foreign_key: id)}
```
* testons dans la console
```RUBY
Book.where(foreign_key: id)    #Avant
Book.french                    #Après
```

## Les helpers

Les helpers permettent de partager du code ruby entre les différentes view.

dans la view désiré, appeler la function du fichier helpers:
```RUBY
<%= nom_function params %>
#exemple:
<%= book_link book %>
```
puis, dans le fichier helpers, rédiger le code: ne pas oublier le param à droite du nom de la function !!
```RUBY
#une façon de faire:
def book_link book
        "<a href='/book/#{book.id}'>".html_safe + "#{book.title} (#{book.category.name})" + "</a>".html_safe
end

#une autre plus lisible:
def book_link book
        html = "<a href='/book/#{book.id}'>".html_safe
        html += "#{book.title} (#{book.category.name})"
        html += "</a>".html_safe
        html
end
```
## La pagination

**_lien utile:_** https://github.com/kaminari/kaminari

## Messages flash

La variable spécial flash est un hash (comme params), son contenu est disponible le temps d'une redirection:
```RUBY
# app/controllers/books_controller.rb
def update
  @book = Book.find(params[:id])
  if @book.update title: params[:title]
    flash[:success] = "Le livre a été mis à jour."
    redirect_to "/books/#{params[:id]}"
  else
    render 'show'
  end
end

# app/views/layout/application.html.erb
<div><%= flash[:success] %></div>
<%= yield %>
```

## Réutiliser vos vues

* Créer un fichier précédé d'un underscore: _form.html.erb (stocker votre code dedans, exemple des formulaires)
* Les nouvelles routes offrent de nouveaux helpers:  
```RUBY
resources :books, only: [:index, :create, :show, :update, :destroy]
```
* form_for. C’est un form_tag  alternatif : à partir de @book, il déduit tout seul la route et la method à utiliser.
 
_Ici, /books/:id  et patch. Si @book avait pour valeur Book.new, la route serait /books et la method serait post._

```RUBY
# app/views/books/_form.html.erb
<%= form_for @book do %>
  <input type="text" name="title" value="<%= @book.title %>" />
  <p><%= @book.errors[:title].first %></p>
  <input type="submit" value="Modifier le livre" />
<% end %>

# app/views/books/show.html.erb
<h1><%= @book.title %></h1>
<%= render "books/form" %>
<%= form_tag "/books/#{@book.id}", method: "delete" do %>
  <input type="submit" value="Supprimer le livre" />
<% end %>
<p><a href="/books">Retourner à l’index</a></p>
```
Ne pas oublier de modifier le controller pour que le form_for puisse être exploité
```RUBY
# app/controllers/books_controller.rb
def index
  @books = Book.all
  @book = Book.new # afin d'exploiter le helper form_for
end
```
La fonction : persisted?, avec son point d’interrogation, vaut true si le _livre_ est déjà en base de donnée et false sinon. C’est un bon moyen de savoir si nous sommes en train de créer ou modifier.
```RUBY
# app/views/books/_form.html.erb
<%= form_for @book do %>
  <input type="text" name="title" value="<%= @book.title %>" />
  <p><%= @book.errors[:title].first %></p>
  <% if @book.persisted? %>
    <input type="submit" value="Modifier le livre" />
  <% else %>
    <input type="submit" value="Ajouter le livre" />
  <% end %>
<% end %>
```

## Ajouter une image

* Pour afficher une image dans une vue, utilisez le helper image_tag :
```RUBY
<%= image_tag "votre_image.png", alt: "Mon image", width: 64, height: 64 %>
```
* Pour faire la même chose en CSS, assurez-vous déjà que l’extension de vos fichiers est SCSS et non CSS. Cela offre de nouvelles fonctionnalités, comme l’usage du helper asset-path :
```RUBY
body {
  background-image: url(asset-path("votre_image.png"));
}
```
## Connexion des utilisateurs
* Il faut une table pour vos utilisateurs:
* Dans le controller:
```RUBY
def check
    @current_user = User.where(name: params[:name], password: params[:password]).first
    if @current_user
      flash[:info] = "Bienvenue #{@current_user.name} !"
      redirect_to "/users/home"
    else
      flash[:info] = "Échec de la connexion"
      redirect_to "/users/login"
    end
  end
```
* Pour sécuriser les mots de passe, voir la gem bcrypt: 
1. https://api.rubyonrails.org/classes/ActiveModel/SecurePassword/ClassMethods.html

## Sessions 
1. cf. https://gist.github.com/Bahanix/275fd0dbcf8b1483284d4dbe0c72d64d

* La variables session peut contenir les données qui vont persister d’une page à l’autre.
* Dans le controller:
```RUBY
# app/controllers/users_controller.rb
class UsersController < ApplicationController

                                  #Ici, on stock toutes les infos de l'user

def home                                                           
    if session[:user_id]
      @current_user = User.find(session[:user_id])
    end
  end

  def login
  end

  def logout
    session[:user_id] = nil
    flash[:info] = "Vous êtes maintenant déconnecté."
    redirect_to "/users/home"
  end
                                 #Ici, on vérifie que l'user existe dans la bdd

  def check
    @current_user = User.where(name: params[:name], password: params[:password]).first
    if @current_user
      session[:user_id] = @current_user.id
      flash[:info] = "Vous êtes maintenant connecté"
      redirect_to "/users/home"
    else
      session[:user_id] = nil
      flash[:info] = "Échec de la connexion"
      redirect_to "/users/login"
    end
end
end
```

Dans la view:
```RUBY
# app/views/users/home.html.erb
<% if @current_user %>
  <h1>Bienvenue <%= @current_user.name %> !</h1>
  <%= form_tag "/users/login", method: :delete do %>
    <input type="submit" value="Déconnexion" />
  <% end %>
<% else %>
  <h1>Bienvenue visiteur anonyme !</h1>
  <a href="/users/login">S'identifier</a>
<% end %>
```

Dans les routes:
```RUBY
get 'users/login' => 'users#login'
delete 'users/login' => 'users#logout'
```
## Droits utilisateurs

* Pour vérifier le role d'un utilisateur dans une view:  
```RUBY
# app/views/users/home.html.erb
<% if @current_user %>
  <% if @current_user.role == "admin" %>
    <h1>Bienvenue administrateur <%= @current_user.name %> !</h1>
  <% else %>
    <h1>Bienvenue <%= @current_user.name %> !</h1>
  <% end %>
<% else %>
  <h1>Bienvenue visiteur anonyme !</h1>
  <a href="/users/login">S'identifier</a>
<% end %>
```
Pour interdire l’accès à une fonction du contrôleur:
```RUBY
#version détaillé
if !@current_user || @current_user.role != "admin"
  return head :forbidden
end

#En français, celle ligne se lirait:
    #« Si (if) l’utilisateur n'est pas connecté (!@current_user)
    #ou (||) si son rôle n’est pas administrateur (role != "admin")
    #Interrompt l'exécution de la page (return)
    #en envoyant au navigateur le code d’erreur d’interdiction (head :forbidden) ».

#version courte
if @current_user.try(:role) != "admin"
  return head :forbidden
end
#La fonc﻿﻿tion derrière le try n’est appelée que si le @current_user n’est pas nil.
```
* Afficher l'erreur et rediriger l'utilisateur:
```RUBY
def logout
    if !@current_user || @current_user.role != "admin"
      flash[:error] = "Accès interdit"
      return redirect_to request.referrer || root_path
    else
      session[:user_id] = nil
      flash[:info] = "Vous êtes maintenant déconnecté."
      redirect_to "/users/home"
    end
end
```
* Aérez votre code grâce aux modèles:
```RUBY
#model/user
def admin?
   self.role == "admin"
end

#controller/users
def logout
    if !@current_user || @current_user.admin?
      flash[:error] = "Accès interdit"
      return redirect_to request.referrer || root_path
    else
      session[:user_id] = nil
      flash[:info] = "Vous êtes maintenant déconnecté."
      redirect_to "/users/home"
    end
end
```










