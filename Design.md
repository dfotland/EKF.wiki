I will use Python and numpy for the implementation.

There are three base classes:

World: the simulated world model. It contains the actual true state and evolution according to physics and the control inputs. It includes a noise.

Model: The Kahlman Filter model of the world. How does the state evolve given the control inputs. 

Filter: the Kahlman filter itself
