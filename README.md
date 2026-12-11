# estudos-python
vida_jogador = 100
vida_mostro = 100
cura = 5

import random

print("=== BATALHA RPG ===")
print("1 - atacar")
print("2 - curar")

while vida_jogador > 0 and vida_mostro > 0:
    escolha = int(input("escolha sua ação:"))

    if escolha == 1:
        dano = random.randint(10, 25)
        print("dano do ataque", dano)
        vida_mostro = vida_mostro - dano
        dano_mostro = random.randint(10,25)
        print("dano do mostro", dano_mostro)
        vida_jogador = vida_jogador - dano_mostro
        
    elif escolha == 2:
        print("tomando cura")
        vida_jogador = vida_jogador + 10
        cura = cura - 1
        dano_mostro = random.randint(10,25)
        print("dano do mostro", dano_mostro)
        vida_jogador = vida_jogador - dano_mostro
