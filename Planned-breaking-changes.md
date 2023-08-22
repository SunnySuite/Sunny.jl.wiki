**Maybe**:

* Remove `:large_S` mode, and replace functionality with `rescale_couplings_for_large_S_limit!(sys)`.
* Remove `latvecs` from `System` constructor. Instead, create an empty system and require a reshaping.
