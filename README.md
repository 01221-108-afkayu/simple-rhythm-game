# simple-rhythm-game
A simple 1–4 key rhythm game built with Pygame.
import pygame
import random

pygame.init()

SCREEN_WIDTH = 600
SCREEN_HEIGHT = 800
screen = pygame.display.set_mode((SCREEN_WIDTH, SCREEN_HEIGHT))
pygame.display.set_caption("シンプル音ゲー")

clock = pygame.time.Clock()
running = True

lanes = [150, 250, 350, 450]
lane_width = 100
lane_height = SCREEN_HEIGHT
key_map = {pygame.K_d: 0, pygame.K_f: 1, pygame.K_j: 2, pygame.K_k: 3}

notes = []
score = 0
spawn_timer = 0
spawn_interval = 500

font = pygame.font.Font(None, 48)
small_font = pygame.font.Font(None, 36)

start_ticks = pygame.time.get_ticks()

while running:
    dt = clock.tick(60)
    now = pygame.time.get_ticks() - start_ticks

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
        if event.type == pygame.KEYDOWN:
            if event.key in key_map:
                lane = key_map[event.key]
                hit = False

                for note in notes[:]:
                    note_center = note["y"] + note["height"] // 2
                    judge_y = SCREEN_HEIGHT - 120

                    if abs(note_center - judge_y) < 70 and note["lane"] == lane:
                        notes.remove(note)
                        score += 100
                        hit = True
                        break

    spawn_timer += dt
    if spawn_timer >= spawn_interval:
        spawn_timer = 0
        lane = random.randrange(4)
        notes.append({
            "lane": lane,
            "y": -40,
            "width": lane_width - 10,
            "height": 40,
            "speed": 400
        })

    for note in notes[:]:
        note["y"] += note["speed"] * dt / 1000
        if note["y"] > SCREEN_HEIGHT:
            notes.remove(note)

    screen.fill((20, 20, 30))

    for i, lane_x in enumerate(lanes):
        pygame.draw.rect(
            screen,
            (35, 35, 50),
            (lane_x - lane_width // 2, 0, lane_width, lane_height)
        )
        pygame.draw.line(
            screen,
            (80, 80, 100),
            (lane_x - lane_width // 2, 0),
            (lane_x - lane_width // 2, lane_height),
            2
        )

    judge_y = SCREEN_HEIGHT - 120
    pygame.draw.rect(screen, (255, 255, 255), (100, judge_y, 400, 4))

    for note in notes:
        lane_x = lanes[note["lane"]]
        pygame.draw.rect(
            screen,
            (0, 200, 255),
            (lane_x - note["width"] // 2, note["y"],
             note["width"], note["height"]),
            border_radius=8
        )

    score_text = font.render(f"Score: {score}", True, (255, 255, 255))
    screen.blit(score_text, (20, 20))

    key_text = small_font.render("D  F  J  K", True, (255, 255, 255))
    key_rect = key_text.get_rect(center=(SCREEN_WIDTH // 2, SCREEN_HEIGHT - 50))
    screen.blit(key_text, key_rect)

    pygame.display.flip()

pygame.quit()
