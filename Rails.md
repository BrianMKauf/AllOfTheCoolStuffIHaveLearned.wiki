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
## Shortcuts
|Full command |Shortcut |
|---|---|
|rails server | rails s|
|rails console | rails c|
|rails generate | rails g|
|rails test | rails t |
|bundle install | bundle |