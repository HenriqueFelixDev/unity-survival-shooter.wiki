## Visão Geral
Jogo de sobrevivência onde o player está em um pesadelo. Seus brinquedos ganham vida e começam a perseguí-lo.

## Personagens

### Player
<img width="280" height="292" alt="image" src="https://github.com/user-attachments/assets/87518ba2-dba6-4e25-8cc5-e4c5c17ec64f" />

Personagem chibi que pode se movimentar, atirar e saltar. O player pode pegar powerups para melhorar suas estatísticas.

|       estatística      | valor |
|------------------------|-------|
| vida                   | 100   |
| dano                   | 25    |
| range                  | 100   |
| velocidade de ataque   | 2     |
| velocidade de movimento| 1     |
| nível inicial          | 1     |
| nível máximo           | 10    |

**experiências por nível**
| nível | xp   |
|-------|------|
| 1     | 100  |
| 2     | 200  |
| 3     | 300  |
| 4     | 400  |
| 5     | 500  |
| 6     | 600  |
| 7     | 700  |
| 8     | 800  |
| 9     | 900  |
| 10    | 1000 |


| nível |  1   |  2   |  3   |  4   |  5   |  6   |  7   |  8   |  9   |  10  |
| xp    |  100 |  200 |  300 |  400 |  500 |  600 |  700 |  800 |  900 | 1000 |

<table>
<tr>
<th></th>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</table>

### ZomBear
<img width="247" height="285" alt="image" src="https://github.com/user-attachments/assets/7ff20820-0590-45f7-923b-d66492fca516" />

Urso de pelúcia que pode se movimentar e explodir ao chegar perto do player

|         estatística        | valor |
|----------------------------|-------|
| vida                       | 100   |
| dano (em área)             | 25    |
| range                      | 20    |
| velocidade de ataque       | 0.1   |
| velocidade de movimento    | 1.5   |
| experiência (xp) concedida | 15    |

Spawna a cada (10 a 3 segundos com base no nível do player) a partir do nível 2

### ZomBunny
<img width="269" height="294" alt="image" src="https://github.com/user-attachments/assets/8a22ebd9-4b35-405a-86d4-ed81dcdb907b" />

Coelho de pelúcia que pode se movimentar e atacar o player
Tem 100 de vida
Tem 10 de dano
Tem 5 de raio de ataque
Tem uma velocidade de ataque de 0.5 (1 ataque a cada 2 segundos)
Tem velocidade de movimento de 1x
Ao morrer pode droppar powerups aleatoriamente (chance de 15%, aumentado para 50% após 8 morrerem sem droppar nada e 100% após 10)
Spawna a cada (15 a 8 segundos com base no nível do player) a partir do nível 1

### Hellephant
<img width="350" height="376" alt="image" src="https://github.com/user-attachments/assets/5f172dea-7fdd-412b-9180-c03b6fb0c162" />

Elefante gigante de pelúcia que pode se movimentar e atacar o player soltando bolas de fogo
Tem 500 de vida
Tem 10 de dano
Tem 50 de raio de ataque
Tem uma velocidade de ataque de 3 (3 ataques por segundo)
Tem velocidade de movimento de 0.75x
Ao morrer sempre droppa powerups mas a quantidade varia aleatoriamente (entre 3 e 8)
Spawna a cada (30 a 15 segundos com base no nível)


## Powerups

### Vida
Restaura 10 de vida
**Duração**: uso instantâneo

### Dano
Aumenta o dano de ataque em 20% (acumula até 5 vezes)
Cada acúmulo tem o próprio contador de tempo individual
**Duração**: 10s

### Velocidade de ataque
Aumenta a velocidade de ataque em 0.25 (acumula infinitamente)
Cada acúmulo tem o próprio contador de tempo individual
**Duração**: 10s

### Dash
Avança para frente por 20 unidades, causando dano a todos os inimigos que tocar
**Tempo de recarga**: 5s
**Quantidade**: 3
**Dano**: 50


## Câmera
Câmera isométrica com visão top-down do player. A câmera segue o player sem suavização.