# Installation

Add this line to your application's Gemfile:

```ruby
gem 'graphql_rails'
```

And then execute:

    $ bundle

Or install it yourself as:

    $ gem install graphql_rails

# Usage

## Define GraphQL schema as RoR routes

```ruby
MyGraphqlSchema = GraphqlRails::Router.draw do
  # will create createUser, updateUser, deleteUser mutations and user, users queries.
  # expects that UsersController class exist
  resources :users

  # if you want custom queries or mutation
  query 'searchLogs', to: 'logs#search' # redirects request to LogsController
  mutation 'changeUserPassword', to: 'users#change_password'
end
```

## Define your Graphql model

```ruby
class User # works with any class including ActiveRecord
  include GraphqlRails::Model

  graphql do |c|
    # most common attributes, like :id, :name, :title has default type, so you don't have to specify it (but you can!)
    c.attribute :id

    c.attribute :email, :string
    c.attribute :surname, :string
  end
end
```