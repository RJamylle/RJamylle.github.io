# RJamylle.github.io

# =========================================================
# FORÇAS EVOLUTIVAS E SORTE GENÉTICA
# Simulação para Feira de Ciências
# Criado por Roberta Jamylle
# =========================================================

import pygame
import random

# =========================================================
# INICIALIZAÇÃO
# =========================================================

pygame.init()
pygame.mixer.init()

# =========================================================
# JANELA
# =========================================================

LARGURA = 1550
ALTURA = 930

TELA = pygame.display.set_mode((LARGURA, ALTURA))

pygame.display.set_caption(
    "Forças Evolutivas e Sorte Genética"
)

clock = pygame.time.Clock()

FPS = 60

# =========================================================
# CORES
# =========================================================

BRANCO = (245, 245, 245)
PRETO = (20, 20, 20)

VERDE = (90, 170, 90)

AZUL = (90, 140, 255)

VERMELHO = (255, 90, 90)

CINZA = (225, 225, 225)

AMARELO = (255, 220, 70)

LARANJA = (255, 140, 60)

# =========================================================
# FONTES
# =========================================================

fonte_titulo = pygame.font.SysFont(
    "Arial",
    42,
    bold=True
)

fonte_sub = pygame.font.SysFont(
    "Arial",
    23
)

fonte_info = pygame.font.SysFont(
    "Arial",
    24,
    bold=True
)

fonte_botao = pygame.font.SysFont(
    "Arial",
    17,
    bold=True
)

fonte_pequena = pygame.font.SysFont(
    "Arial",
    16
)

# =========================================================
# CONFIGURAÇÕES
# =========================================================

POPULACAO_INICIAL = 100

geracao = 0

DERIVA_AUTOMATICA = False

historico_azul = []
historico_vermelho = []

# =========================================================
# EVENTOS
# =========================================================

tempestade_ativa = False
incendio_ativo = False
seca_ativa = False

tempo_tempestade = 0
tempo_incendio = 0
tempo_seca = 0

raios = []
fogo = []

# =========================================================
# SONS
# =========================================================

try:

    som_trovao = pygame.mixer.Sound(
        "trovao.wav"
    )

    som_fogo = pygame.mixer.Sound(
        "fogo.wav"
    )

    som_chuva = pygame.mixer.Sound(
        "chuva.wav"
    )

    print("Sons carregados!")

except Exception as erro:

    print("Erro nos sons:")
    print(erro)

    som_trovao = None
    som_fogo = None
    som_chuva = None

# =========================================================
# CLASSE ANIMAL
# =========================================================

class Animal:

    def __init__(self, gene):

        self.gene = gene

        self.x = random.randint(80, 1020)

        self.y = random.randint(170, 820)

        self.vx = random.uniform(-2, 2)

        self.vy = random.uniform(-2, 2)

        self.raio = 14

    def mover(self):

        self.x += self.vx
        self.y += self.vy

        if self.x < 60 or self.x > 1040:
            self.vx *= -1

        if self.y < 160 or self.y > 840:
            self.vy *= -1

    def desenhar(self):

        if self.gene == "A":
            cor = AZUL
        else:
            cor = VERMELHO

        # Corpo

        pygame.draw.circle(
            TELA,
            cor,
            (int(self.x), int(self.y)),
            self.raio
        )

        # Orelhas

        pygame.draw.circle(
            TELA,
            cor,
            (int(self.x - 7), int(self.y - 12)),
            5
        )

        pygame.draw.circle(
            TELA,
            cor,
            (int(self.x + 7), int(self.y - 12)),
            5
        )

        # Olhos

        pygame.draw.circle(
            TELA,
            PRETO,
            (int(self.x - 4), int(self.y - 2)),
            2
        )

        pygame.draw.circle(
            TELA,
            PRETO,
            (int(self.x + 4), int(self.y - 2)),
            2

        )

# =========================================================
# POPULAÇÃO
# =========================================================

populacao = []

