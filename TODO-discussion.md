TO DO List
==========

I see the following things that need to be done to evolve metasim.

* [DONE] Remove the dependency from the deprecated `auto_ptr<>` idiom. Modern C++ compilers use by default the new C++ standard, where auto_ptr has been deprecated. It is currently used in `factory.hpp`, which is used mainly by the generic parser to create objects dynamically from text files.  
This would probably introduce a dependency on the compiler version: older compilers will not be able to compile metasim. However, we are in 2016 now, so I think it is the time to get rid of `auto_ptr<>`

* Consideration on the design of the factory. The factory MUST return an unique_ptr<manufacturedObj>, that is a pointer to the base class of an hierarchy. This is because we want to create a polymorphic object, that can then be used in a polymorphic way. In fact, we cannot write things like:

        RandomVar &x = FACT(RandomVar).create("delta", params);

  because we cannot have a reference to a temporary object. We cannot write :

        RandomVar x = FACT(RandomVar).create("delta", params);
    
  either, because the returned object is going to be "sliced". So, the only way to do this is to have:

        unique_ptr<RandomVar> px = FACT(RandomVar).create("delta", params);
    
  Of course, we are now owners of the object, and we have to be careful in passing it around. Remember to use `std::move(px);` so to make sure everything remains clearly readable.

* Having said this, `RandomVar::parse()` should return a `unique_ptr<>`, so I am going to change this soon.

* Remove dependency from pointers. The design of MetaSim and RTLib goes back to the early years of C++ and object oriented programming, when pointers were used everywhere. The use of pointers (and new/delete) can bring several problems, notably memory leaks, etc. We should:

   - use const references whenever possible

   - resort to copying objects rather than passing free pointers around. This simplifies programming a lot, and makes sure that the lifecycle of an object is always under control. In addition, this reduces, or eliminates the need for dynamic memory (new/delete)

   - resort to smart pointers whenever we need a dynamic object. Same reason as above.

  This change would impact a lot the event subsystem, to the point that we may need to rewrite or evolve part of RTLib. I think that is it worth to do it, because we gain in ease of programming. 

* Introduce a "real" parser. I am think of using tinyparser, my minimal library for writing parsers. Again this should simplify the creation of simulation objects from textual input files. 

-----

What do you think? 
