# Simulação de colisão de objetos com Pygame

## Introdução

Este projeto foi desenvolvido utilizando Python e a biblioteca Pygame, com o objetivo de simular dois objetos se movimentando na tela de forma.

## Inicialização do Pygame e criação da janela

O programa começa importando as bibliotecas necessárias e inicializando o Pygame. Em seguida são definidos a largura e altura da janela, que é criada com `pygame.display.set_mode`.

Também são definidos alguns elementos básicos como a cor de fundo, o tamanho da fonte e o relógio (`clock`) utilizado para controlar a taxa de atualização do programa.

## Funções auxiliares

O código possui algumas funções para evitar repetição.

A função `cor_aleatoria()` retorna uma cor RGB aleatória. Essa função é utilizada sempre que ocorre uma colisão.

A função `velocidade_inicial()` gera valores aleatórios para a velocidade nos eixos X e Y. Um laço garante que os dois valores não sejam zero ao mesmo tempo, evitando que o objeto fique parado.

A função `mover()` é responsável por atualizar a posição do objeto e verificar colisões com as bordas da janela. Quando uma colisão ocorre, uma nova direção aleatória é gerada e a cor do objeto é alterada.

## Criação dos objetos

Dois textos são criados utilizando `fonte.render`, cada um com uma cor inicial aleatória.

Em seguida são criados dois objetos `Rect` utilizando `get_rect`, que são usados pelo Pygame para controlar posição e detectar colisões.

Cada objeto também recebe uma velocidade inicial gerada pela função `velocidade_inicial()`.

## Loop principal

O programa roda dentro de um loop principal controlado pela variável `rodando`.

Nesse loop o programa:

processa os eventos do Pygame
limpa a tela
atualiza a posição dos objetos
verifica colisões
desenha os objetos na tela
atualiza a janela

Esse ciclo se repete continuamente enquanto a janela estiver aberta.

## Colisão entre os objetos

A colisão entre os dois objetos é detectada utilizando o método `colliderect()`.

Quando ocorre uma colisão, os objetos são levemente reposicionados para evitar sobreposição. Depois disso, novas velocidades aleatórias são atribuídas a ambos e suas cores são alteradas.

## Atualização da tela

Após atualizar as posições e tratar as colisões, os objetos são desenhados na tela utilizando `blit`. O método `pygame.display.flip()` atualiza a janela e `clock.tick()` controla a velocidade de execução do loop.
