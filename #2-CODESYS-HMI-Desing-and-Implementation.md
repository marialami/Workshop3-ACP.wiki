## Variables

Para la implementación en CODESYS, planteamos las variables de entrada (B1, B2, B3) y las de salida (H1, H2, H3, H4, H5) como variables globales:

` VAR_GLOBAL `

	B1: BOOL;

	B2: BOOL;

	B3: BOOL;

	H1: BOOL;

	H2: BOOL;

	H3: BOOL;

	H4: BOOL;

	H5: BOOL;

`END_VAR `

Teniendo las variables, podemos plantear el diagrama Ladder. El diagrama se ve de la siguiente forma:
![image](https://github.com/user-attachments/assets/538f9567-330b-4731-adeb-040ceda48dd5)

El primer escalón enciende la primera salida H1 cuando se cumplen las condiciones de que los primeros dos sensores estén activados y el tercero desactivado. Este es el escenario en que el tanqu
 