## Classes

* Classes are simply a convenient way to organize functions (also called methods), which are defined using the def keyword

* A Ruby object has its methods public by default, but its data is private. So if you need to access the data, for either reading or writing, you need to make it public somehow.
   * `attr_reader` - read the value, but not change it
   * `attr_writer` - change the value, but not read it
   * `attr_accessor` - you can do both

`<` - inherit

`@variable` - Variables that start with the @ sign are called instance variables 





## Code

### Structs
* A convenient way to bundle a number of attributes together, using accessor methods, without having to write an explicit class.

### Arrays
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