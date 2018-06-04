# Controller

Each controller should inherit from `GraphqlRails::Controller`. It is handy to have `ApplicationGraphqlController`:

```ruby
class ApplicationGraphqlController < GraphqlRails::Controller
  # write your shared code here
end
```

## `action`

to specify details about each controller action, you need to call method `action` inside controller. For example:

```ruby
class ApplicationGraphqlController < GraphqlRails::Controller
  # write your shared code here
end
```


## `permit`

```ruby
class UsersController < GraphqlRails::Controller
  action(:create).describe('Creates user')

  def create
    User.create(params)
  end
end
```

## `can_return_nil`

By default it is expected that each controller action returns model or array of models. `nil` is not allowed. You can change that by adding `can_return_nil` like this:

```ruby
class UsersController < GraphqlRails::Controller
  action(:show).permit(:email).can_return_nil

  def show
    user = User.find_by(email: params[:email])
    return nil if user.blank?
    user
  end
end
```

## `returns`

By default return type is determined by controller name. When you want to return some custom object, you can specify that with `returns` method:

```ruby
class UsersController < GraphqlRails::Controller
  action(:last_order).permit(:id).returns(Order)

  def last_order
    user = User.find(params[:id]).orders.last
  end
end
```

## `describe`

If you want to improve graphql documentation, you can add description for each action. To do so, use `describe` method:

```ruby
class UsersController < GraphqlRails::Controller
  action(:create).describe('Creates user')

  def create
    User.create(params)
  end
end
```

