Ruby Metaprogramming
====================


singletons
----------

from ruby 1.2 exixst class method:
_Object#singleton\_class_

ex:

```ruby
class Vehicle
  class << self
    def run
      @run ||= 0
    end 
  end
end
```

if equivalent to:

```ruby
class Vehicle
  def singleton_class
    def run
      @run ||= 0
    end
  end
end
```

the _#singleton\_methods_ retrieve all singletons of an object



---------------------------------------

Classes
----------

- A class is pratically a constant.
- _Object#defined?_ retrieve informations about expression
- _Klass#name_ retrieve name of actual class
- _#instance\_of?_ detect the parent class
- _Klass#superclass_ retrieve the super class
- _Klass#ancestors_ retrieve actual class and all other ancestors ordered by level

ex:

```ruby
class Vehicle
end

defined?(Vehicle)
```

example of building a dinamic class:

```ruby
klass = Class.new
defined?(klass)
#=> "local-variable"
obj = klass.new
obj.instance_of?(klass)
#=> true
```

a dynamic class hasn't a name:

```ruby
klass.name
#=> nil
```

but ruby use a trick to infer the name of dimanic class by the name infered:

```ruby
klass = Class.new
klass.name
#=> nil
MyClass = klass
MyClass.name 
#=> "MyClass"
```

ex: class without name

```ruby
klass = Class.new
klass.name
#=> nil
```

ex: class with name (defined at first infer)

```ruby
MyClass = klass
MyClass.name 
#=> "MyClass"
OtherClass = klass
OtherClass.name 
#=> "MyClass"
```

defining class in the standard way:

```ruby
class Vehicle
end
```

defining class in dynamical way:

```ruby
Vehicle = Class.new
```

defining a subclass dinamically:

```ruby
Bike = Class.new(Vehicle)

Bike.ancestors
#=> [Bike, Vehicle, Object, Kernel, BasicObject]
```

defining methods with a block:

ex:

```ruby
Vehicle = Class.new do
  def self.run
    puts 'running'
  end

  def stop
    puts 'stopped'
  end
end
```

---------------------------------------

Modules and Mixins
------------------

modules are used for scope classes.


ex: module Rake

```ruby
require "rake"
Rake.class
#=> Module
Rake::Task.class
#=> Class
```

***

modules are used for share functionalities.


ex: module Subtractable included in Array and Range

```ruby
module Subtractable
  def sum
    inject(:-)
  end
end

class Array; include Subtractable; end
class Range; include Subtractable; end
```

every time a module is included in a class, is added as a __superclass__

```ruby
Array.ancestors
#=> [Array, Subtractable, Enumerable, Object, Kernel, BasicObject]

Range.ancestors
#=> [Range, Subtractable, Enumerable, Object, Kernel, BasicObject]
```

is possible to view all included modules with _Module.included\_modules_

```ruby
Array.included_modules
#=> [Subtractable, Enumerable, Kernel]
```

sometimes is useful add methods to an object instance with _Object#extend_

ex:

```ruby
module Permalink
  def to_permalink
    self.to_s.downcase.gsub(/[^a-z0-9-]/, "-")
  end
end
title = "Ruby Metaprogramming: I really like it"
title.extend Permalink
title.to_permalink
#=> "ruby-metaprogramming-i-really-like-it"
```

_Object#extend_ is available in all objects (also modules), 

ex:  this extend itself and transform #say as a class method

```ruby
module Vehicle
  extend self
  
  def status
    "running"
  end
end

Vehicle.status
#=> "running"
```

---------------------------------------

Methods
-------

**method lookup**: when a method is invoked, at first is searched in the object itself, then in the singleton class, after in the ancestors, and finally raised an error NoMethodError if not found.


traditional way to send methods, calling it in a receiver

ex: 

```ruby
class Vehicle
  def status(message)
    puts message
  end
end

vehicle = Vehicle.new
vehicle.status "not running"
```

_Object#send_ invoke methods dinamically 

ex:

```ruby
vehicle = Vehicle.new
vehicle.send :status, "in maintenance"
```

general syntax:

```ruby
receiver.send(:method_name, arg1, arg2, arg3)
```

Some classes overwrite the behaviour of _send_, for ensure calling the original method ruby added the *_\_\_send\_\__*


Dynamic Dispatching: technic of building dinamically the name of method to send

ex:

