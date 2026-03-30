# IMOBI — Plataforma Imobiliária de Luxo

## Resumo

Plataforma imobiliária Django com frontend premium estilo "Luxo Moderno". Reproduz o projeto PYSTACK WEEK 2.0 com backend fiel à documentação original, mas com frontend completamente redesenhado com identidade visual sofisticada.

## Escopo

### Apps Django

1. **autenticacao** — cadastro, login e logout de usuários
2. **plataforma** — listagem de imóveis, filtros, detalhe, agendamento e gerenciamento de visitas

### Models (app plataforma)

- **Imagen** — `img: ImageField(upload_to='img')`
- **Cidade** — `nome: CharField(max_length=30)`
- **DiasVisita** — `dia: CharField(max_length=20)`
- **Horario** — `horario: TimeField()`
- **Imovel** — imagens (M2M Imagen), valor (Float), quartos (Int), tamanho (Float), cidade (FK Cidade), rua (Char 50), tipo (choices: Venda/Aluguel), tipo_imovel (choices: Apartamento/Casa), numero (Int), descricao (Text), dias_visita (M2M DiasVisita), horarios (M2M Horario)
- **Visitas** — imovel (FK Imovel), usuario (FK User), dia (Char 20), horario (Time), status (CharField max_length=1, choices: `('A','Agendado'), ('F','Finalizado'), ('C','Cancelado')`, default='A')

### Métodos `__str__`

- Imagen → `self.img.url`
- Cidade → `self.nome`
- DiasVisita → `self.dia`
- Horario → `str(self.horario)`
- Imovel → `self.rua`
- Visitas → `self.usuario.username`

### Admin

- ImovelAdmin com list_display, list_editable, list_filter
- Registro simples de DiasVisita, Horario, Cidade, Imagen, Visitas

## Páginas e Rotas

### App autenticacao (`/auth/`)

| Rota | View | Template | Descrição |
|------|------|----------|-----------|
| `cadastro/` | `cadastro` | `cadastro.html` | Formulário de registro (username, email, senha) |
| `logar/` | `logar` | `logar.html` | Formulário de login (username, senha) |
| `sair/` | `sair` | — | Logout, redireciona para login |

### App plataforma (`/`)

| Rota | View | Template | Descrição |
|------|------|----------|-----------|
| ` ` | `home` | `home.html` | Listagem de imóveis com filtro |
| `imovel/<str:id>` | `imovel` | `imovel.html` | Detalhe do imóvel com carrossel |
| `agendar_visitas` | `agendar_visitas` | — | POST para agendar visita |
| `agendamentos` | `agendamentos` | `agendamentos.html` | Lista de visitas do usuário |
| `cancelar_agendamento/<str:id>` | `cancelar_agendamento` | — | Cancela visita (status → C) |

## Design Visual

### Identidade

- **Estilo**: Luxo Moderno
- **Paleta**: Deep Navy & Rose Gold
  - Backgrounds: `#1A1A2E` (deep), `#16213E` (mid), `#0F3460` (accent)
  - Destaque: `#E0C097` (rose gold), `#B68D40` (gold dark)
  - Texto: `#F0EDE5` (light), `#8A8A9A` (muted)
  - Cards: `#1E1E35`
  - Status: `#27AE60` (sucesso), `#C0392B` (perigo)
- **Tipografia**: Playfair Display (títulos/headings serifados) + Inter (corpo/UI sans-serif)
- **Tamanhos**: corpo 17px, títulos 38px, preços 26px, logo 60px

### Página de Login/Cadastro — Full Visual

- Fundo escuro com gradientes radiais sutis (navy → accent)
- Overlay semi-transparente
- Logo "IMOBI" centralizado em Playfair Display 60px, rose gold, letter-spacing 10px
- Tagline "Imóveis de alto padrão" abaixo
- Formulário em card glassmorphism: `background: rgba(30,30,53,0.7)`, `backdrop-filter: blur(20px)`, borda rose gold sutil
- Inputs com fundo `rgba(255,255,255,0.05)`, borda rose gold em focus
- Botão submit com gradiente rose gold → gold dark
- Link alternando entre cadastro/login abaixo do formulário
- Validações via Django messages com alertas Bootstrap estilizados

### Navbar (base.html, quando autenticado)

- Background dark com backdrop-filter blur
- Logo "IMOBI" à esquerda em Playfair Display 30px rose gold
- Links à direita: Imóveis, Agendamentos, Sair — uppercase, letter-spacing, cor muted → gold no hover/active
- Borda inferior rose gold sutil

### Home — Grid Elegante

