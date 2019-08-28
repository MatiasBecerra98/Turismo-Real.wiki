WIKI SCRIPT

# Script
### Creación
``` CONSOLE
# En carpeta de la aplicación
mkdir lib/scripts/
touch lib/scripts/setup.sh
vi lib/scripts/setup.sh
pegar script
```

### Script
``` SH
#!/bin/bash

#set development
bin/rails db:environment:set RAILS_ENV=production

# drop and create database for tables
rake db:drop
rake db:create

# Add gems
# Devise
echo "# Devise " >> Gemfile
echo "gem 'devise'" >> Gemfile
# Active Admin
echo "# Active admin" >> Gemfile
echo "gem 'activeadmin'" >> Gemfile
echo "gem 'cancancan'" >> Gemfile
echo "gem 'draper'" >> Gemfile
echo "gem 'pundit'" >> Gemfile

# JSON web token
echo "# Gema JSON web token " >> Gemfile
echo "gem 'jwt'" >> Gemfile

# Simple command
echo "# Simple command for web services" >> Gemfile
echo "gem 'simple_command'" >> Gemfile

echo "# Better errors" >> Gemfile
echo "group :development do"  >> Gemfile
echo "  gem 'better_errors'"  >> Gemfile
echo "  gem 'binding_of_caller'"  >> Gemfile
echo "end"  >> Gemfile

# bcrypt
echo "# Add bcrypt to gemfile"
echo "gem 'bcrypt', '~> 3.1', '>= 3.1.13'" >> Gemfile

# install gems
# update gemfile
bundle install

# install devise
rails generate devise:install

#base scafolds
rails g scaffold Appartment nightly_fee:integer -f

rails g scaffold Janitor name:string -f

rails g scaffold Supply name:string cost:integer -f

rails g scaffold Profile name:string -f

# generate model for devise
rails generate devise User profile:references


# scaffolds
rails g scaffold AppartmentQuality appartment:references cable:boolean conditioned_air:boolean internet:boolean calefaction:boolean -f

rails g scaffold CleaningEvent appartment:references time_of_event:datetime janitor:references reminder_sent:boolean -f

rails g scaffold SupplyMovement supply:references appartment:references movement:integer -f

rails g scaffold Reservation user:references appartment:references starting_date:date ending_date:date total_cost:integer paid:boolean -f

rails g scaffold ExtraService reservation:references name:string -f


# run schema migrations
rake db:migrate RAILS_ENV=development

# use devise views
rails g devise:views

# run seed
rake db:seed

# install active admin
rails g active_admin:install
echo  "# Active admin line"
rake db:migrate

rails generate active_admin:resource Appartment
rails generate active_admin:resource Janitor
rails generate active_admin:resource Supply
rails generate active_admin:resource Profile
rails generate active_admin:resource AppartmentQuality
rails generate active_admin:resource CleaningEvent
rails generate active_admin:resource Reservation
rails generate active_admin:resource ExtraService
rails generate active_admin:resource User

# scaffolds from active admin

# server up
rails s
```
### Correr script
```CONSOLE
bash lib/scripts/setup.sh
```


### Funciones del script
1. `Eliminará la base de datos existente`
2. `Creará la base de datos de desarrollo y test`
3. `Se ejecutará bundle install para las gemas`
4. `Se instalará la gema Devise para la autenticación`
5. `Se crearán todas las tablas y relaciones necesarias para el sistema`
6. `Se correran seeds para poblar datos`
7. `Se levantará el servidor en el puerto 3000`