```ruby
class Vehicle
  def status(message)
    puts message
  end

  def status_running
    status("I'm running!")
  end

  def status_maintenance
    status("under maintenance")
  end
end

vehicle = Vehicle.new

%w[running maintenance].each do |name|
  vehicle.send("status_#{name}")
end
```

- _Object#send_: invoke both public and private methods
- _Object#public\_send_ : invoke public methods, raise an error on private methods



### define dynamically new methods


_Module#define\_method_  expect name of new method and a block with expression

```ruby
class Vehicle
  def status(message)
    puts message
  end

  define_method :fast! do |message|
    status(message.upcase)
  end
end

vehicle = Vehicle.new
vehicle.fast! "200 kmph!"
#=> 200 KMPH!
```

_Module#define\_method_ can be used for create class methods

```ruby
class Vehicle
  class << self
    define_method :description do
      puts "Hold a vehicle information."
    end
  end
end

Vehicle.description
#=> "Holds vehicle's information."
```

or:

```ruby
class Vehicle
  def singleton_class
    define_method :description do
      puts "Hold a vehicle information."
    end
  end
end

Vehicle.description
#=> "Holds vehicle's information."
```

new methods can be created also with _Kernel#eval_, _Module#class\_eval_ and _BasicObject#instance\_eval_

```ruby
Vehicle.class_eval do
  def status(message)
    puts message
  end
end

vehicle = Vehicle.new
vehicle.status "Hi!"
```

for make a method private we can use:

```ruby

Vehicle.instance_eval { private :private_method }
```

### redefine existing methods


_alias_ used for create an alias name of existant method

```ruby
alias :new_method_name :old_method_name
```

ex: create an alias of existant method, then redefine that existant method

```ruby
class Text
  alias :original_downcase :downcase

  def downcase
    self.original_downcase.gsub(/(.)/m, '[\\1]')
  end
end
```

an alternative to the previous redefine method is capture the method _Text#downcase_ and bind it to the object

```ruby
class Text
  downcase = instance_method(:downcase)
  define_method :downcase do
    downcase.bind(self).call.gsub(/(.)/m, '[\\1]')
  end
end
```

redefine methods in a superclass

```ruby
class Vehicle
  def initialize(options = {})
    options.each {|name, value| instance_variable_set "@#{name}", value }
  end
end

class Boat < Vehicle
  def initialize(options = {})
    options.merge!(type: "Boat")
    super
  end
end
```

### remove methods

_Module#remove\_method_ is a private method, 

```ruby
class Vehicle
  def start
    puts "started!"
  end
end

Vehicle.new.respond_to?(:start)
#=> true

Vehicle.class_eval { remove_method :start }
Vehicle.new.respond_to?(:start)
#=> false
```

_Module#remove\_method_ it remove the method only in the calss is called, if exist same name method in a superclass, it still present

```ruby
class Vehicle
  def message
    "Hello from vehicle"
  end
end

class Car < Vehicle
  def message
    "Hello from car"
  end
end

Car.new.message
#=> "Hello from car"
Car.class_eval { remove_method :message }
Car.new.message
#=> "Hello from vehicle"
```

_Module#undef\_method_ it remove the method in current and all ancerstor classes

```ruby
Car.new.message
#=> "Hello from car"
Car.class_eval { undef_method :message }
Car.new.message
#=> NoMethodError: undefined method ‘message’ for #<Car:0x0000010083ea90>
```


code execution
==============

Ruby allow to execute strings e block code at runtime.
there are 3 different modalities to do that:

- Module#class_eval
- Object#instance_eval
- Kernel#eval

in _Module#class\_eval_ and _Module#instance\_eval_ the execution context is self, then is possibile to invoke private methods without use _Object#send_



## Module#class_eval

- is an alias of _Module#module\_eval_
- useful for add new methods or include modules
- execute the code as a (klass) self

ex:

```ruby
class Vehicle
end

Vehicle.class_eval do
  def speed
    puts "50 Kmph"
  end
end

car = Vehicle.new
car.speed
#=> 50 Kmph
```

alternative for doing same thing (not recommended):

```ruby
Vehicle.send :define_method, :speed do
  puts "50 Kmph"
end
```

example string dinnamically transformed into methods:

```ruby
Vehicle.class_eval do
  %w[width length height].each do |name|
    define_method(name) do |*args|
      instance_variable_set("@#{name}", args.first) unless args.empty?
      instance_variable_get("@#{name}")
    end
  end
end
```

or an alternative for improve readability:

