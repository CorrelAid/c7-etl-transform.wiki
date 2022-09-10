Functions to generate new diversity variables:

1. Getter - Functions that extract features from the data frame or generate new diversity variables if more than one feature or conditions are applied.
* _Nomenclature_: dv_get_\<function\>
* _Return_: pandas boolean list 
* _Example_: dv_get_beeintraechtigung_oder_behinderung(df)

2. Setter - Functions that append new diversity variables to a data frame.
* _Nomenclature_: dv_set_\<function\>
* _Return_: true if new column was appended; else false
* _Example_: dv_set_beeintraechtigung_oder_behinderung(df)