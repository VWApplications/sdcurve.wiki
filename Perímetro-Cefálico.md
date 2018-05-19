# Endpoints para curva de crescimento (perímetro cefálico)

## /api/growth-curve/perimeter/male/

![pcim0-24](https://user-images.githubusercontent.com/14116020/40089909-c3dced8c-5884-11e8-99f2-5f2bc44f3b74.png)
 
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

## /api/growth-curve/perimeter/female/

![pcif0-24](https://user-images.githubusercontent.com/14116020/40089908-c3b7901e-5884-11e8-9aec-28be9e4fbd49.png)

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

## /api/growth-curve/perimeter/result/

```
Entradas:
  - perimeter (cm): Perímetro cefálico da criança
  - age: Idade da criança.
  - gender: 'M' (Masculino) ou 'F' (Feminino).

Saídas (result):
  -  0: Se a criança está no perímetro cefálico médio.
  -  1: Se a criança está acima do perímetro cefálico médio.
  - -1: Se a criança está abaixo do perímetro cefálico médio.
```