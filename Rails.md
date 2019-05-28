## Commands

#### Controller
 * `rails generate controller <ControllerName> <actions...>`
     * `rails generate controller StaticPages home help`
 * To undo a controller generation:  `rails destroy  controller StaticPages home help`
#### Model
 * `rails generate model User name:string email:string`
 * `rails destroy model User`
#### Database
 * `rails db:migrate`
 * `rails db:rollback`
 * `rails db:migrate VERSION=0`
#### Tests
 * `rails test`
#### Helper Modules
```
Modules give us a way to package together related methods, which can then be mixed in to Ruby classes using include. When writing ordinary Ruby, you often write modules and include them explicitly yourself, but in the case of a helper module Rails handles the inclusion for us
```
## Shortcuts
|Full command |Shortcut |
|---|---|
|rails server | rails s|
|rails console | rails c|
|rails generate | rails g|
|rails test | rails t |
|bundle install | bundle |