- Título "Imóveis Disponíveis" em Playfair 38px
- Botão "Filtrar" com borda rose gold, hover preenche gold
- Grid 3 colunas responsivo, gap 28px
- Cards escuros (#1E1E35) com border-radius 16px, borda rose gold sutil
- Imagem 220px de altura, tag de tipo (Venda/Aluguel) com pill glassmorphism no canto
- Hover: translateY(-4px) + box-shadow forte
- Preço em Playfair 26px rose gold, endereço e specs em muted
- Modal de filtro Bootstrap com campos: preço mínimo/máximo, cidade (select), tipo_imovel (checkboxes: Apartamento/Casa)

### Detalhe do Imóvel — Hero Carousel

- Carrossel Bootstrap ocupando largura total, height 400px, border-radius 16px
- Navegação: botões circulares glassmorphism com setas, dots na parte inferior
- Grid de 4 spec cards abaixo: Valor, Quartos, Tamanho, Tipo — fundo card escuro, label uppercase muted, valor em Playfair 26px rose gold
- Seção 2 colunas: descrição/endereço à esquerda (2fr), sidebar de ação à direita (1fr)
- Sidebar: preço grande 38px, botão "Agendar Visita" gradiente rose gold
- Modal de agendamento: selects para dia e horário, botão agendar
- Seção "Talvez você se interesse por" com grid 2 colunas de cards menores

### Agendamentos — Cards

- Título "Meus Agendamentos" em Playfair 38px
- Grid 2 colunas de cards horizontais
- Cada card: foto do imóvel à esquerda (160px), informações à direita
- Info: nome da rua (Playfair 20px), cidade (muted), dia/hora, footer com badge + botão cancelar
- Badges pill com cores semânticas:
  - Agendado: fundo rose gold 15%, texto rose gold, borda rose gold 30%
  - Finalizado: fundo verde 15%, texto verde, borda verde 30%
  - Cancelado: fundo vermelho 15%, texto vermelho, borda vermelho 30%
- Botão cancelar: borda vermelha, texto vermelho, desabilitado (opacity 0.3) quando não agendado

## Backend — Lógica das Views

### cadastro (POST)

1. Recebe username, email, senha
2. Valida campos não vazios (strip) → mensagem de erro + redirect
3. Verifica username único → mensagem de erro + redirect
4. Cria usuário com `User.objects.create_user` → mensagem de sucesso + redirect para login
5. Try/except para erro interno

### logar (POST)

1. Recebe username, senha
2. `auth.authenticate` → se None, mensagem de erro + redirect
3. `auth.login` + redirect para home

### home (GET)

1. Login required (redirect `/auth/logar/`)
2. Parâmetros de filtro: preco_minimo, preco_maximo, cidade, tipo (getlist)
3. Se filtros presentes: chain `.filter()` com valor__gte, valor__lte, tipo_imovel__in, cidade
4. Senão: `Imovel.objects.all()`
5. Passa imóveis e cidades para template

### imovel (GET)

1. Login required
2. `get_object_or_404(Imovel, id=id)`
3. Sugestões: mesma cidade, excluindo atual, limit 2
4. Passa imovel, sugestões, id para template

### agendar_visitas (POST)

1. Login required
2. Recebe dia, horário, id_imovel do request.user
3. Cria objeto Visitas e salva
4. Redirect para `/agendamentos`

### agendamentos (GET)

1. Login required
2. Filtra `Visitas.objects.filter(usuario=request.user)`
3. Passa visitas para template

### cancelar_agendamento (GET)

1. Login required
2. `get_object_or_404(Visitas, id=id)`
3. Define status = "C", salva
4. Redirect para `/agendamentos`

## Configurações Django (settings.py)

- STATIC_URL, STATICFILES_DIRS, STATIC_ROOT
- MEDIA_ROOT, MEDIA_URL
- TEMPLATES DIRS → `os.path.join(BASE_DIR, 'templates')`
- MESSAGE_TAGS mapeando constants para classes Bootstrap alert
- LOGIN_URL = '/auth/logar/'

## Estrutura de Arquivos

```
IMOB/
├── imobi/                    # projeto Django
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── autenticacao/             # app auth
│   ├── views.py
│   ├── urls.py
│   └── ...
├── plataforma/               # app plataforma
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── admin.py
│   └── ...
├── templates/
│   ├── base.html
│   ├── cadastro.html
│   ├── logar.html
│   ├── home.html
│   ├── imovel.html
│   └── agendamentos.html
└── templates/static/
    ├── autenticacao/
    │   ├── css/cadastro.css
    │   └── img/
    │       ├── logo.png
    │       ├── user.png
    │       ├── email.png
    │       └── senha.png
    └── plataforma/
        ├── css/home.css
        └── img/
            └── heart.png
```

## Dependências

- Python 3.x
- Django
- Pillow (para ImageField)
- Google Fonts: Playfair Display, Inter (via CDN)
- Bootstrap 4.6.1 (via CDN — JS/jQuery para modais e carrossel)

## Decisões de Design

1. **CSS customizado sobre Bootstrap**: Bootstrap é usado para grid responsivo, modais e carrossel. Todo o visual (cores, tipografia, cards) é CSS customizado para manter a identidade luxury.
2. **Glassmorphism nos formulários**: backdrop-filter blur + fundo semi-transparente para efeito de vidro fosco nos forms de auth.
3. **Sem imagens decorativas nos inputs**: o tutorial original usa background-image nos inputs para ícones. O design luxury usa labels uppercase + inputs clean sem ícones.
4. **Fontes via CDN**: Playfair Display + Inter carregadas do Google Fonts para evitar arquivos locais.
5. **Um único CSS por app**: `cadastro.css` para autenticacao, `home.css` para plataforma (reutilizado em todas as páginas da plataforma, contém estilos de cards, carrossel, specs, agendamentos).
6. **Nomenclatura do PDF original**: nomes como `Imagen` (em vez de `Imagem`), `<str:id>` nas rotas, e `templates/static/` seguem fielmente o projeto PYSTACK WEEK 2.0 original.
7. **Todas as views da plataforma requerem login** via `@login_required` decorator.
