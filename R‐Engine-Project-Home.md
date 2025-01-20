Summary
- [Guide](#guide)
- [Structure](#Structure)
- [Write unit tests](#Write-unit-tests)

## Guide
This page is for collaborators, if you're a user, visits these guides instead:    
Learn about entities [here](https://github.com/Julian52575/R-Type/wiki/Using-entities).    
Then, learn about components [here](https://github.com/Julian52575/R-Type/wiki/Using-components).    
Finally, learn about the utilities [here](https://github.com/Julian52575/R-Type/wiki/Using-the-GraphicManager).

## Structure
The rengine has 4 namespaces:
- `Rengine`: The namespace for the ecs.    
- `RNG`: The namespace for the rng function.    
- `UUID`: The namespace for the unique identifier.
- `Graphics`: The namespace for the graphical library wrapper.

## Write unit tests
1. Install google test:
    1. `git clone https://github.com/google/googletest.git`
    2. `cd googletest`
    3. `mkdir build`
    4. `cd build`
    5. `cmake ..`
    6. `make`
    7. `make install` (with system rights).
2. Go to the `tests` folder
3. Either create a new file ending with `_t.cpp` or update an existing one
    - When creating a new file, update `tests_run.sh` with the new test
4. Run all the tests using `tests_run.sh`