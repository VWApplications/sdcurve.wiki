# Endpoints para curva de crescimento (Peso)

## /api/growth-curve/weight/male-years/

![pim3-20](https://user-images.githubusercontent.com/14116020/40089901-b8b23d68-5884-11e8-900d-375c4e8f5d89.png)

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

## /api/growth-curve/weight/male-months/

![pim0-36](https://user-images.githubusercontent.com/14116020/40089849-6de9fa96-5884-11e8-96f0-4abf90363086.png)
  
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

## /api/growth-curve/weight/female-years/

![pif3-20](https://user-images.githubusercontent.com/14116020/40089848-6dc9c35c-5884-11e8-8f9a-c6476fdfe283.png)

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

## /api/growth-curve/weight/female-months/

![pif0-36](https://user-images.githubusercontent.com/14116020/40089847-6da5b08e-5884-11e8-8fba-4eefa4dfce25.png)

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

## /api/growth-curve/weight/result/

```
Entradas:
  - weight (kg): Peso da criança
  - age: Idade da criança.
  - gender: 'M' (Masculino) ou 'F' (Feminino).
  - interval: 'months' (0 a 36 meses) ou 'years' (3 a 18 anos).

Saídas (result):
  -  0: Se a criança está no peso médio.
  -  1: Se a criança está acima do peso médio.
  - -1: Se a criança está abaixo do peso médio.
```