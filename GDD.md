## Visão Geral
Jogo de sobrevivência onde o player está em um pesadelo. Seus brinquedos ganham vida e começam a perseguí-lo.

## Personagens

### Player
<img width="280" height="292" alt="image" src="https://github.com/user-attachments/assets/87518ba2-dba6-4e25-8cc5-e4c5c17ec64f" />

Personagem chibi que pode se movimentar, atirar e saltar
O player tem 100 de vida
Cada tiro aplica 25 de dano
Tem 100 de raio de ataque
O player tem uma velocidade de ataque de 2 (2 tiros por segundo)
Tem velocidade de movimento de 1x
O player pode pegar powerups para melhorar suas estatísticas, recuperar vida

### ZomBear
<img width="247" height="285" alt="image" src="https://github.com/user-attachments/assets/7ff20820-0590-45f7-923b-d66492fca516" />

Urso de pelúcia que pode se movimentar e explodir ao chegar perto do player
Tem 100 de vida
Aplica 25 de dano em área
Tem 20 de raio de ataque
Tem velocidade de movimento de 1.5x
Spawna a cada (10 a 3 segundos com base no nível)

### ZomBunny
<img width="269" height="294" alt="image" src="https://github.com/user-attachments/assets/8a22ebd9-4b35-405a-86d4-ed81dcdb907b" />

Coelho de pelúcia que pode se movimentar e atacar o player
Tem 100 de vida
Tem 10 de dano
Tem 5 de raio de ataque
Tem uma velocidade de ataque de 0.5 (1 ataque a cada 2 segundos)
Tem velocidade de movimento de 1x
Ao morrer pode droppar powerups aleatoriamente (chance de 15%, aumentado para 50% após 8 morrerem sem droppar nada e 100% após 10)
Spawna a cada (15 a 8 segundos com base no nível)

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