## Visão Geral
Jogo de sobrevivência onde o player está em um pesadelo. Seus brinquedos ganham vida e começam a perseguí-lo.

## Sumário
1. [Personagens](#Personagens)
   1. [Player](#Player)
   1. [Inimigos](#Inimigos)
      1. [ZomBunny](#ZomBunny)
      1. [ZomBear](#ZomBear)
      1. [Hellephant](#Hellephant)
1. [Powerups](#Powerups)
1. [Câmera](#Câmera)

## Personagens

### Player
Personagem chibi que pode se movimentar, atirar e saltar. O player pode pegar powerups para melhorar suas estatísticas.

<img width="280" height="292" alt="image" src="https://github.com/user-attachments/assets/87518ba2-dba6-4e25-8cc5-e4c5c17ec64f" />

|       Estatística      | Valor |
|------------------------|-------|
| vida                   | 100   |
| dano                   | 25    |
| range                  | 100   |
| velocidade de ataque   | 2     |
| velocidade de movimento| 1     |
| nível inicial          | 1     |
| nível máximo           | 10    |

**Experiências por Nível**
<table>
  <tr>
    <th>Nível</th>
    <td>1</td>
    <td>2</td>
    <td>3</td>
    <td>4</td>
    <td>5</td>
    <td>6</td>
    <td>7</td>
    <td>8</td>
    <td>9</td>
    <td>10</td>
  </tr>
  <tr>
    <th>XP</th>
    <td>100</td>
    <td>200</td>
    <td>300</td>
    <td>400</td>
    <td>500</td>
    <td>600</td>
    <td>700</td>
    <td>800</td>
    <td>900</td>
    <td>1000</td>
  </tr>
</table>

**Movimentação:**

Move-se para frente, para trás, para a esquerda e para a direita, podendo combinar os eixos para se movimentar na diagonal.

**Ataque**:

Dispara na direção em que está olhando.

### Inimigos

#### ZomBunny
Coelho de pelúcia que pode se movimentar e atacar o player. Spawna a cada (10 a 3 segundos com base no nível do player) a partir do nível 1

<img width="269" height="294" alt="image" src="https://github.com/user-attachments/assets/8a22ebd9-4b35-405a-86d4-ed81dcdb907b" />

|           estatística         | valor |
|-------------------------------|-------|
| vida                          | 100   |
| dano                          | 10    |
| velocidade de ataque          | 0.5   |
| range                         | 5     |
| velocidade de movimento       | 1     |
| Nível do player para spawn    | 1     |
| experiência (xp) concedida    | 10    |
| Intervalo mínimo entre spawns | 3     |
| Intervalo máximo entre spawns | 10    |

**Habilidade Passiva**: 

Ao morrer pode droppar powerups aleatoriamente (chance de 15%, aumentado para 50% após 8 morrerem sem droppar nada e 100% após 10)

**Movimentação**:

Persegue o jogador utilizando NavMesh.

**Ataque**:

Dá uma cabeçada no jogador, causando dano.


#### ZomBear
Urso de pelúcia que pode se movimentar e explodir ao chegar perto do player. Spawna a cada (15 a 8 segundos com base no nível do player) a partir do nível 2.

<img width="247" height="285" alt="image" src="https://github.com/user-attachments/assets/7ff20820-0590-45f7-923b-d66492fca516" />

|           estatística         | valor |
|-------------------------------|-------|
| vida                          | 100   |
| dano (em área)                | 25    |
| velocidade de ataque          | 1     |
| range                         | 20    |
| velocidade de movimento       | 1.5   |
| Nível do player para spawn    | 2     |
| experiência (xp) concedida    | 15    |
| Intervalo mínimo entre spawns | 8     |
| Intervalo máximo entre spawns | 15    |

**Habilidade Passiva**: 

Nenhuma

**Movimentação**:

Persegue o jogador utilizando NavMesh.

**Ataque**:

Após 1 segundo com o jogador dentro do alcance, abraça-o e o prende, iniciando um duelo representado por uma barra na interface.

O jogador deve pressionar repetidamente o botão de interação para mover a barra para a direita e se libertar.

A quantidade de movimento que a barra faz para a direita é proporcional ao valor do dano do player (100%) e para esquerda é proporcional ao dano de todos os Zombears que estão abraçando o player (20% do dano de cada Zombear acumulado a até 10 Zombears).

Se a barra chegar totalmente à esquerda (valor 0), todos os Zombears abraçando-o explodem, causando dano ao jogador (dano acumulado de todos).

Se chegar à direita, o jogador se liberta e salta para trás.

Ao se libertar, o jogador escapa de todos os Zombears que tentam prendê-lo.

**Cáculo do duelo**

```
[property] minTime = 3s
[property] maxTime = 6s

maxForce = 100 / minTime
minForce = 100 / maxTime

n = Zombears.Count
force = Mathf.Lerp(maxForce, minForce, Mathf.Clamp01(n / 10))

playerForce = input * 2 * force
zombearsForce = force
r = (playerForce - zombearsForce) * deltaTime
```

#### Hellephant
Elefante gigante de pelúcia que pode se movimentar e atacar o player soltando bolas de fogo. Spawna a cada (30 a 15 segundos com base no nível) a partir do nível 3.

<img width="350" height="376" alt="image" src="https://github.com/user-attachments/assets/5f172dea-7fdd-412b-9180-c03b6fb0c162" />

|           estatística         | valor |
|-------------------------------|-------|
| vida                          | 500   |
| dano (em área)                | 10    |
| velocidade de ataque          | 3     |
| range                         | 50    |
| velocidade de movimento       | 0.75  |
| Nível do player para spawn    | 3     |
| experiência (xp) concedida    | 50    |
| Intervalo mínimo entre spawns | 15    |
| Intervalo máximo entre spawns | 30    |

**Habilidade Passiva**: 

Ao morrer SEMPRE droppa powerups com quantidade variada e aleatoria (entre 3 e 8)

**Movimentação**:

Persegue o jogador utilizando NavMesh.

**Ataque**:

Ao entrar no alcance do ataque, dispara bolas de fogo que seguem em linha reta até colidirem com um objeto ou com o jogador.

Ao atingir o jogador, a bola de fogo causa dano.

## Powerups

Aumentam alguma estatística do usuário ou dão a ele alguma habilidade especial. 

_Obs: Modificadores de estatística aditivos têm precedência sobre modificadores multiplicativos (exemplo: um powerup que adiciona +10 de velocidade de ataque é aplicado antes de um que adiciona 10%)_

### Vida
Restaura 10 de vida

<table>
  <tr>
    <th>Duração</th>
    <td>uso instantâneo</td>
  </tr>
</table>

### Dano
Aumenta o dano de ataque em 20% (acumula até 5 vezes). Cada acúmulo tem o próprio contador de tempo individual

<table>
  <tr>
    <th>Duração</th>
    <td>10s</td>
  </tr>
</table>

### Velocidade de ataque
Aumenta a velocidade de ataque em 0.25 (acumula infinitamente)
Cada acúmulo tem o próprio contador de tempo individual

<table>
  <tr>
    <th>Duração</th>
    <td>10s</td>
  </tr>
</table>

### Dash
Avança para frente por 20 unidades, causando dano a todos os inimigos que tocar

<table>
  <tr>
    <th>Tempo de recarga</th>
    <td>5s</td>
  </tr>
  <tr>
    <th>Quantidade</th>
    <td>3</td>
  </tr>
  <tr>
    <th>Dano</th>
    <td>50</td>
  </tr>
</table>


## Câmera
Câmera isométrica com visão top-down do player. A câmera segue o player sem suavização.