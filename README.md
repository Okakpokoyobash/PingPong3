# PingPong3
the jumping ball
import pygame
from pygame import *
from time import sleep

pygame.init()
font = pygame.font.SysFont("Arial", 48)
W, H = 800, 500
screen = pygame.display.set_mode((W, H))
clock = pygame.time.Clock()

left = pygame.Rect(20, H // 2 - 50, 15, 100)
right = pygame.Rect(W - 35, H//2 - 50, 15, 100)
ball = pygame.Rect(W//2, H//2, 50,50)
vx, vy = 6,6
speed = 7
points = 0
running = True
while running:
    for e in pygame.event.get():
        if e.type == pygame.QUIT:
            running = False
    
    keys = pygame.key.get_pressed()
    if keys[pygame.K_w]:
        left.y -= speed
    if keys[pygame.K_s]:
        left.y += speed
    if keys[pygame.K_UP]:
        right.y -= speed
    if keys[pygame.K_DOWN]:
        right.y += speed
    left.clamp_ip(screen.get_rect())
    right.clamp_ip(screen.get_rect())

    ball.x += vx
    ball.y += vy

    if ball.top <= 0 or ball.bottom >= H:
        vy = -vy
    
    if ball.colliderect(left) and vx < 0:
        vx = -vx
        points += 1
    if ball.colliderect(right) and vx > 0:
        vx = -vx
        points += 1
    
    if ball.right < 0 or ball.left > W:
        ball.center = (W//2, H//2)
        text = font.render("You loose ball", True, (255))
    screen.fill((0, 0, 0))
    pygame.draw.rect(screen, (255,255, 255), left)
    pygame.draw.rect(screen, (255,255, 255), right)
    pygame.draw.ellipse(screen, (255,255, 255), ball)
    pygame.display.flip()
    clock.tick(60)
pygame.quit()
