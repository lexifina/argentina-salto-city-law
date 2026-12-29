# Salto: municipal law history in git

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is the law of Salto, Buenos Aires, Argentina, which global-law reads at `argentina/buenos-aires/salto/acts/`.

The municipal law of the Partido de Salto (Province of Buenos Aires), Argentina, as a git history: one file per article, one commit per ordinance on the day it took effect. `git log` lists the changes; checking out a date gives the text the record holds for that day.

It follows the shared design of [lexifina/global-law](https://github.com/lexifina/global-law), which places it at `ar-b-salto/`. The province's law is in [lexifina/argentina-buenos-aires-law](https://github.com/lexifina/argentina-buenos-aires-law) and Argentina's national law in [lexifina/argentina-law](https://github.com/lexifina/argentina-law).

The text is in Spanish, exactly as the source prints it.

## What this repository holds

490 official ordinance records as published by the municipal bulletin. Amendments are not consolidated. Each additional historical record has one oldest available text, dated using its source publication and commencement information. Different source records with the same ordinance number are retained separately; their source IDs distinguish their wording. Source numbering inconsistencies are preserved as printed.

| Folder | Ordinance | History |
| --- | --- | --- |
| `ordenanza/2018/007/` | Ordenanza 007/2017: Convalídase en todos sus términos el CONVENIO DE COOPERACION suscripto entre el MUNICIPIO DE SALTO y la UNIVERSIDAD EMPRESARIAL SIGLO 21 obr | text as published; recorded from 2018-09-06 |
| `ordenanza/2018/009/` | Ordenanza 009/2017: Convalídase en todos sus términos el CONVENIO MARCO a suscribir entre el MUNICIPIO DE SALTO y la DIRECCIÓN PROVINCIAL DEL REGISTRO DE LA PRO | text as published; recorded from 2018-09-06 |
| `ordenanza/2018/011/` | Ordenanza 011/2017: Destínase al ARCHIVO el Expediente Nº 354-D-2016, por los motivos expuestos en el exordio.- | text as published; recorded from 2018-09-06 |
| `ordenanza/2018/017/` | Ordenanza 017/2017: Autorizase a la Empresa INGENIERÍA DEL SUELO S.R.L. a utilizar el espacio público subterráneo en calle Profesor Dominguez Nº 531 de la Ciuda | text as published; recorded from 2018-09-06 |
| `ordenanza/2025/001/` | Ordenanza 001/2025: Autorízase al SINDICATO ÚNICO DE TRABAJADORES MUNICIPALES, a la puesta en circulación y venta de CIEN (100) BONOS CONTRIBUCIÓN, a un valor d | text as published; recorded from 2025-03-09 |
| `ordenanza/2025/005/` | Ordenanza 005/2025: MODIFICASE el Artículo 1º de la Ordenanza Nº 150/1997 y sus modificatorias, el que quedará redactado de la siguiente manera: | text as published; recorded from 2025-03-09 |
| `ordenanza/2025/162/` | Ordenanza 162/2024: CONVALIDESE la Adenda al Convenio de Recaudación suscripto oportunamente entre BAPRO Medios de Pagos S.A y el Municipio de Salto, obrante a | text as published; recorded from 2025-03-09 |
| `ordenanza/2025/163/` | Ordenanza 163/2024: DEROGUESE la Ordenanza N° 058/2022.- | text as published; recorded from 2025-03-09 |
| `ordenanza/2025/168/` | Ordenanza 168/2024: Las obligaciones de carácter fiscal consistentes en Tasas, Derechos y demás Contribuciones que la Municipalidad de Salto establezca, se regi | text as published; recorded from 2025-01-01 |
| `ordenanza/2025/172/` | Ordenanza 172/2024: Apruébese la Programación de los Recursos y el Presupuesto General de Gastos de la Municipalidad de Salto, correspondiente al Ejercicio 2025 | text as published; recorded from 2025-03-09 |
| `ordenanza/2025/008/` | Ordenanza 008/2024: CONVALIDENSE en todos sus términos los Decretos N.º 2969/23, N° 2968/23, N° 2958/23, N° 2960/23, N° 2959/23, N° 2961/23, N° 2962/23, N° 2955 | text as published; recorded from 2025-03-20 |
| `ordenanza/2025/157/` | Ordenanza 157/2024: AUTORIZASE la realización en el predio del kartódromo Club “Colonia el Rincón”, de carreras de karting, las que deberán llevarse a cabo en l | text as published; recorded from 2025-03-20 |
| `ordenanza/2025/003/` | Ordenanza 003/2024: AUTORÍZASE al Departamento Ejecutivo a suscribir la ESCRITURACIÓN de la Vivienda N.º 6 del Barrio 49 Viviendas “Plan Solidaridad” de la ciud | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/007/` | Ordenanza 007/2024: Autorizase a la Sra., Curkovic Marisa D.N.I.: 21.955.995 al uso del espacio público consistente en un espacio de hasta seis con cincuenta (6 | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/020/` | Ordenanza 020/2024: IMPONESE el nombre de “Centro Cultural OSCAR ALFREDO “CATA” EVANGELINA” al edificio público municipal (ex casino) emplazado sobre calle Belm | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/023/` | Ordenanza 023/2024: CONVALÍDASE en todos sus términos el Convenio y su Protocolo Adicional suscripto entre la Municipalidad de Salto y la Facultad de Ciencias E | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/024/` | Ordenanza 024/2024: AUTORÍZASE al Departamento Ejecutivo a suscribir la ESCRITURACIÓN de la Vivienda identificada catastralmente como CIRCUNSCRIPCION II, SECCIO | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/026/` | Ordenanza 026/2024: Autorizase a la Sra. Lafalce, María Susana D.N.I.: 5.814.510 al uso del espacio público consistente en un espacio de hasta seis con cincuent | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/028/` | Ordenanza 028/2024: Autorizase a la Sra. Ferrando, Elsa Azucena D.N.I.: N° 14.100.188 al uso del espacio público consistente en un espacio de hasta seis con cin | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/030/` | Ordenanza 030/2024: CONVALIDENSE en todos sus términos los Decretos N.º 0218/24, N° 0222/24, N° 0223/24, N° 0234/24, N° 0226/24, N° 0236/24, N° 0237/24, N° 0342 | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/033/` | Ordenanza 033/2024: MODIFICASE el artículo 12º de la Ordenanza General de Tránsito N.º 137/12, incorporando un estacionamiento reservado para motocicletas en ca | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/035/` | Ordenanza 035/2024: Autorízase a la ASOCIACION DE BOMBEROS VOLUNTARIOS DE ARROYO DULCE, a la puesta en circulación y venta de TRECIENTOS TREINTA Y TRES (333) BO | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/105/` | Ordenanza 105/2024: AUTORIZASE al Centro de Ingenieros Agrónomos de Salto a utilizar el uso del espacio público de diferentes sitios del Partido de Salto en el | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/111/` | Ordenanza 111/2024: AUTORIZASE a la SRA. MARÍA ACOSTA CARRIZO D.N.I. N° 22.949.933, al cierre del tránsito vehicular de calle Piedras entre Güemes y Arenales de | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/113/` | Ordenanza 113/2024: AUTORIZASE a la SRA. MARÍA DE LOS ÁNGELES GUTIERREZ D.N.I. N° 25.406.693, al cierre del tránsito vehicular de calle 25 de Mayo entre Arenale | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/114/` | Ordenanza 114/2024: AUTORIZASE a la Sra. FÁTIMA MOHR D.N.I. N° 28.985.052, al cierre del tránsito vehicular de calle San Pablo entre Bolívar y Viamonte de nuest | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/115/` | Ordenanza 115/2024: AUTORIZASE a la SRA. VALERIA RIVALORA D.N.I. N° 31.195.767, al cierre del tránsito vehicular de calle Tucumán entre Avenida Hipólito Yrigoye | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/116/` | Ordenanza 116/2024: IMPONGASE el nombre de YOANA TORELLI a la arteria ubicada desde la coordenada -34.296689, -60.230680, en la intersección de Avenida Hipólito | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/119/` | Ordenanza 119/2024: CONVALIDENSE en todos sus términos los Decretos N° 2010/24; N°2002/24; N°2001/24; N°2000/24; N°1986/24; N°1985/24; N°1984/24; N°1964/24; N°1 | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/123/` | Ordenanza 123/2024: MODIFICASE el Artículo 1° de la Ordenanza N°068/2015 el que quedará redactado de la siguiente manera: | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/129/` | Ordenanza 129/2024: AUTORIZASE a la SRA. YAMILA GAMARRA D.N.I. N° 31.250.369, al cierre del tránsito vehicular de calle Raúl Alfonsín entre El Salvador y Hondur | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/130/` | Ordenanza 130/2024: OTORGASE al Departamento Ejecutivo una prórroga de SESENTA (60) días, para la presentación del Presupuesto General de Gastos para el Ejercic | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/131/` | Ordenanza 131/2024: CONVALIDENSE en todos sus términos los Decretos N° 2235/24; N°2263/24; N°2306/24; N° 2310/24; N° 2311/24; N° 2314/24; N° 2321/24; N° 2358/24 | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/133/` | Ordenanza 133/2024: CONVALIDENSE en todos sus términos los Decretos N° 2176/24 y N° 2129/24 que se autorizó el cierre del tránsito vehicular con motivo de reali | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/134/` | Ordenanza 134/2024: AUTORÍZASE al Departamento Ejecutivo a suscribir la ESCRITURACIÓN del Inmueble identificado catastralmente como CIRC. II. SECC. B, MZ. 128d, | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/136/` | Ordenanza 136/2024: MODIFICASE el Artículo 12º de la Ordenanza General de Tránsito Nº 137/2012, incorporando un nuevo estacionamiento de bicicletas y motociclet | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/139/` | Ordenanza 139/2024: AUTORÍZASE a la empresa M.S.F Constructora Vial & Civil S.R.L. al uso del espacio público subterráneo en calle Cristóbal Colón y Chile de la | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/141/` | Ordenanza 141/2024: AUTORIZASE a la SRA. ALESSANDRO ANTONELA D.N.I. N°34.781.955, al cierre del tránsito vehicular de calle Jujuy entre Paraná y Dr. Bonfiglio d | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/145/` | Ordenanza 145/2024: AUTORÍZASE al Sr. Casanovas Carlos Alberto D.N.I N° 4.978.893 al uso del espacio público para la construcción de una dársena de estacionamie | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/156/` | Ordenanza 156/2024: MODIFICASE el Anexo I de la Ordenanza N° 122/2024 rectificando la siguiente información: Ordenanza N° 182/2021, a nombre de MANCINELLO MAURO | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/159/` | Ordenanza 159/2024: AUTORIZASE al SR. SACHETTO LUCIANO D.N.I. N° 26.972.264 al cierre del tránsito vehicular de calle Libertad entre Castelli y Berutti de nuest | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/161/` | Ordenanza 161/2024: AUTORIZASE a la SRA. MARTÍNEZ AGOSTINA D.N.I. N° 27.329.222 al cierre del tránsito vehicular de Avenida Antártida Argentina entre Pte. H. Il | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/166/` | Ordenanza 166/2024: AUTORIZASE a la SRA. MONSALVE SABRINA D.N.I. N° 30.237.685 al cierre del tránsito vehicular de calle República de Croacia entre Tristán Lobo | text as published; recorded from 2025-03-23 |
| `ordenanza/2025/038/` | Ordenanza 038/2024: Autorizase la realización en el predio del kartódromo Club “Colonia el Rincón”, de carreras de karting, las que deberán llevarse a cabo en l | text as published; recorded from 2025-03-26 |
| `ordenanza/2025/062/` | Ordenanza 062/2024: Impóngase el nombre “María Catalina Echevarría” a la calle sin nombre ubicada desde el punto georeferenciado -34.284510, -60.246823 en la in | text as published; recorded from 2025-03-26 |
| `ordenanza/2025/065/` | Ordenanza 065/2024: MODIFICASE el Artículo 2º de la Ordenanza General de Tránsito Nº 137/2012, Inciso C sentido Norte – Sur incorporando “Olavarría desde Buenos | text as published; recorded from 2025-03-26 |
| `ordenanza/2025/074/` | Ordenanza 074/2024: CONVALÍDENSE en todos sus términos los Decretos N° 1198/24, 1201/24 , 1202/24, , 1222/24, 1260/24, 1267/2024, 1285/24, 1263/24, 1288/24, 128 | text as published; recorded from 2025-03-26 |
| `ordenanza/2025/076/` | Ordenanza 076/2024: AUTORÍZASE a la empresa Ingeniería del Suelo SRL al uso del espacio público subterráneo en calle Camila Rolón e/ Tacuarí y French de la Ciud | text as published; recorded from 2025-03-26 |
| `ordenanza/2025/078/` | Ordenanza 078/2024: Modifíquese el art. 8° de la Ordenanza General de Tránsito 137/12, el que quedara redactado de la siguiente manera: | text as published; recorded from 2025-03-26 |
| `ordenanza/2025/079/` | Ordenanza 079/2024: DERÓGASE la Ordenanza Nº 017/2023.- | text as published; recorded from 2025-03-26 |
| `ordenanza/2025/082/` | Ordenanza 082/2024: Convalídese el exceso presupuestario de Pesos Ciento Dieciocho Mil Novecientos Veintiséis con 56/100 ctvs. ($ 118.926,56-), a fin de reconoc | text as published; recorded from 2025-03-26 |
| `ordenanza/2025/083/` | Ordenanza 083/2024: DECLARASE de “INTERÉS MUNICIPAL Y COMUNAL” los actos que se realizarán con motivo del Bicentenario de la Parroquia “LA CONVERSION DE SAN PAB | text as published; recorded from 2025-03-26 |
| `ordenanza/2025/085/` | Ordenanza 085/2024: AUTORIZASE a la Sra. Carla Aguilar D.N.I. N° 23.366.193, al cierre del tránsito vehicular de calle Juana Azurduy N° 84 de nuestra Cuidad, el | text as published; recorded from 2025-03-26 |
| `ordenanza/2025/086/` | Ordenanza 086/2024: Autorizase a la Sra. Chávez María Luisa D.N.I.: 3.388.783 al uso del espacio público consistente en un espacio de hasta seis con cincuenta ( | text as published; recorded from 2025-03-26 |
| `ordenanza/2025/087/` | Ordenanza 087/2024: Autorizase al Sr. Baratta Luis Enrique D.N.I.: 4.957.987 al uso del espacio público para la realización de la obra de AMPLIACIÓN de la RED C | text as published; recorded from 2025-03-26 |
| `ordenanza/2025/088/` | Ordenanza 088/2024: CONVALIDENSE en todos sus términos los Decretos N° 1646/24; N°1647/24; N°1542/24; N° 1506/24; N°1523/24; N° 1487/24; N° 1488/24; N°1489/24; | text as published; recorded from 2025-03-26 |
| `ordenanza/2025/090/` | Ordenanza 090/2024: IMPONGASE el nombre de “SALVADOR” al Centro de Desarrollo Infantil Municipal de Salto, que actualmente funciona en la sede edilicia ubicada | text as published; recorded from 2025-03-26 |
| `ordenanza/2025/095/` | Ordenanza 095/2024: CONVALIDENSE en todos sus términos los Decretos N° 1629/24, N° 1689/24 y N° 1722/24, los mismos se autorizaron cierres de calles con motivo | text as published; recorded from 2025-03-26 |
| `ordenanza/2025/097/` | Ordenanza 097/2024: Modificase el Artículo 9º de la Ordenanza Nº 087/2015 el que queda redactado de la siguiente manera: “en los supuestos previstos en el Artíc | text as published; recorded from 2025-03-26 |
| `ordenanza/2025/098/` | Ordenanza 098/2024: MODIFICASE el Artículo 243º inc. C de la Ordenanza Fiscal Nº 215/2023, el que quedará redactado de la siguiente manera: | text as published; recorded from 2025-03-26 |
| `ordenanza/2025/100/` | Ordenanza 100/2024: CONDÓNESE la deuda por la Tasa de Servicios Sanitarios y por la Tasa de Alumbrado, Conservación y Seguridad de la Vía Pública, incluyendo mu | text as published; recorded from 2025-03-26 |
| `ordenanza/2025/042/` | Ordenanza 042/2024: CONVALIDENSE en todos sus términos los Decretos N.º 3431/23; N° 3430/23, N° 3429/23, N° 3428/23, N° 3427/23, N° 3426/23, N° 3415/23, N° 3376 | text as published; recorded from 2025-03-30 |
| `ordenanza/2025/050/` | Ordenanza 050/2024: CONVALIDENSE en todos sus términos los Decretos Nº 0528/24; N° 0429/24, N° 0208/24, N° 0207/24, N° 0206/24 y N° 0205/24, librados por el Dep | text as published; recorded from 2025-03-30 |
| `ordenanza/2025/059/` | Ordenanza 059/2024: MODIFICASE el artículo 12º de la Ordenanza General de Tránsito N.º 137/12, incorporando un estacionamiento reservado para motocicletas en ca | text as published; recorded from 2025-03-30 |
| `ordenanza/2025/099/` | Ordenanza 099/2024 (registro SIBOM 2188547) | text as published; recorded from 2024-09-01 |
| `ordenanza/2025/010/` | Ordenanza 010/2025: Declárese bienes de interés patrimonial a todos atadores de hierro existentes en la ciudad de Salto. – | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/011/` | Ordenanza 011/2025: AUTORIZASE la realización en el predio del kartódromo Club “Colonia el Rincón”, de carreras de karting, las que deberán llevarse a cabo en l | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/012/` | Ordenanza 012/2025: CONVALIDENSE en todos sus términos los Decretos N° 2781/24; N° 2782/24; N° 2791/24; N° 2817/24; N° 2822/24; N° 2883/24; N° 2884/24; N° 2897/ | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/014/` | Ordenanza 014/2025: MODIFICASE el Artículo 12º de la Ordenanza General de Tránsito Nº 137/2012, incorporando un nuevo estacionamiento de bicicletas y motociclet | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/016/` | Ordenanza 016/2025: Autorízase a la Empresa Ingar Urbanizaciones S.A a utilizar el espacio público subterráneo en calle Carlos Gardel y A. Virto de la ciudad de | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/018/` | Ordenanza 018/2025: DESAFECTASE la superficie de 663,57 metros cuadrados que forma parte de la PAR. I, CIRC. II, SECC. A, CH. 38, MZA. 38B de la ciudad de Salto | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/021/` | Ordenanza 021/2025: AUTORÍZASE al Departamento Ejecutivo a suscribir la escrituración la vivienda N° 07 del Barrio “49 Viviendas- Plan Solidaridad” designado ca | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/022/` | Ordenanza 022/2025: AUTORÍZASE al Departamento Ejecutivo a suscribir la escrituración del inmueble identificado catastralmente CIRC. II, SECC. A, CH. 11, MZA. 1 | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/025/` | Ordenanza 025/2025: AUTORÍZASE a la empresa M.S.F Constructora Vial & Civil S.R.L. al uso del espacio público subterráneo en calle Quinquela Martín entre Raúl S | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/027/` | Ordenanza 027/2025: La presente Ordenanza tiene por finalidad dar continuidad y actualizar el Plan Regulador Urbano 2025-2029 con la finalidad de proteger el ar | text as published; recorded from 2025-05-16 |
| `ordenanza/2025/031/` | Ordenanza 031/2025: Autorícese al Departamento Ejecutivo a formalizar contratos de locación con opción de compra bajo la modalidad de contratos de Leasing con P | text as published; recorded from 2025-05-16 |
| `ordenanza/2025/032/` | Ordenanza 032/2025: CONVALIDENSE en todos sus términos los Decretos N° 0594/25, N° 0655/25, N° 0654/25, N° 0653/25, N° 0672/25, N° 0684/25, N° 0683/25, N° 0682/ | text as published; recorded from 2025-05-16 |
| `ordenanza/2025/036/` | Ordenanza 036/2025: AUTORIZASE a la Sra. Giacone Patricia Mónica D.N.I. N° 21.886.552 al uso del espacio público consistente en un espacio de hasta seis con cin | text as published; recorded from 2025-05-16 |
| `ordenanza/2025/041/` | Ordenanza 041/2025: AUTORIZASE a la Sra. Páez Karina, D.N.I. N° 31.538.499 al cierre del tránsito vehicular de calle Neuquén entre Dr. Bonfiglio y Prof. Domíngu | text as published; recorded from 2025-05-16 |
| `ordenanza/2025/043/` | Ordenanza 043/2005 (registro SIBOM 2229090) | text as published; recorded from 2025-06-12 |
| `ordenanza/2025/048/` | Ordenanza 048/2025: AUTORIZASE a la Sra. Gerez Clementina Beatriz D.N.I. N° 14.623.165 al uso del espacio público consistente en un espacio de hasta seis con ci | text as published; recorded from 2025-06-12 |
| `ordenanza/2025/049/` | Ordenanza 049/2025: AUTORIZASE a Telefónica Móviles Argentina S.A a utilizar el espacio público aéreo y subterráneo para la realización de la obra correspondien | text as published; recorded from 2025-06-12 |
| `ordenanza/2025/052/` | Ordenanza 052/2025: AUTORIZASE a Telefónica Móviles Argentina S.A a utilizar el espacio público aéreo y subterráneo para la realización de la obra correspondien | text as published; recorded from 2025-06-12 |
| `ordenanza/2025/063/` | Ordenanza 063/2025: AUTORIZASE al Sr. Néstor Hugo Abril D.N.I. N° 4.952.419 al uso del espacio público consistente en un espacio de hasta seis con cincuenta (6, | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/064/` | Ordenanza 064/2025: CONVALIDENSE en todos sus términos los Decretos N° 1132/25, N° 1143/25, N° 1155/25, N° 1190/25, N° 1237/25, N° 1241/25, N° 1272/25 y N° 1273 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/066/` | Ordenanza 066/2025: Autorizase a la Sra. Paccor Yamila Magalí, D.N.I. N° 29.496.093, al uso del espacio público para la realización de la obra de ampliación de | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/067/` | Ordenanza 067/2025: AUTORIZASE a la Sra. More Micaela, D.N.I. N° 38.485.358 al cierre del tránsito vehicular de calle Presbítero Cabral entre Avenida España y R | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/069/` | Ordenanza 069/2025: MODIFICASE el Artículo 12º de la Ordenanza General de Tránsito Nº 137/2012, incorporando un nuevo estacionamiento de bicicletas y motociclet | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/072/` | Ordenanza 072/2025: AUTORÍZASE a la empresa M.S.F Constructora Vial & Civil S.R.L. al uso del espacio público subterráneo en calle Paraguay entre Luis Traverso | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/073/` | Ordenanza 073/2025: AUTORÍZASE a la empresa M.S.F Constructora Vial & Civil S.R.L. al uso del espacio público subterráneo en calle Uruguay y Luis Traverso de nu | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/075/` | Ordenanza 075/2025: Autorízase a la Asociación de Bomberos Voluntarios de Arroyo Dulce a la puesta en circulación y venta de trecientos treinta y tres (333) bon | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/091/` | Ordenanza 091/2025: AUTORIZASE al Sr. Bilbao Claudio José, D.N.I N° 22.575.241 al cierre del tránsito vehicular de calle Avenida España entre H. Conti y Pancho | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/093/` | Ordenanza 093/2025: DEROGUESÉ las Ordenanzas N° 158/2001 y N° 097/2013.- | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/094/` | Ordenanza 094/2025: Modifíquese el Art. 1° de la Ordenanza N° 061/2025 el cual quedará redactado de la siguiente manera: | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/101/` | Ordenanza 101/2025: AUTORIZASE a la Sra. Páez María Eugenia D.N.I N° 34.433.548 al cierre del tránsito vehicular de calle Neuquén entre Bonfiglio y Profesor Dom | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/102/` | Ordenanza 102/2025: AUTORIZASE al Sr. Ortiz Eber Alejandro D.N.I N° 26.051.069 al cierre del tránsito vehicular de calle Güemes entre Piedras y Bernardino Esper | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/106/` | Ordenanza 106/2025: AUTORIZASE a la Sra. Pagani Paola Raquel D.N.I N° 34.781.995 | text as published; recorded from 2025-08-29 |
| `ordenanza/2025/109/` | Ordenanza 109/2025: AUTORIZASE al Sr. Etcheverry Maximiliano D.N.I N° 34.781.733 al cierre del tránsito vehicular de calle Carlos Gardel entre Antonio Virto y J | text as published; recorded from 2025-08-29 |
| `ordenanza/2025/118/` | Ordenanza 118/2025: AUTORIZASE a la Sra. María Velázquez D.N.I N° 31.538.406 al cierre del tránsito vehicular de calle San Pablo entre Rodríguez Peña y Alberti | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/122/` | Ordenanza 122/2025: AUTORIZASE al Sr. Leandro Desimone D.N.I. N° 25.406.689 | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/125/` | Ordenanza 125/2025: AUTORIZASE al Sr. Pablo Ochoa, D.N.I N° 34.433.791 al uso del espacio público del Parque Tobin el día 22 de noviembre del corriente año en e | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/126/` | Ordenanza 126/2025: AUTORIZASE al Sr. Edgardo Abel Ibáñez, D.N.I N° 17.320.827 Al uso del espacio público del Parque Tobin el día 04 de octubre del corriente añ | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/128/` | Ordenanza 128/2025: Aceptase la renuncia del Martillero y Corredor Público Roberto José Azzaro DNI Nº 12.131.951 a su condición de integrante Titular del Tribun | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/135/` | Ordenanza 135/2025: CONVALIDENSE en todos sus términos los Decretos N° 2142/25 y N° 2141/25 librados por el Departamento Ejecutivo Ad-Referéndum, por los cuales | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/142/` | Ordenanza 142/2025: AUTORIZASE a la Sra. Susana Pereyra, D.N.I N° 28.674.564 al uso del espacio público consistente en un espacio de hasta seis con cincuenta (6 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/150/` | Ordenanza 150/2025: CONVALIDENSE en todos sus términos los Decretos N°2531/25; N° 2453/25; N° 2432/25 y N° 2454/25 librados por el Departamento Ejecutivo Ad-Ref | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/160/` | Ordenanza 160/2025: AUTORIZASE a la Directora del Jardín de Infantes N° 906 Sra. Yamila Trilla al corte de calle Alsina entre Latrubesse y Vieytes de nuestra Cu | text as published; recorded from 2026-01-08 |
| `ordenanza/2025/164/` | Ordenanza 164/2025: AUTORIZASE a la Sra. Marcela Schechtel D.N.I N° 22.378.226 al uso del espacio público del Camping Municipal para el día 20 de noviembre del | text as published; recorded from 2026-01-08 |
| `ordenanza/2025/170/` | Ordenanza 170/2025: AUTORIZASE al Departamento Ejecutivo a aceptar la única oferta presentada en la Licitación Privada Nº 09/2025, por parte de la firma LUROJO | text as published; recorded from 2026-01-08 |
| `ordenanza/2025/174/` | Ordenanza 174/2025: AUTORIZASE a la Sra. Daiana Budiño, D.N.I N° 36.762.347 al uso del espacio público del Parque Tobin el día 14 de diciembre del corriente año | text as published; recorded from 2026-01-08 |
| `ordenanza/2025/175/` | Ordenanza 175/2025: AUTORIZASE a la Sra. Jésica Ballanti, D.N.I N°29.598.614 al cierre del tránsito vehicular de calle Córdoba entre Hipólito Yrigoyen y Profeso | text as published; recorded from 2026-01-08 |
| `ordenanza/2026/176/` | Ordenanza 176/2025: Las obligaciones de carácter fiscal consistentes en Tasas, Derechos y demás Contribuciones que la Municipalidad de Salto establezca, se regi | text as published; recorded from 2026-01-01 |
| `ordenanza/2026/001/` | Ordenanza 001/2026: MODIFICASE el Artículo 12º de la Ordenanza General de Tránsito Nº 137/2012, incorporando un nuevo estacionamiento de bicicletas y motociclet | text as published; recorded from 2026-01-25 |
| `ordenanza/2026/005/` | Ordenanza 005/2026: Autorízase a la Asociación de Bomberos Voluntarios de Gahan a la puesta en circulación y venta de un bono contribución durante el año 2026.- | text as published; recorded from 2026-01-25 |
| `ordenanza/2026/006/` | Ordenanza 006/2026: Autorícese al Departamento Ejecutivo a formalizar contratos de locación con opción de compra bajo la modalidad de contratos de Leasing con P | text as published; recorded from 2026-01-25 |
| `ordenanza/2026/007/` | Ordenanza 007/2026: MODIFICASE el Artículo 1º de la Ordenanza Nº 150/1997 y sus modificatorias, el que quedará redactado de la siguiente manera: | text as published; recorded from 2026-01-25 |
| `ordenanza/2026/008/` | Ordenanza 008/2026: Adhesión a la Ley Provincial N° 15.510. Adhiérase la Municipalidad de Salto a las disposiciones de la Ley Provincial N° 15.510 de Régimen Pr | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/010/` | Ordenanza 010/2026: CONVALIDENSE en todos sus términos los Decretos N° 2933/25; N° 2932/25; N° 2928/25; N° 2920/25; N° 2919/25; N° 2918/25; N° 2913/25; N° 2912/ | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/011/` | Ordenanza 011/2026: AUTORÍZASE a la empresa M.S.F Constructora Vial & Civil S.R.L. al uso del espacio público subterráneo en calle Dr. Montes entre San Luis y S | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/012/` | Ordenanza 012/2026: AUTORÍZASE a la empresa M.S.F Constructora Vial & Civil S.R.L. al uso del espacio público subterráneo en calle Gabriela Mistral entre Avenid | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/013/` | Ordenanza 013/2026: AUTORIZASE a Eliana Juarez, D.N.I N° 29.662.240 al cierre del tránsito vehicular de calle Remedios de Escalada entre Arufe y Guardia Avanzad | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/017/` | Ordenanza 017/2026: AUTORIZASE al Departamento Ejecutivo a transferir la titularidad del inmueble identificado catastralmente como CIRC. II- SECC. A- CH. 32- MZ | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/020/` | Ordenanza 020/2026: CONVALIDENSE en todos sus términos los Decretos N° 3036/25; N° 3019/25; N° 3017/25; N° 3004/25; N° 2997/25; N° 2994/25; N° 2951/25; N° 2011/ | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/021/` | Ordenanza 021/2026: AUTORIZASE a Ana María Zárate, D.N.I N° 14.795.096 al uso del espacio público consistente en un espacio de hasta seis con cincuenta (6,50) m | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/029/` | Ordenanza 029/2026: AUTORÍZASE a la empresa M.S.F Constructora Vial & Civil S.R.L. al uso del espacio público subterráneo en calle Agustín Magaldi entre H. Cast | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/032/` | Ordenanza 032/2026: Autorízase a la Asociación de Bomberos Voluntarios de Arroyo Dulce a la puesta en circulación y venta de bonos contribución a un valor de | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/033/` | Ordenanza 033/2026: AUTORIZASE a Noelia Gutiérrez, D.N.I N° 29.755.845 al cierre del tránsito vehicular de calle Azucena Villaflor entre Juana Azurduy y Micaela | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/034/` | Ordenanza 034/2026: AUTORIZASE a Andrea Fabiana Basilio D.N.I N° 17.364.977 al uso del espacio público consistente en un espacio de hasta seis con cincuenta (6, | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/039/` | Ordenanza 039/2024 (registro SIBOM 2374404) | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/042/` | Ordenanza 042/2026: Aceptase la renuncia del Sr. Salas Cándido Modesto, D.N.I N° 24.493.098, obrante a fs. 1 del Expediente Nº 4099-40265/25 o Nº 087-E-25, a la | text as published; recorded from 2026-05-31 |
| `ordenanza/2026/043/` | Ordenanza 043/2026: CONDÓNESE la deuda devengada en concepto de las Tasas de Alumbrado, Limpieza y Conservación de la Vía Pública y Tasa de Servicios Sanitarios | text as published; recorded from 2026-05-31 |
| `ordenanza/2026/045/` | Ordenanza 045/2026: AUTORIZASE al Ministerio de Trabajo de la Provincia de Buenos Aires al uso de un sector del inmueble municipal identificado catastralmente c | text as published; recorded from 2026-05-31 |
| `ordenanza/2026/049/` | Ordenanza 049/2026: AUTORIZASE al Departamento Ejecutivo a transferir la titularidad del inmueble identificado catastralmente como CIRC II- SECC A- CH 32- MZA 3 | text as published; recorded from 2026-05-31 |
| `ordenanza/2026/051/` | Ordenanza 051/2026: AUTORIZASE a María Soledad Evangelista, D.N.I N° 26.051.181, al cierre del tránsito vehicular de calle 25 de Mayo entre Lavalle y San Martín | text as published; recorded from 2026-05-31 |
| `ordenanza/2026/054/` | Ordenanza 054/2026: CONVALIDESE en todos sus términos el Decreto N° 1014/26 librado por el Departamento Ejecutivo Ad-Referéndum, por el cual se autorizó el cier | text as published; recorded from 2026-07-26 |
| `ordenanza/2026/057/` | Ordenanza 057/2026: AUTORIZASE a María Romina Gernet, D.N.I N° 26.972.245 al cierre del tránsito vehicular de calle Avenida Italia entre Jujuy y San Juan de nue | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/058/` | Ordenanza 058/2026: AUTORIZASE al Departamento Ejecutivo Municipal a suscribir el convenio de subrogación de obligación de pago con la Sra. Alicia Matilde Peder | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/059/` | Ordenanza 059/2026: Autorizase al Sr. Marcelo Fresia, D.N.I N° 18.001.488 a la colocación de bolardos en la vereda de su local comercial cito en calle 25 de May | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/060/` | Ordenanza 060/2026: Autorizase a la Directora del Centro de Día Municipal, Victoria Bolinaga, a la colocación de bolardos en la vereda de la institución en call | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/062/` | Ordenanza 062/2026: CONVALIDESE en todos sus términos el Decreto N° 1299/26 librado por el Departamento Ejecutivo Ad-Referéndum, por el cual se autorizó la util | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/063/` | Ordenanza 063/2026: CONVALIDESE en todos sus términos los Decretos N° 1182/26; N° 1134/26 y N° 1275/26 librados por el Departamento Ejecutivo Ad-Referéndum por | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/066/` | Ordenanza 066/2026: DEROGUESE la Ordenanza N° 086/25.- | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/068/` | Ordenanza 068/2026: AUTORIZASE a Marina Paola Carnero D.N.I N° 30.308.738 al cierre del tránsito vehicular de calle Ecuador entre Rojas y El Salvador de nuestra | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/069/` | Ordenanza 069/2026: AUTORIZASE a Alejandra Suarez, D.N.I N° 29.902.604 al cierre del tránsito vehicular de calle Francia entre Cristobal Colon y Piedra Buena de | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/072/` | Ordenanza 072/2026: AUTORIZASE a Rocío Róvere, D.N.I N° 36.571.032, al cierre del tránsito vehicular de calle Sarmiento entre San Pablo y Buenos Aires de nuestr | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/073/` | Ordenanza 073/2026: Dese por reconocida la Sociedad de Berdier y la constitución de su Comisión Directiva de acuerdo a la nómina que se incorpora como Anexo I e | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/074/` | Ordenanza 074/2026: HOMOLOGASE el Estatuto de la Comisión de Fomento de Barrio “Retiro” en el marco del Artículo 13º Inciso 2) de la Ordenanza Nº 063/99 que reg | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/075/` | Ordenanza 075/2026: Deróguense las Ordenanzas N° 121/84, N° 132/88 y N° 128/25 y toda normativa que se oponga a la presente. - | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/077/` | Ordenanza 077/2026: Convalídese en todos sus términos los Decretos N° 1409/26; N° 1408/26; N° 1402/26; N° 1403/26; N° 1395/26; N° 1429/26 y N° 1427/26 librados | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/079/` | Ordenanza 079/2026: Convalídese en todos sus términos los Decretos N° 1434/26; N° 1441/26; N° 1440/26 y N° 1454/26 librados por el Departamento Ejecutivo Ad-Ref | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/082/` | Ordenanza 082/2026: Convalídese en todos sus términos el Decreto N° 1214/26 librado por el Departamento Ejecutivo Ad-Referéndum por el cual se autorizó a la Dir | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/084/` | Ordenanza 084/2026: Autorícese al Sr. Juan Ramón Belluccia, D.N.I N° 31.538.394 a la colocación de bolardos en la vereda de su local comercial cito en Avenida H | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/085/` | Ordenanza 085/2026: Convalídese en todos sus términos los Decretos N° 1632/26; N° 1598/26; N° 1579/26 y N° 1597/26 librados por el Departamento Ejecutivo Ad-Ref | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/086/` | Ordenanza 086/2026: Desaféctase del destino de Espacio Verde y Libre Público el inmueble identificado catastralmente como como Circunscripción II, Sección A, Ch | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/087/` | Ordenanza 087/2026: Autorícese a Andrea Danura, D.N.I N° 24.137.418, al cierre del tránsito vehicular de calle San Pablo entre Las Heras y Balcarce de nuestra c | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/089/` | Ordenanza 089/2026: Autorícese a Valeria Spataro, D.N.I N° 31.538.543, al cierre del tránsito vehicular de calle Avenida Italia entre Córdoba y San Juan de nues | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/094/` | Ordenanza 094/2026: Autorícese al Departamento Ejecutivo a otorgar en comodato a la Cooperativa de Servicios Públicos LTDA. de Arroyo Dulce dos (2) porciones de | text as published; recorded from 2026-10-08 |
| `ordenanza/2026/095/` | Ordenanza 095/2026: Convalídese en todos sus términos los Decretos N° 1512/26; N° 1692/26 y N° 1743/26 librados por el Departamento Ejecutivo Ad-Referéndum por | text as published; recorded from 2026-10-08 |
| `ordenanza/2026/099/` | Ordenanza 099/2026: Apruébese en todos sus términos el modelo de convenio a firmar entre la Municipalidad de Salto y la Cooperativa de Trabajo “Fuerza Guillón I | text as published; recorded from 2026-10-08 |
| `ordenanza/2026/102/` | Ordenanza 102/2026: Autorícese a Sabrina Barrera, D.N.I N° 36.106.202, al cierre del tránsito vehicular de calle M. y M. Charras entre Córdoba y La Pampa de nue | text as published; recorded from 2026-10-08 |
| `ordenanza/2026/106/` | Ordenanza 106/2026: Convalídese en todos sus términos los Decretos 1802/26; N° 1829/26 y N° 1830/26 librados por el Departamento Ejecutivo Ad-Referéndum por los | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/107/` | Ordenanza 107/2026: Autorícese al Departamento Ejecutivo a transferir la titularidad del inmueble identificado catastralmente como CIRC II- SECC A- CH 32- MZA 3 | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/111/` | Ordenanza 111/2026: Autorícese a Lucila Lonzo, D.N.I N° 29.407.530, al cierre del tránsito vehicular de calle Libertad entre Pueyrredón y Latrubesse de nuestra | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/113/` | Ordenanza 113/2026: Autorícese al Departamento Ejecutivo a transferir la titularidad del inmueble identificado catastralmente como CIRC II- SECC A- CH 32- MZA 3 | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/116/` | Ordenanza 116/2026: Autorícese a Aldana Roca, D.N.I N° 28.142.309, al cierre del tránsito vehicular de calle Bernardino Esperanza entre Doroteo Gómez y Pueyrred | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/117/` | Ordenanza 117/2026: Convalídese en todos sus términos los Decretos N° 2020/26; N° 2007/26; N° 1984/26; N° 1999/26; N° 1998/26; N° 1978/26 y N° 1968/26 librados | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/118/` | Ordenanza 118/2026: Autorícese al Departamento Ejecutivo a suscribir a la escrituración privada del inmueble identificado catastralmente como CIRC II- SECC A- C | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/119/` | Ordenanza 119/2026: Autorícese a Joaquín Gómez, D.N.I N° 44.518.237, al cierre del tránsito vehicular de calle Francisco De Cicco entre Larrea y Maipú de nuestr | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/121/` | Ordenanza 121/2026: Modifíquese el Artículo 2º de la Ordenanza Nº 096/2007 y sus modificatorias, el que quedará redactado de la siguiente manera: | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/123/` | Ordenanza 123/2026: Autorícese a la empresa M.S.F Constructora Vial & Civil S.R.L. al uso del espacio público subterráneo en calle Azcuénaga entre Alsina y Aven | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/127/` | Ordenanza 127/2026: Convalídese en todos sus términos los Decretos N° 2003/26; N° 2068/26; N° 2072/26, N° 2075/26 y N° 2089/26 librados por el Departamento Ejec | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/128/` | Ordenanza 128/2026: Autorícese al Departamento Ejecutivo a transferir la titularidad del inmueble identificado catastralmente como CIRC II- SECC B- CH 138- MZA | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/129/` | Ordenanza 129/2026: Autorícese al Sr. José Luis Eduardo Banchero, D.N.I N° 27.329.140, a la utilización del espacio público subterráneo para la colocación de un | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/131/` | Ordenanza 131/2026: Autorícese a la empresa Mega Energías S.A al uso del espacio público subterráneo en calle Malvinas Argentinas, Del Ceibo, Dr. Pirovano entre | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/132/` | Ordenanza 132/2026: Autorícese a Morena Rocío Quiñones, D.N. N° 74.296.761, al cierre del tránsito vehicular de calle Ecuador entre Rojas y Uruguay de nuestra c | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/152/` | Ordenanza 152/2026: Otórguese al Departamento Ejecutivo una prórroga de sesenta (60) días, para la presentación del Presupuesto General de Gastos para el Ejerci | text as published; recorded from 2026-11-08 |
| `ordenanza/2017/008/` | Ordenanza 008/2017 | text as published; recorded from 2018-09-06 |
| `ordenanza/2024/021/` | Ordenanza 021/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/022/` | Ordenanza 022/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/034/` | Ordenanza 034/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/126/` | Ordenanza 126/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2016/205/` | Ordenanza 205/2016 | text as published; recorded from 2017-01-01 |
| `ordenanza/2016/206/` | Ordenanza 206/2016 | text as published; recorded from 2017-01-01 |
| `ordenanza/2017/006/` | Ordenanza 006/2017 | text as published; recorded from 2018-09-06 |
| `ordenanza/2017/008-sibom-1137867/` | Ordenanza 008/2017 (registro SIBOM 1137867) | text as published; recorded from 2018-09-06 |
| `ordenanza/2024/099-sibom-2191271/` | Ordenanza 099/2024 (registro SIBOM 2191271) | text as published; recorded from 2024-09-01 |
| `ordenanza/2024/169/` | Ordenanza 169/2024 | text as published; recorded from 2025-01-01 |
| `ordenanza/2025/003-sibom-2183992/` | Ordenanza 003/2025 | text as published; recorded from 2025-03-09 |
| `ordenanza/2025/004/` | Ordenanza 004/2025 | text as published; recorded from 2025-03-09 |
| `ordenanza/2024/170/` | Ordenanza 170/2024 | text as published; recorded from 2025-03-09 |
| `ordenanza/2025/sibom-2183990/` | Ordenanza 171/024 | text as published; recorded from 2025-03-09 |
| `ordenanza/2024/001/` | Ordenanza 001/2024 | text as published; recorded from 2025-03-20 |
| `ordenanza/2024/002/` | Ordenanza 002/2024 | text as published; recorded from 2025-03-20 |
| `ordenanza/2024/009/` | Ordenanza 009/2024 | text as published; recorded from 2025-03-20 |
| `ordenanza/2024/010/` | Ordenanza 010/2024 | text as published; recorded from 2025-03-20 |
| `ordenanza/2024/011/` | Ordenanza 011/2024 | text as published; recorded from 2025-03-20 |
| `ordenanza/2024/012/` | Ordenanza 012/2024 | text as published; recorded from 2025-03-20 |
| `ordenanza/2024/018/` | Ordenanza 018/2024 | text as published; recorded from 2025-03-20 |
| `ordenanza/2024/158/` | Ordenanza 158/2024 | text as published; recorded from 2025-03-20 |
| `ordenanza/2024/160/` | Ordenanza 160/2024 | text as published; recorded from 2025-03-20 |
| `ordenanza/2024/004/` | Ordenanza 004/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/005/` | Ordenanza 005/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/006/` | Ordenanza 006/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/013/` | Ordenanza 013/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/014/` | Ordenanza 014/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/015/` | Ordenanza 015/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/016/` | Ordenanza 016/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/017/` | Ordenanza 017/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/019/` | Ordenanza 019/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/025/` | Ordenanza 025/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/027/` | Ordenanza 027/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/029/` | Ordenanza 029/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/031/` | Ordenanza 031/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/032/` | Ordenanza 032/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/102/` | Ordenanza 102/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/103/` | Ordenanza 103/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/104/` | Ordenanza 104/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/106/` | Ordenanza 106/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/107/` | Ordenanza 107/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/108/` | Ordenanza 108/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/109/` | Ordenanza 109/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/110/` | Ordenanza 110/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/112/` | Ordenanza 112/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/117/` | Ordenanza 117/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/118/` | Ordenanza 118/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/120/` | Ordenanza 120/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/121/` | Ordenanza 121/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/122/` | Ordenanza 122/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/124/` | Ordenanza 124/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/125/` | Ordenanza 125/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/127/` | Ordenanza 127/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/132/` | Ordenanza 132/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/135/` | Ordenanza 135/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/137/` | Ordenanza 137/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/138/` | Ordenanza 138/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/140/` | Ordenanza 140/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/142/` | Ordenanza 142/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/143/` | Ordenanza 143/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/144/` | Ordenanza 144/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/146/` | Ordenanza 146/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/147/` | Ordenanza 147/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/148/` | Ordenanza 148/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/149/` | Ordenanza 149/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/150/` | Ordenanza 150/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/151/` | Ordenanza 151/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/152/` | Ordenanza 152/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/155/` | Ordenanza 155/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/164/` | Ordenanza 164/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/165/` | Ordenanza 165/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/167/` | Ordenanza 167/2024 | text as published; recorded from 2025-03-23 |
| `ordenanza/2024/036/` | Ordenanza 036/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/040/` | Ordenanza 040/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/043/` | Ordenanza 043/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/061/` | Ordenanza 061/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/063/` | Ordenanza 063/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/064/` | Ordenanza 064/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/066/` | Ordenanza 066/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/067/` | Ordenanza 067/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/068/` | Ordenanza 068/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/069/` | Ordenanza 069/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/070/` | Ordenanza 070/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/071/` | Ordenanza 071/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/072/` | Ordenanza 072/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/073/` | Ordenanza 073/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/075/` | Ordenanza 075/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/077/` | Ordenanza 077/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/080/` | Ordenanza 080/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/081/` | Ordenanza 081/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/084/` | Ordenanza 084/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/089/` | Ordenanza 089/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/091/` | Ordenanza 091/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/093/` | Ordenanza 093/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/094/` | Ordenanza 094/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/096/` | Ordenanza 096/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/101/` | Ordenanza 101/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/153/` | Ordenanza 153/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/154/` | Ordenanza 154/2024 | text as published; recorded from 2025-03-26 |
| `ordenanza/2024/037/` | Ordenanza 037/2024 | text as published; recorded from 2025-03-30 |
| `ordenanza/2024/039/` | Ordenanza 039/2024 | text as published; recorded from 2025-03-30 |
| `ordenanza/2024/041/` | Ordenanza 041/2024 | text as published; recorded from 2025-03-30 |
| `ordenanza/2024/043-sibom-2189778/` | Ordenanza 043/2024 (registro SIBOM 2189778) | text as published; recorded from 2025-03-30 |
| `ordenanza/2024/044/` | Ordenanza 044/2024 | text as published; recorded from 2025-03-30 |
| `ordenanza/2024/045/` | Ordenanza 045/2024 | text as published; recorded from 2025-03-30 |
| `ordenanza/2024/046/` | Ordenanza 046/2024 | text as published; recorded from 2025-03-30 |
| `ordenanza/2024/047/` | Ordenanza 047/2024 | text as published; recorded from 2025-03-30 |
| `ordenanza/2024/048/` | Ordenanza 048/2024 | text as published; recorded from 2025-03-30 |
| `ordenanza/2024/049/` | Ordenanza 049/2024 | text as published; recorded from 2025-03-30 |
| `ordenanza/2024/051/` | Ordenanza 051/2024 | text as published; recorded from 2025-03-30 |
| `ordenanza/2024/052/` | Ordenanza 052/2024 | text as published; recorded from 2025-03-30 |
| `ordenanza/2024/053/` | Ordenanza 053/2024 | text as published; recorded from 2025-03-30 |
| `ordenanza/2024/054/` | Ordenanza 054/2024 | text as published; recorded from 2025-03-30 |
| `ordenanza/2024/055/` | Ordenanza 055/2024 | text as published; recorded from 2025-03-30 |
| `ordenanza/2024/056/` | Ordenanza 056/2024 | text as published; recorded from 2025-03-30 |
| `ordenanza/2024/057/` | Ordenanza 057/2024 | text as published; recorded from 2025-03-30 |
| `ordenanza/2024/058/` | Ordenanza 058/2024 | text as published; recorded from 2025-03-30 |
| `ordenanza/2024/060/` | Ordenanza 060/2024 | text as published; recorded from 2025-03-30 |
| `ordenanza/2025/006/` | Ordenanza 006/2025 | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/007-sibom-2192147/` | Ordenanza 007/2025 | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/008-sibom-2192087/` | Ordenanza 008/2025 | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/009/` | Ordenanza 009/2025 | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/013/` | Ordenanza 013/2025 | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/015/` | Ordenanza 015/2025 | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/017/` | Ordenanza 017/2025 | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/019/` | Ordenanza 019/2025 | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/020-sibom-2195778/` | Ordenanza 020/2025 | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/023-sibom-2195784/` | Ordenanza 023/2025 | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/024-sibom-2195790/` | Ordenanza 024/2025 | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/026-sibom-2195689/` | Ordenanza 026/2025 | text as published; recorded from 2025-04-10 |
| `ordenanza/2025/020-sibom-2211895/` | Ordenanza 020/2025 (registro SIBOM 2211895) | text as published; recorded from 2025-05-16 |
| `ordenanza/2025/028-sibom-2211917/` | Ordenanza 028/2025 | text as published; recorded from 2025-05-16 |
| `ordenanza/2025/029/` | Ordenanza 029/2025 | text as published; recorded from 2025-05-16 |
| `ordenanza/2025/030-sibom-2213457/` | Ordenanza 030/2025 | text as published; recorded from 2025-05-16 |
| `ordenanza/2025/033-sibom-2213463/` | Ordenanza 033/2025 | text as published; recorded from 2025-05-16 |
| `ordenanza/2025/034/` | Ordenanza 034/2025 | text as published; recorded from 2025-05-16 |
| `ordenanza/2025/035-sibom-2213467/` | Ordenanza 035/2025 | text as published; recorded from 2025-05-16 |
| `ordenanza/2025/037/` | Ordenanza 037/2025 | text as published; recorded from 2025-05-16 |
| `ordenanza/2025/038-sibom-2213480/` | Ordenanza 038/2025 | text as published; recorded from 2025-05-16 |
| `ordenanza/2025/039/` | Ordenanza 039/2025 | text as published; recorded from 2025-05-16 |
| `ordenanza/2025/040/` | Ordenanza 040/2025 | text as published; recorded from 2025-05-16 |
| `ordenanza/2025/042-sibom-2213487/` | Ordenanza 042/2025 | text as published; recorded from 2025-05-16 |
| `ordenanza/2025/044/` | Ordenanza 044/2025 | text as published; recorded from 2025-06-12 |
| `ordenanza/2025/045/` | Ordenanza 045/2025 | text as published; recorded from 2025-06-12 |
| `ordenanza/2025/046/` | Ordenanza 046/2025 | text as published; recorded from 2025-06-12 |
| `ordenanza/2025/047/` | Ordenanza 047/2025 | text as published; recorded from 2025-06-12 |
| `ordenanza/2025/050-sibom-2229154/` | Ordenanza 050/2025 | text as published; recorded from 2025-06-12 |
| `ordenanza/2025/051/` | Ordenanza 051/2025 | text as published; recorded from 2025-06-12 |
| `ordenanza/2025/053/` | Ordenanza 053/2025 | text as published; recorded from 2025-06-12 |
| `ordenanza/2025/054/` | Ordenanza 054/2025 | text as published; recorded from 2025-06-12 |
| `ordenanza/2025/055/` | Ordenanza 055/2025 | text as published; recorded from 2025-06-12 |
| `ordenanza/2025/056/` | Ordenanza 056/2025 | text as published; recorded from 2025-06-12 |
| `ordenanza/2025/057/` | Ordenanza 057/2025 | text as published; recorded from 2025-06-12 |
| `ordenanza/2025/058/` | Ordenanza 058/2025 | text as published; recorded from 2025-06-12 |
| `ordenanza/2025/059-sibom-2229227/` | Ordenanza 059/2025 | text as published; recorded from 2025-06-12 |
| `ordenanza/2025/060/` | Ordenanza 060/2025 | text as published; recorded from 2025-06-12 |
| `ordenanza/2025/061/` | Ordenanza 061/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/062-sibom-2260717/` | Ordenanza 062/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/065-sibom-2260730/` | Ordenanza 065/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/068/` | Ordenanza 068/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/070/` | Ordenanza 070/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/071/` | Ordenanza 071/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/074-sibom-2260789/` | Ordenanza 074/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/076-sibom-2260792/` | Ordenanza 076/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/077/` | Ordenanza 077/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/078-sibom-2260794/` | Ordenanza 078/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/079-sibom-2260795/` | Ordenanza 079/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/080/` | Ordenanza 080/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/081/` | Ordenanza 081/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/082-sibom-2260831/` | Ordenanza 082/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/083-sibom-2260836/` | Ordenanza 083/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/084/` | Ordenanza 084/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/085-sibom-2260846/` | Ordenanza 085/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/086-sibom-2260806/` | Ordenanza 086/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/087-sibom-2260856/` | Ordenanza 087/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/088-sibom-2260859/` | Ordenanza 088/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/089/` | Ordenanza 089/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/090-sibom-2260904/` | Ordenanza 090/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/092/` | Ordenanza 092/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/095-sibom-2260931/` | Ordenanza 095/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/096/` | Ordenanza 096/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/097-sibom-2260941/` | Ordenanza 097/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/098-sibom-2260944/` | Ordenanza 098/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/099-sibom-2260948/` | Ordenanza 099/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/100-sibom-2260950/` | Ordenanza 100/2025 | text as published; recorded from 2025-08-16 |
| `ordenanza/2025/103/` | Ordenanza 103/2025 | text as published; recorded from 2025-08-29 |
| `ordenanza/2025/104/` | Ordenanza 104/2025 | text as published; recorded from 2025-08-29 |
| `ordenanza/2025/105-sibom-2267466/` | Ordenanza 105/2025 | text as published; recorded from 2025-08-29 |
| `ordenanza/2025/107/` | Ordenanza 107/2025 | text as published; recorded from 2025-08-29 |
| `ordenanza/2025/108/` | Ordenanza 108/2025 | text as published; recorded from 2025-08-29 |
| `ordenanza/2025/110/` | Ordenanza 110/2025 | text as published; recorded from 2025-08-29 |
| `ordenanza/2025/111-sibom-2267477/` | Ordenanza 111/2025 | text as published; recorded from 2025-08-29 |
| `ordenanza/2025/112/` | Ordenanza 112/2025 | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/113-sibom-2285100/` | Ordenanza 113/2025 | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/114-sibom-2285102/` | Ordenanza 114/2025 | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/115-sibom-2285104/` | Ordenanza 115/2025 | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/116-sibom-2285106/` | Ordenanza 116/2025 | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/117/` | Ordenanza 117/2025 | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/119-sibom-2285110/` | Ordenanza 119/2025 | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/120/` | Ordenanza 120/2025 | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/121/` | Ordenanza 121/2025 | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/123-sibom-2285122/` | Ordenanza 123/2025 | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/124/` | Ordenanza 124/2025 | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/127/` | Ordenanza 127/2025 | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/129-sibom-2285131/` | Ordenanza 129/2025 | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/130-sibom-2285134/` | Ordenanza 130/2025 | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/131-sibom-2285136/` | Ordenanza 131/2025 | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/132/` | Ordenanza 132/2025 | text as published; recorded from 2025-10-02 |
| `ordenanza/2025/133-sibom-2296513/` | Ordenanza 133/2025 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/134-sibom-2296521/` | Ordenanza 134/2025 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/136-sibom-2296528/` | Ordenanza 136/2025 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/137/` | Ordenanza 137/2025 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/138/` | Ordenanza 138/2025 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/139-sibom-2296554/` | Ordenanza 139/2025 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/140/` | Ordenanza 140/2025 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/141-sibom-2296561/` | Ordenanza 141/2025 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/143/` | Ordenanza 143/2025 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/144/` | Ordenanza 144/2025 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/145-sibom-2296574/` | Ordenanza 145/2025 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/146/` | Ordenanza 146/2025 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/147/` | Ordenanza 147/2025 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/148/` | Ordenanza 148/2025 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/149/` | Ordenanza 149/2025 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/151/` | Ordenanza 151/2025 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/152/` | Ordenanza 152/2025 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/153/` | Ordenanza 153/2025 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/154/` | Ordenanza 154/2025 | text as published; recorded from 2025-11-02 |
| `ordenanza/2025/177/` | Ordenanza 177/2025 | text as published; recorded from 2026-01-01 |
| `ordenanza/2025/155/` | Ordenanza 155/2025 | text as published; recorded from 2026-01-08 |
| `ordenanza/2025/156-sibom-2330690/` | Ordenanza 156/2025 | text as published; recorded from 2026-01-08 |
| `ordenanza/2025/157-sibom-2330692/` | Ordenanza 157/2025 | text as published; recorded from 2026-01-08 |
| `ordenanza/2025/158/` | Ordenanza 158/2025 | text as published; recorded from 2026-01-08 |
| `ordenanza/2025/159-sibom-2330699/` | Ordenanza 159/2025 | text as published; recorded from 2026-01-08 |
| `ordenanza/2025/161-sibom-2330709/` | Ordenanza 161/2025 | text as published; recorded from 2026-01-08 |
| `ordenanza/2025/162-sibom-2330711/` | Ordenanza 162/2025 | text as published; recorded from 2026-01-08 |
| `ordenanza/2025/163-sibom-2330714/` | Ordenanza 163/2025 | text as published; recorded from 2026-01-08 |
| `ordenanza/2025/165/` | Ordenanza 165/2025 | text as published; recorded from 2026-01-08 |
| `ordenanza/2025/166-sibom-2330721/` | Ordenanza 166/2025 | text as published; recorded from 2026-01-08 |
| `ordenanza/2025/167/` | Ordenanza 167/2025 | text as published; recorded from 2026-01-08 |
| `ordenanza/2025/168-sibom-2330725/` | Ordenanza 168/2025 | text as published; recorded from 2026-01-08 |
| `ordenanza/2025/169/` | Ordenanza 169/2025 | text as published; recorded from 2026-01-08 |
| `ordenanza/2025/171/` | Ordenanza 171/2025 | text as published; recorded from 2026-01-08 |
| `ordenanza/2025/172-sibom-2330734/` | Ordenanza 172/2025 | text as published; recorded from 2026-01-08 |
| `ordenanza/2025/173/` | Ordenanza 173/2025 | text as published; recorded from 2026-01-08 |
| `ordenanza/2026/004/` | Ordenanza 004/2026 | text as published; recorded from 2026-01-14 |
| `ordenanza/2026/002/` | Ordenanza 002/2026 | text as published; recorded from 2026-01-25 |
| `ordenanza/2026/003/` | Ordenanza 003/2026 | text as published; recorded from 2026-01-25 |
| `ordenanza/2026/009/` | Ordenanza 009/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/014/` | Ordenanza 014/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/015/` | Ordenanza 015/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/016/` | Ordenanza 016/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/018/` | Ordenanza 018/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/019/` | Ordenanza 019/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/022/` | Ordenanza 022/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/023/` | Ordenanza 023/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/024/` | Ordenanza 024/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/025/` | Ordenanza 025/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/026/` | Ordenanza 026/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/027/` | Ordenanza 027/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/030/` | Ordenanza 030/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/031/` | Ordenanza 031/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/035/` | Ordenanza 035/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/036/` | Ordenanza 036/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/037/` | Ordenanza 037/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/038/` | Ordenanza 038/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/040/` | Ordenanza 040/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/041/` | Ordenanza 041/2026 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/sibom-2374193/` | Ordenanza 028/226 | text as published; recorded from 2026-04-24 |
| `ordenanza/2026/044/` | Ordenanza 044/2026 | text as published; recorded from 2026-05-31 |
| `ordenanza/2026/046/` | Ordenanza 046/2026 | text as published; recorded from 2026-05-31 |
| `ordenanza/2026/047/` | Ordenanza 047/2026 | text as published; recorded from 2026-05-31 |
| `ordenanza/2026/048/` | Ordenanza 048/2026 | text as published; recorded from 2026-05-31 |
| `ordenanza/2026/050/` | Ordenanza 050/2026 | text as published; recorded from 2026-05-31 |
| `ordenanza/2026/052/` | Ordenanza 052/2026 | text as published; recorded from 2026-05-31 |
| `ordenanza/2026/053/` | Ordenanza 053/2026 | text as published; recorded from 2026-07-26 |
| `ordenanza/2026/055/` | Ordenanza 055/2026 | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/056/` | Ordenanza 056/2026 | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/061/` | Ordenanza 061/2026 | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/064/` | Ordenanza 064/2026 | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/065/` | Ordenanza 065/2026 | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/067/` | Ordenanza 067/2026 | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/070/` | Ordenanza 070/2026 | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/071/` | Ordenanza 071/2026 | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/076/` | Ordenanza 076/2026 | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/078/` | Ordenanza 078/2026 | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/080/` | Ordenanza 080/2026 | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/081/` | Ordenanza 081/2026 | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/083/` | Ordenanza 083/2026 | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/088/` | Ordenanza 088/2026 | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/090/` | Ordenanza 090/2026 | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/091/` | Ordenanza 091/2026 | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/092/` | Ordenanza 092/2026 | text as published; recorded from 2026-08-09 |
| `ordenanza/2026/093/` | Ordenanza 093/2026 | text as published; recorded from 2026-10-08 |
| `ordenanza/2026/096/` | Ordenanza 096/2026 | text as published; recorded from 2026-10-08 |
| `ordenanza/2026/097/` | Ordenanza 097/2026 | text as published; recorded from 2026-10-08 |
| `ordenanza/2026/098/` | Ordenanza 098/2026 | text as published; recorded from 2026-10-08 |
| `ordenanza/2026/100/` | Ordenanza 100/2026 | text as published; recorded from 2026-10-08 |
| `ordenanza/2026/101/` | Ordenanza 101/2026 | text as published; recorded from 2026-10-08 |
| `ordenanza/2026/104/` | Ordenanza 104/2026 | text as published; recorded from 2026-10-08 |
| `ordenanza/2026/105/` | Ordenanza 105/2026 | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/108/` | Ordenanza 108/2026 | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/109/` | Ordenanza 109/2026 | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/110/` | Ordenanza 110/2026 | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/112/` | Ordenanza 112/2026 | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/114/` | Ordenanza 114/2026 | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/115/` | Ordenanza 115/2026 | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/120/` | Ordenanza 120/2026 | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/122/` | Ordenanza 122/2026 | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/124/` | Ordenanza 124/2026 | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/125/` | Ordenanza 125/2026 | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/126/` | Ordenanza 126/2026 | text as published; recorded from 2026-10-09 |
| `ordenanza/2026/130/` | Ordenanza 130/2026 | text as published; recorded from 2026-10-09 |

## Source

Sistema de Boletines Oficiales Municipales (SIBOM), Subsecretaría Legal y Técnica, Secretaría General, Provincia de Buenos Aires: Boletín Oficial Municipal de Salto, <https://sibom.slyt.gba.gob.ar/cities/110>. SIBOM is the platform on which each municipality of the Province of Buenos Aires makes its Boletín Oficial Municipal (Ley 14.491). For each bulletin it lists the ordinances it published; each ordinance has its own page with the text as published (HTML). The site states no terms restricting reuse.

## Dates

- Each commit is dated at **noon, America/Argentina/Buenos_Aires, on the day the ordinance took effect**: the day its own vigencia clause names, or otherwise the ninth day after its publication in the Boletín Oficial Municipal de Salto (Código Civil y Comercial de la Nación, arts. 5 and 6).
- Each ordinance is its text as published. Later ordinances that amend it are separate folders; their changes are not merged into the earlier text.
- The catalogue includes one record dated 8 November 2026 (`ordenanza/2026/152/`). Its text is not yet in force on the checked date, 5 November 2026; it is not part of that day's main text. Append publication does not grow the future branch.

## Files

`<ordinance>/art-005.md` is Artículo 5; `encabezado.md` holds the number, the place and date, the expediente line and anything printed before Artículo 1. Signatures and annexes stay in the file of the article they follow. One paragraph per line.

## How it is checked

- Every version of every ordinance is read back from git on the day it took effect and on the day before (`tools/check_repo.py`); both must match `corpus.json`.
- The letters and digits of every version equal those of the source page it was read from (read again with an independent HTML reader), so no word is lost or added.
- Health checks: no merge commits, commit dates never go backwards, nothing dated in the future, and every commit's trailers parse.

## Limits

This is not an official publication. The binding text is the one published in the Boletín Oficial Municipal de Salto. Only the ordinances listed above are included, and amendments are not consolidated into the texts they amend.

## Listing coverage

The official ordinance listing checked on 5 November 2026 contains 491 records, represented here by 490 source-record folders. One identical republication of Ordenanza 166/2024, <https://sibom.slyt.gba.gob.ar/bulletins/12391/contents/2188009>, is represented by `ordenanza/2025/166/`; that historical folder name is retained. No listed record is excluded for missing article text.