for _ in range(POPULACAO_INICIAL // 2):

    populacao.append(Animal("A"))

for _ in range(POPULACAO_INICIAL // 2):

    populacao.append(Animal("B"))

# =========================================================
# FUNÇÕES EVOLUTIVAS
# =========================================================

def atualizar_graficos():

    total = len(populacao)

    if total == 0:

        historico_azul.append(0)
        historico_vermelho.append(0)

        return

    azul = sum(
        1 for animal in populacao
        if animal.gene == "A"
    )

    vermelho = sum(
        1 for animal in populacao
        if animal.gene == "B"
    )

    historico_azul.append(azul)
    historico_vermelho.append(vermelho)

    if len(historico_azul) > 250:

        historico_azul.pop(0)
        historico_vermelho.pop(0)

def proxima_geracao():

    global populacao
    global geracao

    if len(populacao) == 0:
        return

    nova_pop = []

    for _ in range(POPULACAO_INICIAL):

        pai = random.choice(populacao)

        novo = Animal(pai.gene)

        nova_pop.append(novo)

    populacao = nova_pop

    geracao += 1

    atualizar_graficos()

def gargalo():

    global populacao

    if len(populacao) < 10:
        return

    sobreviventes = max(
        5,
        len(populacao) // 8
    )

    populacao = random.sample(
        populacao,
        sobreviventes
    )

    atualizar_graficos()

def fundador():

    global populacao
    global geracao

    if len(populacao) < 10:
        return

    fundadores = random.sample(
        populacao,
        6
    )

    nova_pop = []

    for _ in range(POPULACAO_INICIAL):

        escolhido = random.choice(
            fundadores
        )

        nova_pop.append(
            Animal(escolhido.gene)
        )

    populacao = nova_pop

    geracao += 1

    atualizar_graficos()

def fluxo():

    global populacao

    for _ in range(15):

        gene = random.choice(
            ["A", "B"]
        )

        populacao.append(
            Animal(gene)
        )

    atualizar_graficos()

def mutacao():

    if len(populacao) == 0:
        return

    individuo = random.choice(populacao)

    if individuo.gene == "A":
        individuo.gene = "B"
    else:
        individuo.gene = "A"

    atualizar_graficos()

# =========================================================
# DERIVA AUTOMÁTICA
# =========================================================

def iniciar_deriva():

    global DERIVA_AUTOMATICA

    DERIVA_AUTOMATICA = True

def parar_deriva():

    global DERIVA_AUTOMATICA

    DERIVA_AUTOMATICA = False

# =========================================================
# EVENTOS CATASTRÓFICOS
# =========================================================

def tempestade():

    global tempestade_ativa
    global tempo_tempestade

    tempestade_ativa = True

    tempo_tempestade = 999999

    if som_chuva:

        som_chuva.play(-1)

def parar_tempestade():

    global tempestade_ativa

    tempestade_ativa = False

    raios.clear()

    if som_chuva:

        som_chuva.stop()

    if som_trovao:

        som_trovao.stop()

def raio():

    global populacao

    if len(populacao) == 0:
        return

    quantidade = min(
        len(populacao),
        random.randint(5, 15)
    )

    for _ in range(quantidade):

        if len(populacao) > 0:

            animal = random.choice(
                populacao
            )

            raios.append(
                (animal.x, animal.y)
            )

            populacao.remove(animal)

    if som_trovao:

        som_trovao.play()

    atualizar_graficos()

def incendio():

    global incendio_ativo
    global tempo_incendio

    incendio_ativo = True

    tempo_incendio = 999999

    if som_fogo:

        som_fogo.play(-1)

def parar_incendio():

    global incendio_ativo

    incendio_ativo = False

    fogo.clear()

    if som_fogo:

        som_fogo.stop()

def seca():

    global seca_ativa
    global tempo_seca

    seca_ativa = True

    tempo_seca = 700

# =========================================================
# BOTÕES
# =========================================================

class Botao:

    def __init__(
        self,
        x,
        y,
        largura,
        altura,
        texto,
        acao
    ):

        self.rect = pygame.Rect(
            x,
            y,
            largura,
            altura
        )

        self.texto = texto

        self.acao = acao

    def desenhar(self):

        pygame.draw.rect(
            TELA,
            CINZA,
            self.rect,
            border_radius=14
        )

        pygame.draw.rect(
            TELA,
            PRETO,
            self.rect,
            2,
            border_radius=14
        )

        texto = fonte_botao.render(
            self.texto,
            True,
            PRETO
        )

        TELA.blit(
            texto,
            (
                self.rect.x + 15,
                self.rect.y + 13
            )
        )

    def clicar(self, pos):

        if self.rect.collidepoint(pos):

            self.acao()

# =========================================================
# BOTÕES DA INTERFACE
# =========================================================

botoes = [

    Botao(1140, 390, 330, 45,
           "Próxima geração",
           proxima_geracao),

    Botao(1140, 440, 330, 45,
           "Deriva automática",
           iniciar_deriva),

    Botao(1140, 490, 330, 45,
           "Parar deriva",
           parar_deriva),

    Botao(1140, 540, 330, 45,
           "Efeito gargalo",
           gargalo),

    Botao(1140, 590, 330, 45,
           "Efeito fundador",
           fundador),

    Botao(1140, 640, 330, 45,
           "Fluxo gênico",
           fluxo),

    Botao(1140, 690, 330, 45,
           "Mutação genética",
           mutacao),

    Botao(1140, 740, 330, 45,
           "Tempestade",
           tempestade),

    Botao(1140, 790, 330, 45,
           "Parar tempestade",
           parar_tempestade),

    Botao(1140, 840, 330, 45,
           "Incêndio florestal",
           incendio),

    Botao(1140, 890, 330, 32,
           "Parar incêndio",
           parar_incendio),
]

# =========================================================
# TIMER
# =========================================================

ultimo_tick = pygame.time.get_ticks()

# =========================================================
# LOOP PRINCIPAL
# =========================================================

rodando = True

while rodando:

    clock.tick(FPS)

    # =====================================================
    # FUNDO
    # =====================================================

    if tempestade_ativa:

        TELA.fill((70, 70, 80))

    elif incendio_ativo:

        TELA.fill((130, 70, 40))

    elif seca_ativa:

        TELA.fill((255, 235, 170))

    else:

        TELA.fill(BRANCO)

    # =====================================================
    # ECOSSISTEMA
    # =====================================================

    pygame.draw.rect(
        TELA,
        VERDE,
        (40, 150, 1050, 760),
        border_radius=30
    )

    pygame.draw.ellipse(
        TELA,
        (90, 160, 255),
        (280, 580, 250, 110)
    )

    # =====================================================
    # TÍTULOS
    # =====================================================

    titulo = fonte_titulo.render(
        "Simulação Evolutiva",
        True,
        PRETO
    )

    TELA.blit(titulo, (380, 25))

    subtitulo = fonte_sub.render(
        "Colégio Tiradentes - CPM",
        True,
        PRETO
    )

    TELA.blit(subtitulo, (500, 80))

    criador = fonte_pequena.render(
        "Criado por Roberta Jamylle",
        True,
        PRETO
    )

    TELA.blit(criador, (1220, 30))

    # =====================================================
    # PAINEL LATERAL
    # =====================================================

    pygame.draw.rect(
        TELA,
        (240, 240, 240),
        (1120, 130, 380, 790),
        border_radius=25
    )

    # =====================================================
    # DERIVA AUTOMÁTICA
    # =====================================================

    agora = pygame.time.get_ticks()

    if DERIVA_AUTOMATICA:

        if agora - ultimo_tick > 900:

            proxima_geracao()

            ultimo_tick = agora

    # =====================================================
    # TEMPESTADE
    # =====================================================

    if tempestade_ativa:

        for _ in range(80):

            x = random.randint(0, LARGURA)

            y = random.randint(0, ALTURA)

            pygame.draw.line(
                TELA,
                (180, 200, 255),
                (x, y),
                (x - 5, y + 15),
                2
            )

        if random.randint(1, 45) == 1:

            raio()

        for r in raios:

            pygame.draw.line(
                TELA,
                AMARELO,
                (int(r[0]), 0),
                (int(r[0]), int(r[1])),
                5
            )

    # =====================================================
    # INCÊNDIO
    # =====================================================

    if incendio_ativo:

        for _ in range(35):

            x = random.randint(60, 1040)

            y = random.randint(550, 850)

            fogo.append((x, y))

        for chama in fogo:

            pygame.draw.circle(
                TELA,
                LARANJA,
                chama,
                random.randint(8, 15)
            )

        if len(fogo) > 300:
            fogo.pop(0)

    # =====================================================
    # ANIMAIS
    # =====================================================

    for animal in populacao:

        animal.mover()

        animal.desenhar()

    # =====================================================
    # ESTATÍSTICAS
    # =====================================================

    total = len(populacao)

    azul = sum(
        1 for a in populacao
        if a.gene == "A"
    )

    vermelho = sum(
        1 for a in populacao
        if a.gene == "B"
    )

    if total > 0:

        freq_a = azul / total * 100
        freq_b = vermelho / total * 100

    else:

        freq_a = 0
        freq_b = 0

    pygame.draw.rect(
        TELA,
        BRANCO,
        (1145, 145, 330, 190),
        border_radius=15
    )

    infos = [

        f"Geração: {geracao}",

        f"População total: {total}",

        f"Alelo A (azul): {freq_a:.1f}%",

        f"Alelo B (vermelho): {freq_b:.1f}%"
    ]

    y = 155

    for info in infos:

        texto = fonte_info.render(
            info,
            True,
            PRETO
        )

        TELA.blit(
            texto,
            (1165, y)
        )

        y += 38

    # =====================================================
    # GRÁFICO
    # =====================================================

    pygame.draw.rect(
        TELA,
        (240, 240, 240),
        (1145, 290, 300, 70),
        border_radius=12
    )

    for i in range(1, len(historico_azul)):

        pygame.draw.line(
            TELA,
            AZUL,
            (
                1155 + i - 1,
                345 - historico_azul[i - 1]
            ),
            (
                1155 + i,
                345 - historico_azul[i]
            ),
            2
        )

        pygame.draw.line(
            TELA,
            VERMELHO,
            (
                1155 + i - 1,
                345 - historico_vermelho[i - 1]
            ),
            (
                1155 + i,
                345 - historico_vermelho[i]
            ),
            2
        )

    # =====================================================
    # BOTÕES
    # =====================================================

    for botao in botoes:

        botao.desenhar()

    # =====================================================
    # EVENTOS
    # =====================================================

    for evento in pygame.event.get():

        if evento.type == pygame.QUIT:

            rodando = False

        if evento.type == pygame.MOUSEBUTTONDOWN:

            pos = pygame.mouse.get_pos()

            for botao in botoes:

                botao.clicar(pos)

    pygame.display.update()

pygame.quit()
