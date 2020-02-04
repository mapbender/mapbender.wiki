## Module compatibility status
|Module|Minimum version|
|---|---|
|mapbender/mapbender|v3.0.8.5-RC1|
|mapbender/fom|v3.1.10, v3.2.10|
|mapbender/mapbender-digitizer|v1.1.72|
|mapbender/coordinates-utility|1.0.7.2|
|mapbender/data-source|0.1.14|
|mapbender/data-manager|*incompatible*|
|mapbender/query-builder|*incompatible*|

Note that even though all code shipping directly within Mapbender is compatible, the configurations on some Mapbender Elements may produce incompatibilites. In particular, SearchRouter carries a free-form configuration of form types that must be retested and potentially updated to work with Symfony 3.x.

