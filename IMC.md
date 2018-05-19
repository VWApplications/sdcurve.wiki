# Endpoints para curva de crescimento (IMC)

## /api/growth-curve/imc/male/

![imcm2-18](https://user-images.githubusercontent.com/14116020/40089923-d9523212-5884-11e8-8b6c-ffaf91a37995.png)

Fonte: (BERTAPELLI FABIO. 2016)

```
Entradas: N/A

Saídas:
  - title: Título da curva.
  - ages: Idades do eixo X da curva
  - percentis_3: Curva de 5%
  - percentis_10: Curva de 10%
  - percentis_25: Curva de 25%
  - percentis_50: Curva de 50%
  - percentis_75: Curva de 75%
  - percentis_85: Curva de 85%
  - percentis_90: Curva de 90%
  - percentis_97: Curva de 95%
  - graphic: Reordenação dos dados para plotagem.
```

## /api/growth-curve/imc/female/

![imcf2-18](https://user-images.githubusercontent.com/14116020/40089922-d92cfb64-5884-11e8-8b55-269d29806f0f.png)

Fonte: (BERTAPELLI FABIO. 2016)

```
Entradas: N/A

Saídas:
  - title: Título da curva.
  - ages: Idades do eixo X da curva
  - percentis_3: Curva de 5%
  - percentis_10: Curva de 10%
  - percentis_25: Curva de 25%
  - percentis_50: Curva de 50%
  - percentis_75: Curva de 75%
  - percentis_85: Curva de 85%
  - percentis_90: Curva de 90%
  - percentis_97: Curva de 95%
  - graphic: Reordenação dos dados para plotagem.
```

## /api/growth-curve/imc/result/

```
Entradas:
  - height (m): Altura da criança
  - weight (kg): Peso da criança
  - age: Idade da criança.
  - gender: 'M' (Masculino) ou 'F' (Feminino).

Saídas (result):
  -  0: Se a criança está no IMC médio.
  -  1: Se a criança está acima do IMC médio.
  - -1: Se a criança está abaixo do IMC médio.
```