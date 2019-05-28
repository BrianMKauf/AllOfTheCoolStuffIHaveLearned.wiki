## Classes

* Classes are simply a convenient way to organize functions (also called methods), which are defined using the def keyword

`<` - inherit

`@variable` - Variables that start with the @ sign are called instance variables 



## Code

`%w[a b c]`                        
   * `%w` makes string arrays.

#### Symbol to Proc
   * `%w[A B C].map { |char| char.downcase }`
   * `%w[A B C].map(&:downcase)`

#### Hashes
   * `=>` called a hashrocket
       * `{ "first_name" => "Michael", "last_name" => "Hartl" }`
#### Embedded Ruby
* `<% ... %>` executes the code inside
* `<%= ... %>` executes it and inserts the result into the template