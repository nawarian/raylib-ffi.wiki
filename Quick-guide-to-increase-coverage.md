The quickest thing you can do to increase Raylib FFI's coverage is to simply port a new example from Raylib 3.5 to PHP.

You can check Raylib 3.5 C examples here: https://github.com/raysan5/raylib/tree/3.5.0/examples/.

**Port checklist:**

* Create a `.php` with same basename and path structure as Raylib's (e.g. `examples/core/core_2d_camera.c` becomes `examples/core/core_2d_camera.php`
* Translate all C calls to PHP calls
* Update `README.md`, section `Examples`, to tick off your newly added example
* Update `README.md`, section `FFI Proxy`, to tick off all new functions you've added
* Add unit tests that guarantees parameter proxying is correct
* Run `composer checks` to make sure your fresh code passes all tests and analysis
* Open a pull request and mark @nawarian as your reviewer
