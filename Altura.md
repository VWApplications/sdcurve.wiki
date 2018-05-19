## Endpoints para curva de crescimento (Altura)

### /api/growth-curve/height/male-years/

![cim3-20](https://user-images.githubusercontent.com/14116020/40089804-34a2684a-5884-11e8-8ee1-94827a7159f9.png)

Fonte: (BERTAPELLI FABIO. 2016)

```
Entradas: N/A

Saídas:
  - title: Título da curva.
  - ages: Idades do eixo X da curva
  - percentis_3: Curva de 3%
  - percentis_10: Curva de 10%
  - percentis_25: Curva de 25%
  - percentis_50: Curva de 50%
  - percentis_75: Curva de 75%
  - percentis_90: Curva de 90%
  - percentis_97: Curva de 97%
  - graphic: Reordenação dos dados para plotagem.
```

### /api/growth-curve/height/male-months/

![cim0-36](https://user-images.githubusercontent.com/14116020/40089803-347c58a8-5884-11e8-85b9-d3d1d1407952.png)

Fonte: (BERTAPELLI FABIO. 2016)

```
Entradas: N/A

Saídas:
  - title: Título da curva.
  - ages: Idades do eixo X da curva
  - percentis_3: Curva de 3%
  - percentis_10: Curva de 10%
  - percentis_25: Curva de 25%
  - percentis_50: Curva de 50%
  - percentis_75: Curva de 75%
  - percentis_90: Curva de 90%
  - percentis_97: Curva de 97%
```

### /api/growth-curve/height/female-years/

![cif3-20](https://user-images.githubusercontent.com/14116020/40089802-345a30c0-5884-11e8-868f-01c094640f99.png)

Fonte: (BERTAPELLI FABIO. 2016)

```
Entradas: N/A

Saídas:
  - title: Título da curva.
  - ages: Idades do eixo X da curva
  - percentis_3: Curva de 3%
  - percentis_10: Curva de 10%
  - percentis_25: Curva de 25%
  - percentis_50: Curva de 50%
  - percentis_75: Curva de 75%
  - percentis_90: Curva de 90%
  - percentis_97: Curva de 97%
  - graphic: Reordenação dos dados para plotagem.
```

### /api/growth-curve/height/female-months/

![cif0-36](https://user-images.githubusercontent.com/14116020/40089801-342b6628-5884-11e8-9861-87fc667f4d6e.png)

Fonte: (BERTAPELLI FABIO. 2016)

```
Entradas: N/A

Saídas:
  - title: Título da curva.
  - ages: Idades do eixo X da curva
  - percentis_3: Curva de 3%
  - percentis_10: Curva de 10%
  - percentis_25: Curva de 25%
  - percentis_50: Curva de 50%
  - percentis_75: Curva de 75%
  - percentis_90: Curva de 90%
  - percentis_97: Curva de 97%
  - graphic: Reordenação dos dados para plotagem.
```

### /api/growth-curve/height/result/

```
Entradas:
  - height (cm): Altura da criança
  - age: Idade da criança.
  - gender: 'M' (Masculino) ou 'F' (Feminino).
  - interval: 'months' (0 a 36 meses) ou 'years' (3 a 18 anos).

Saídas (result):
  -  0: Se a criança está na altura média.
  -  1: Se a criança está acima da altura média.
  - -1: Se a criança está abaixo da altura média.
```