```ruby
class Vehicle
  %w[width length height].each do |name|
    class_eval <<-RUBY, __FILE__, __LINE__
      def #{name}(*args)                          # def width(*args)
        @#{name} = args.first unless args.empty?  #   @width = args.first unless args.empty?
        @#{name}                                  #   @width
      end                                         # end
    RUBY
  end
end
```

> note the arguments **FILE** and **LINE** that are used by _Method#source\_location_ for rescue location and line error in case of errors


## Object#instance_eval

- can be executed in a instance object or class object (instead of _class\_eval_ which apply in classes)

ex:

```ruby
car = Vehicle.new

Vehicle.respond_to?(:class_eval) #=> true
Vehicle.respond_to?(:instance_eval) #=> true

car.respond_to?(:class_eval) #=> false
car.respond_to?(:instance_eval)  #=> true
```

defining new method in a instance object:

```ruby
car = Vehicle.new car.instance_eval do
  def status(message)
    puts message
  end
end

car.respond_to?(:status)
#=> true
car.status "running"
#=> running
```

is possible to execute private methods:

```ruby
car.instance_eval { @brand = "Audi" }
car.instance_variable_get("@brand")
#=> Audi
```


## Kernel#eval

- execute strings as code
- execute the code in the crrent binding, or can specify
- Is not very fast, use it with moderation.

ex:

```ruby
eval "puts 2 * 3"
#=> 6
```

ex: read an archive text ~/.readme

```ruby
brand  "Audi"
model "S3 quattro"
about "a small 4wd supercar"
```

we create a generic dsl for all classes:

```ruby
class Object
  def self.dsl_attr(name)
    class_eval <<-RUBY, __FILE__, __LINE__
      def #{name}(*args)                          # def key(*args)
        @#{name} = args.first unless args.empty?  #   @key = args.first unless args.empty?
        @#{name}                                  #   @key
      end                                         # end
    RUBY
  end
end
```

define attributes with dsl:

```ruby
class Car
  dsl_attr :brand
  dsl_attr :model
  dsl_attr :about

  def self.from_readme
    source = open(File.expand_path("~/.readme")).read
    car = new
    eval source, car.instance_eval { binding }
    car
  end

end
```

_Kernel#binding_ encapsulate the execution context at some particular place in the code and retain this context for future use





Callable Objects
===============

ruby have various executable methods and procs, they respond to _call_


Procs and lambdas
-----------------

Are objects similar to methods, but they don't need a receiver

ex:

```ruby
output = Proc.new {|message| puts message}

output.call("hello!")
#=> "hello!"

output["hello!"]
#=> "hello!"

output.("hello!")  #=> Ruby 1.9+
#=> "hello!"
```

command _lambda_ permit to create an instance of _Proc_

```ruby
sum = lambda {|n1, n2| n1 + n2}
sum[3, 2]
#=> 5


say = lambda {|message = "you've got something to say"| puts message}
say["hello!"]
#=> "hello!"

say.call
#=> "you've got something to say"
```

_return_ have different bahaviour in lambda and Proc:

- in lambda return the actual value
- in Proc execute the method

the esecution of lambda without specified parameters cause an ArgumentError

```ruby
output = proc {|message| p message}
output.call
#=> nil

output = lambda {|message| p message}
output.call
#=> ArgumentError: wrong number of arguments (0 for 1)
```

The command `return` in procs and lambda:

* In case of _proc_, it exit the execution.
* In case of _lambda_, it only return the value without exit the execution.

```ruby
def returning
  lambda { return }.call 
  puts "#1"
  Proc.new { return }.call 
  puts "#2"
end

returning
```

Blocks
-----------------

Blocks are objects

ex:

```ruby
5.times {|i| puts i}
```

in this case is not possible save the block `{|i| puts i }` with _Proc_ or _lambda_.


Is possible capture blocks in a methods with an `&` in the parameter(s):

```ruby
def say(&block)
  puts block.call
end
    
say { "hello!" }
#=> "hello!"
```

if a block is optional, we need to use the _#block\_given?_

```ruby
def say(&block)
  if block_given?
    puts block.call
  else
    puts "you've got something to say!"
  end
end

say { "hello!" }
#=> "hello!"
```

or the same behaviour using _#yield_

```ruby
def say
  if block_given?
    puts yield
  else
    puts "you've got something to say!"
  end
end

say { "hello!" }
#=> "hello!"
```

or with _Proc.new_ (infered)

```ruby
def say
  if block_given?
    block = Proc.new
    puts block.call
  else
    puts "you've got something to say!"
  end
end

say { "hello!" }
#=> "hello!"
```

