**Maybe**:

* Remove `latvecs` from `System` constructor. Instead, create an empty system and require a reshaping.
* Remove `biquad` argument to `set_exchange!` and force to go through the more general `set_pair_coupling!` interface.