is possible transform Procs in blocks with &:

```ruby
say = lambda { puts "hello!" }

def output(&block)
  yield
end

output(&say)
#=> "hello!"
```

Methods
-----------------

is possible transform methods into objects.
_#method_ convert an **object** method into an object (class [Method](https://ruby-doc.org/core-2.6/Method.html))

```ruby
class Car
  def run
    puts "running!"
  end
end

car = Car.new
vector = car.method(:run)

vector.class
#=> Method

vector.call
#=> "running!"
```

and passing a block to its call:

```ruby
def sum(n1, n2)
  yield n1 + n2
end

meth = method(:sum)

meth.(3,7){ |i| puts "sum is: #{i.to_s}" }
#=> sum is: 10
```

_#instance\_method_ convert an instance method from a **class** (or a module) into an object (class [UnboundMethod](https://ruby-doc.org/core-2.6/UnboundMethod.html)):

```ruby
class Car
  def run
    puts "running!"
  end
end

vector = Car.instance_method(:run)
vector.class
#=> UnboundMethod

vector.call
#=> NoMethodError: undefined method ‘call’ for #<UnboundMethod: Car#run>

car = Car.new
vector.bind(car).call
#=> "running!"
```

* _UnboundMethod_ is not a subclass of _Method_.
* After _UnboundMethod#bind_ is invoked it become an instance of _Method_.
* if you try to bind with an object of different class a `TypeError` will be raised.


Constants
=========

in ruby all things which starts with a capitalize letter are constants

```ruby
class Chemical
  AVOGADRO = 6.022e+24
end
```

it is posible to have the same name constant in __different namespace__

```ruby
module Vehicle
  SOME_CONSTANT = 1
  class Car
    SOME_CONSTANT = 2
  end
end
```

in ruby constants can be __overwriten__ without errors (but instead with a warning)

```ruby
module Vehicle
  SOME_CONSTANT = 0
end

Vehicle::SOME_CONSTANT = 1
#=> warning: already initialized constant Vehicle::SOME_CONSTANT
```

in some classes (example in rails/ActiveSupport) is possible to suppress the warning:

```ruby
silence_warnings { Vehicle::SOME_CONSTANT = 3 }
```

the _Module#constants_ return all constants in the specific namespace

```ruby
Vehicle.constants
#=> [:SOME_CONSTANT]
```

_Object.constants_ return all constant of 1st level

```ruby
Object.constants
#=> [:Object, :Module, :Class, :Kernel, .., :Vehicle]
```

_Module#const\_defined?_ verify if the constant is defined

```ruby
Vehicle.const_defined?("SOME_CONSTANT")
#=> true
Vehicle.const_defined?("MISSING")
#=> false
```

_#const\_get_ pick value from constant

```ruby
Vehicle.const_get("SOME_CONSTANT")
#=> Vehicle::SOME_CONSTANT
```

and raise a `NameError` if not exist:

```ruby
Vehicle.const_get("MISSING")
#=> NameError: uninitialized constant Vehicle::MISSING
```

set dinamically a constant with _Module#const\_set_

```ruby
Vehicle.const_set("ANOTHER_CONSTANT", 2)
Vehicle.const_defined?("ANOTHER_CONSTANT")
#=> true
```

remove a constant of every type with _Module#remove\_const_ (is a private method)

```ruby
Vehicle.class_eval { remove_const("SOME_CONSTANT") }
#=> 1
```



Hooks
=====

Hoks are methods executed in specific event occurence.


Modules and Classes
-------------------


### included

-  Is executed when a module is included in another
-  by default methods, variables and constants of this module are included
-  _base_ call the class in which are included
- is similar to _Module.append\_features_

```ruby
module SomeModule
  def self.included(base)
    puts "including #{name} on #{base.name}"
  end
end

class SomeClass
  include SomeModule
end
#=> including SomeModule on SomeClass
```

### const_missing


Is executed when a constant is not found, when we exeute an undefined constant the method _Object.const\_missing_ is trigged

```ruby
class Car
  def self.const_missing(const)
    puts "The #{const} constant has not been found"
  end
  VARIANTS = ['Coupe', 'SUV', 'Crossover', 'Cabriolet']
end

Car::VARIANTS
#=> ['Coupe', 'SUV', 'Crossover', 'Cabriolet']

Car::COLORS
#=> The COLORS constant has not been found
```

### extended

- Is executed when a module is extended in another
- receive the object as argument.
- is similar to _Module.extend\_object_


```ruby
module SomeModule
  def self.extended(object)
    puts "Extending #{object.inspect}"
  end
end

some_object = Object.new
some_object.extend(SomeModule)
#=> Extending #<Object:0x00000100847d70>
```

### inherited

is executed when a class is inherited in another

```ruby
class Vehicle
  @descendants = []
  def self.inherited(child)
    @descendants << child.name unless @descendants.include?(child.name)
  end

  def self.descendants
    @descendants
  end
end

class Car < Vehicle; end
class Bike < Vehicle; end

Vehicle.descendants
#=> ["Car", "Bike"]
```

### initialize_clone

- executed every time _Object#clone_ is invoked
- receive object as argument
- delegated to Object#initialize_copy


### initialize_dup

- executed every time _Object#dup_ is invoked
- receive object as argument
- delegated to Object#initialize_copy


### initialize_copy

- executed every time _Object#clone_ or _Object#dup_ is invoked
- receive object as argument

```ruby
class SomeClass
  def initialize_clone(object)
    puts "You can't clone #{object.inspect}"
  end
end

SomeClass.new.clone
#=> "You can't clone #<SomeClass:0x0000010083e428>"
```


Methods
-------

### method_added

- executed evey time a method is added to an object
- receive name of method as argument

```ruby
class SomeClass
  def self.method_added(method)
    puts "A new method has been added: #{method}"
  end
end

SomeClass.class_eval{ define_method(:do_something){} }
#=> "A new method has been added: do_something"

```


### method_missing

_Object#method\_missing_ is the more know and used hook, it intercept inexistant methods

```ruby
class Finder
  def method_missing(method, *args)
    puts "Method #{method} not found"
  end
end

finder = Finder.new
finder.find_by_name
#=> "Method find_by_name not found"
```

practical example:

```ruby
class Car
  MAPPING = {
    brand:  'Audi',
    model:  'S3 quattro',
    power:  '296 hp',
    engine: '2.0 TFSI'
  }

  def method_missing(method, *args)
    return MAPPING[method] if MAPPING.key?(method.to_sym)
    super
  end

  def respond_to?(method, include_private = false)
    return true if MAPPING.key?(method.to_sym)
    super
  end
end

car = Car.new
car.model
#=> "S3 quattro"

car.respond_to?(:model)
#=> true

car.propeller
#=> NoMethodError: undefined method propeller for #<Car:0x0000010101e0d0>
```

when we overwrite the _Object#method\_missing_, is recommended to se also the _Object#respond\_to?_



### method_removed

- is executed evey time a method is removed with _Module#remove\_method_
- receive name of method as argument

```ruby
class SomeClass
  def self.method_removed(method)
    puts "The method #{method} has been removed"
  end

  def do_something; end 
end

SomeClass.class_eval { remove_method :do_something }
#=> The method do_something has been removed
```


### method_undefined

- is executed evey time a method is removed with _Module#undef\_method_
- receive name of method as argument

```ruby
class SomeClass
  def self.method_undefined(method)
    puts "The method #{method} has been undefined"
  end
  def do_something; end
end

SomeClass.class_eval { undef_method :do_something }
#=> The method do_something has been undefined
```

### singleton_method\_added

- is executed evey time a singleton method is added
- receive name of method as argument

```ruby
class SomeClass
  def self.singleton_method_added(method)
    puts "The singleton method #{method} has been added to #{self.inspect}"
  end

  def singleton_method_added(method)
    puts "The singleton method #{method} has been added to the instance"
  end
end
#=> The singleton method singleton_method_added has been added to SomeClass

object = SomeClass.new
def object.do_something; end
#=> "The singleton method do_something has been added to the instance"
```

### singleton_method\_removed

- is executed evey time a singleton method is removed
- receive name of method as argument

```ruby
class SomeClass
  def self.singleton_method_removed(method)
    puts "The singleton method #{method} has been removed"
  end

  def self.do_something; end
end
    
SomeClass.singleton_class.class_eval { remove_method :do_something }
#=> The singleton method do_something has been removed
```

### singleton_method\_undefined

- is executed evey time a singleton method is removed with _Module#undef\_method_
- receive name of method as argument

```ruby
class SomeClass
  def self.singleton_method_undefined(method)
    puts "The singleton method #{method} has been undefined"
  end

  def self.do_something; end
end
    
SomeClass.singleton_class.class_eval { undef_method :do_something }
#=> The singleton method do_something has been undefined
```


