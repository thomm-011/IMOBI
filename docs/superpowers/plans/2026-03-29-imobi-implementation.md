# IMOBI Platform Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a Django real estate platform with luxury Dark Navy & Rose Gold frontend, following the PYSTACK WEEK 2.0 backend spec exactly.

**Architecture:** Django project `imobi` with two apps: `autenticacao` (user auth) and `plataforma` (properties, visits). Templates use Django template inheritance from `base.html`. Static CSS is custom over Bootstrap 4.6.1 CDN. Google Fonts loaded via CDN.

**Tech Stack:** Python 3, Django, Pillow, Bootstrap 4.6.1 (CDN), jQuery 3.5.1 (CDN), Google Fonts (Playfair Display + Inter)

**Spec:** `docs/superpowers/specs/2026-03-29-imobi-platform-design.md`

---

## File Map

| File | Responsibility |
|------|---------------|
| `imobi/settings.py` | Django config: static, media, templates, messages, login URL |
| `imobi/urls.py` | Root URL routing to apps + static/media serving |
| `autenticacao/urls.py` | Auth routes: cadastro, logar, sair |
| `autenticacao/views.py` | Register, login, logout views |
| `plataforma/models.py` | Imagen, Cidade, DiasVisita, Horario, Imovel, Visitas |
| `plataforma/admin.py` | Admin registration with ImovelAdmin |
| `plataforma/urls.py` | Platform routes: home, imovel, agendar, agendamentos, cancelar |
| `plataforma/views.py` | Home (list+filter), detail, schedule, appointments, cancel views |
| `templates/base.html` | Base template: CDN imports, navbar, message alerts, blocks |
| `templates/cadastro.html` | Registration form — glassmorphism full visual |
| `templates/logar.html` | Login form — glassmorphism full visual |
| `templates/home.html` | Property grid + filter modal |
| `templates/imovel.html` | Property detail: carousel, specs, schedule modal, suggestions |
| `templates/agendamentos.html` | Appointment cards with status badges |
| `templates/static/autenticacao/css/cadastro.css` | Auth pages luxury styling |
| `templates/static/plataforma/css/home.css` | All platform pages luxury styling |

---

### Task 1: Project Scaffolding & Dependencies

**Files:**
- Create: `imobi/` (Django project), `requirements.txt`

- [ ] **Step 1: Create virtual environment and activate**

Note: Git repo is already initialized in this directory.

```bash
cd /home/thomas/projetos/IMOB
python3 -m venv venv
source venv/bin/activate
```

- [ ] **Step 2: Install dependencies**

```bash
pip install django pillow
```

- [ ] **Step 3: Create Django project**

```bash
django-admin startproject imobi .
```

Note: The `.` creates the project in the current directory (no nested folder).

- [ ] **Step 4: Create requirements.txt**

```bash
pip freeze > requirements.txt
```

- [ ] **Step 5: Verify project runs**

```bash
python manage.py runserver
```

Expected: Django welcome page at http://127.0.0.1:8000/

- [ ] **Step 6: Commit**

```bash
git add manage.py imobi/ requirements.txt
git commit -m "feat: scaffold Django project with dependencies"
```

---

### Task 2: Create Apps & Configure Settings

**Files:**
- Create: `autenticacao/`, `plataforma/`
- Modify: `imobi/settings.py`

- [ ] **Step 1: Create both apps**

```bash
python manage.py startapp autenticacao
python manage.py startapp plataforma
```

- [ ] **Step 2: Create directories for templates and static**

```bash
mkdir -p templates/static/autenticacao/css
mkdir -p templates/static/autenticacao/img
mkdir -p templates/static/plataforma/css
mkdir -p templates/static/plataforma/img
```

- [ ] **Step 3: Configure settings.py**

Add to `INSTALLED_APPS`:
```python
'autenticacao',
'plataforma',
```

Add template dir to `TEMPLATES[0]['DIRS']`:
```python
os.path.join(BASE_DIR, 'templates'),
```

Add `import os` at the top of settings.py.

Add at the bottom of settings.py:
```python
STATIC_URL = '/static/'
STATICFILES_DIRS = (os.path.join(BASE_DIR, 'templates/static'),)
STATIC_ROOT = os.path.join(BASE_DIR, 'static')

MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
MEDIA_URL = '/media/'

LOGIN_URL = '/auth/logar/'

from django.contrib.messages import constants
MESSAGE_TAGS = {
    constants.DEBUG: 'alert-primary',
    constants.ERROR: 'alert-danger',
    constants.SUCCESS: 'alert-success',
    constants.INFO: 'alert-info',
    constants.WARNING: 'alert-warning',
}
```

- [ ] **Step 4: Verify settings**

```bash
python manage.py check
```

Expected: "System check identified no issues."

- [ ] **Step 5: Commit**

```bash
git add autenticacao/ plataforma/ imobi/settings.py templates/
git commit -m "feat: create apps and configure settings"
```

---

### Task 3: Plataforma Models

**Files:**
- Modify: `plataforma/models.py`

- [ ] **Step 1: Write all models**

```python
from django.db import models
from django.contrib.auth.models import User


class Imagen(models.Model):
    img = models.ImageField(upload_to='img')

    def __str__(self) -> str:
        return self.img.url


class Cidade(models.Model):
    nome = models.CharField(max_length=30)

    def __str__(self) -> str:
        return self.nome


class DiasVisita(models.Model):
    dia = models.CharField(max_length=20)

    def __str__(self) -> str:
        return self.dia


class Horario(models.Model):
    horario = models.TimeField()

    def __str__(self) -> str:
        return str(self.horario)


class Imovel(models.Model):
    choices = (('V', 'Venda'),
               ('A', 'Aluguel'))

    choices_imovel = (('A', 'Apartamento'),
                      ('C', 'Casa'))

    imagens = models.ManyToManyField(Imagen)
    valor = models.FloatField()
    quartos = models.IntegerField()
    tamanho = models.FloatField()
    cidade = models.ForeignKey(Cidade, on_delete=models.DO_NOTHING)
    rua = models.CharField(max_length=50)
    tipo = models.CharField(max_length=1, choices=choices)
    tipo_imovel = models.CharField(max_length=1, choices=choices_imovel)
    numero = models.IntegerField()
    descricao = models.TextField()
    dias_visita = models.ManyToManyField(DiasVisita)
    horarios = models.ManyToManyField(Horario)

    def __str__(self) -> str:
        return self.rua


class Visitas(models.Model):
    choices_status = (('A', 'Agendado'),
                      ('F', 'Finalizado'),
                      ('C', 'Cancelado'))

    imovel = models.ForeignKey(Imovel, on_delete=models.DO_NOTHING)
    usuario = models.ForeignKey(User, on_delete=models.DO_NOTHING)
    dia = models.CharField(max_length=20)
    horario = models.TimeField()
    status = models.CharField(max_length=1, choices=choices_status, default="A")

    def __str__(self) -> str:
        return self.usuario.username
```

- [ ] **Step 2: Run migrations**

```bash
python manage.py makemigrations
python manage.py migrate
```

Expected: Migration created and applied successfully.

- [ ] **Step 3: Create superuser**

```bash
echo "from django.contrib.auth.models import User; User.objects.create_superuser('admin','admin@example.com','admin')" | python manage.py shell
```

Credentials: username=`admin`, password=`admin`. Change in production.

- [ ] **Step 4: Commit**

```bash
git add plataforma/models.py plataforma/migrations/
git commit -m "feat: add plataforma models (Imagen, Cidade, Imovel, Visitas, etc)"
```

---

### Task 4: Plataforma Admin

**Files:**
- Modify: `plataforma/admin.py`

- [ ] **Step 1: Register all models in admin**

```python
from django.contrib import admin
from .models import DiasVisita, Horario, Imovel, Cidade, Imagen, Visitas


@admin.register(Imovel)
class ImovelAdmin(admin.ModelAdmin):
    list_display = ('rua', 'valor', 'quartos', 'tamanho', 'cidade', 'tipo')
    list_editable = ('valor', 'tipo')
    list_filter = ('cidade', 'tipo')


admin.site.register(DiasVisita)
admin.site.register(Horario)
admin.site.register(Imagen)
admin.site.register(Cidade)
admin.site.register(Visitas)
```

- [ ] **Step 2: Verify admin works**

```bash
python manage.py runserver
```

Go to http://127.0.0.1:8000/admin/ and verify all models appear.

- [ ] **Step 3: Commit**

```bash
git add plataforma/admin.py
git commit -m "feat: register plataforma models in Django admin"
```

---

### Task 5: Autenticacao URLs & Views

**Files:**
- Create: `autenticacao/urls.py`
- Modify: `autenticacao/views.py`, `imobi/urls.py`

- [ ] **Step 1: Create autenticacao/urls.py**

```python
from django.urls import path
from . import views

urlpatterns = [
    path('cadastro/', views.cadastro, name='cadastro'),
    path('logar/', views.logar, name='logar'),
    path('sair/', views.sair, name="sair"),
]
```

- [ ] **Step 2: Write autenticacao/views.py**

```python
from django.shortcuts import render, redirect
from django.contrib.auth.models import User
from django.contrib import messages, auth
from django.contrib.messages import constants


def cadastro(request):
    if request.user.is_authenticated:
        return redirect('/')
    if request.method == "GET":
        return render(request, 'cadastro.html')
    elif request.method == "POST":
        username = request.POST.get('username')
        email = request.POST.get('email')
        senha = request.POST.get('senha')

        if len(username.strip()) == 0 or len(email.strip()) == 0 or len(senha.strip()) == 0:
            messages.add_message(request, constants.ERROR, 'Preencha todos os campos')
            return redirect('/auth/cadastro/')

        user = User.objects.filter(username=username)

        if user.exists():
            messages.add_message(request, constants.ERROR, 'Já existe um usuário com esse nome cadastrado')
            return redirect('/auth/cadastro/')

        try:
            user = User.objects.create_user(username=username,
                                            email=email,
                                            password=senha)
            user.save()
            messages.add_message(request, constants.SUCCESS, 'Cadastro realizado com sucesso')
            return redirect('/auth/logar/')
        except:
            messages.add_message(request, constants.ERROR, 'Erro interno do sistema')
            return redirect('/auth/cadastro/')


def logar(request):
    if request.user.is_authenticated:
        return redirect('/')
    if request.method == "GET":
        return render(request, 'logar.html')
    elif request.method == "POST":
        username = request.POST.get('username')
        senha = request.POST.get('senha')

        usuario = auth.authenticate(username=username, password=senha)

        if not usuario:
            messages.add_message(request, constants.ERROR, 'Username ou senha inválidos')
            return redirect('/auth/logar/')
        else:
            auth.login(request, usuario)
            return redirect('/')


def sair(request):
    auth.logout(request)
    return redirect('/auth/logar/')
```

- [ ] **Step 3: Wire up root URLs in imobi/urls.py**

```python
from django.contrib import admin
from django.urls import path, include
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    path('admin/', admin.site.urls),
    path('auth/', include('autenticacao.urls')),
    path('', include('plataforma.urls')),
]

urlpatterns += static(settings.STATIC_URL, document_root=settings.STATIC_ROOT)
urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

- [ ] **Step 4: Create placeholder plataforma/urls.py** (to avoid import error)

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name="home"),
]
```

And add a placeholder in `plataforma/views.py`:

```python
from django.http import HttpResponse
from django.contrib.auth.decorators import login_required


@login_required(login_url='/auth/logar/')
def home(request):
    return HttpResponse('home')
```

- [ ] **Step 5: Verify server starts**

```bash
python manage.py runserver
```

Expected: no errors. Visiting `/auth/cadastro/` will 404 (template not created yet), but no crashes.

- [ ] **Step 6: Commit**

```bash
git add autenticacao/ plataforma/urls.py plataforma/views.py imobi/urls.py
git commit -m "feat: add autenticacao views (cadastro, logar, sair) and URL routing"
```

---

### Task 6: Base Template + Auth CSS

**Files:**
- Create: `templates/base.html`, `templates/static/autenticacao/css/cadastro.css`

- [ ] **Step 1: Write base.html**

```html
{% load static %}
<!doctype html>
<html lang="pt-BR">
  <head>
    {% block 'head' %}{% endblock %}
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.1/dist/css/bootstrap.min.css">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@300;400;600;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
    <title>{% block 'titulo' %}{% endblock %}</title>
    <style>
      * { margin: 0; padding: 0; box-sizing: border-box; }
      body {
        background-color: #1A1A2E;
        color: #F0EDE5;
        font-family: 'Inter', sans-serif;
        font-size: 17px;
      }
      h1, h2, h3, h4, h5 { font-family: 'Playfair Display', Georgia, serif; }

      /* Navbar */
      .bg_navbar {
        background: rgba(26,26,46,0.95);
        backdrop-filter: blur(10px);
        border-bottom: 1px solid rgba(224,192,151,0.1);
      }
      .font_logo {
        font-family: 'Playfair Display', serif;
        font-size: 30px;
        font-weight: 300;
        letter-spacing: 5px;
        color: #E0C097;
        display: inline;
      }
      .nav-link {
        color: #8A8A9A !important;
        font-size: 15px;
        letter-spacing: 1px;
        text-transform: uppercase;
        transition: color 0.3s;
      }
      .nav-link:hover, .nav-link.active {
        color: #E0C097 !important;
      }

      /* Alert messages styling */
      .alert {
        border-radius: 8px;
        font-size: 15px;
        border: none;
      }
      .alert-danger {
        background: rgba(192,57,43,0.15);
        color: #E74C3C;
        border: 1px solid rgba(192,57,43,0.3);
      }
      .alert-success {
        background: rgba(39,174,96,0.15);
        color: #27AE60;
        border: 1px solid rgba(39,174,96,0.3);
      }
      .alert-info {
        background: rgba(224,192,151,0.15);
        color: #E0C097;
        border: 1px solid rgba(224,192,151,0.3);
      }
    </style>
  </head>
  <body>

    {% if user.is_authenticated %}
    <nav class="navbar navbar-expand-lg navbar-dark bg_navbar">
        <a class="navbar-brand" href="{% url 'home' %}">
            &nbsp;<h3 class="font_logo">IMOBI</h3>
        </a>
        <button class="navbar-toggler" type="button" data-toggle="collapse"
            data-target="#navbarNav" aria-controls="navbarNav"
            aria-expanded="false" aria-label="Toggle navigation">
            <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarNav">
            <ul class="navbar-nav ml-auto">
                <li class="nav-item">
                    <a class="nav-link" href="{% url 'home' %}">Imóveis</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="{% url 'agendamentos' %}">Agendamentos</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="{% url 'sair' %}">Sair</a>
                </li>
            </ul>
        </div>
    </nav>
    {% endif %}

    {% block 'body' %}{% endblock %}

    <script src="https://cdn.jsdelivr.net/npm/jquery@3.5.1/dist/jquery.slim.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.1/dist/js/bootstrap.bundle.min.js"></script>
  </body>
</html>
```

Note: The `{% url 'agendamentos' %}` tag will error until the plataforma URLs are fully wired. This is expected and will be resolved in Task 8.

- [ ] **Step 2: Write cadastro.css** (luxury auth styles)

```css
/* ============ AUTH PAGES — FULL VISUAL ============ */

.auth-page {
    position: relative;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
    background: linear-gradient(135deg, #1A1A2E 0%, #0F3460 100%);
}

.auth-bg-pattern {
    position: absolute;
    inset: 0;
    background:
        radial-gradient(circle at 20% 50%, rgba(15,52,96,0.6) 0%, transparent 50%),
        radial-gradient(circle at 80% 20%, rgba(224,192,151,0.05) 0%, transparent 40%),
        radial-gradient(circle at 60% 80%, rgba(182,141,64,0.08) 0%, transparent 40%);
}

.auth-overlay {
    position: absolute;
    inset: 0;
    background: rgba(26,26,46,0.5);
}

.auth-content {
    position: relative;
    z-index: 2;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 40px;
}

.auth-logo {
    font-family: 'Playfair Display', serif;
    font-size: 60px;
    font-weight: 300;
    letter-spacing: 10px;
    color: #E0C097;
    margin-bottom: 10px;
}

.auth-tagline {
    font-size: 16px;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: #8A8A9A;
    margin-bottom: 45px;
}

/* Glassmorphism form card */
.auth-form-card {
    background: rgba(30,30,53,0.7);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    border: 1px solid rgba(224,192,151,0.15);
    border-radius: 16px;
    padding: 45px;
    width: 420px;
    max-width: 90vw;
}

.auth-form-card h3 {
    font-size: 30px;
    font-weight: 400;
    margin-bottom: 35px;
    text-align: center;
    color: #F0EDE5;
}

.form-field {
    margin-bottom: 22px;
}

.form-field label {
    display: block;
    font-size: 13px;
    text-transform: uppercase;
    letter-spacing: 2px;
    color: #8A8A9A;
    margin-bottom: 10px;
}

.form-field input {
    width: 100%;
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(224,192,151,0.2);
    border-radius: 8px;
    padding: 16px 18px;
    color: #F0EDE5;
    font-size: 16px;
    font-family: 'Inter', sans-serif;
    outline: none;
    transition: border-color 0.3s;
}

.form-field input:focus {
    border-color: #E0C097;
}

.form-field input::placeholder {
    color: #555;
}

.btn-gold {
    width: 100%;
    background: linear-gradient(135deg, #B68D40, #E0C097);
    border: none;
    border-radius: 8px;
    padding: 16px;
    color: #1A1A2E;
    font-family: 'Inter', sans-serif;
    font-size: 15px;
    font-weight: 600;
    letter-spacing: 2px;
    text-transform: uppercase;
    cursor: pointer;
    margin-top: 10px;
    transition: opacity 0.3s;
}

.btn-gold:hover {
    opacity: 0.9;
}

.auth-link {
    text-align: center;
    margin-top: 22px;
    font-size: 15px;
    color: #8A8A9A;
}

.auth-link a {
    color: #E0C097;
    text-decoration: none;
}

.auth-link a:hover {
    text-decoration: underline;
    color: #E0C097;
}

/* Messages inside auth form */
.auth-messages {
    margin-bottom: 20px;
}
```

- [ ] **Step 3: Commit**

```bash
git add templates/
git commit -m "feat: add base.html template and luxury auth CSS"
```

---

### Task 7: Cadastro & Login Templates

**Files:**
- Create: `templates/cadastro.html`, `templates/logar.html`

- [ ] **Step 1: Write cadastro.html**

```html
{% extends 'base.html' %}
{% load static %}

{% block 'head' %}
    <link rel="stylesheet" href="{% static 'autenticacao/css/cadastro.css' %}">
{% endblock %}

{% block 'titulo' %}Cadastre-se{% endblock %}

{% block 'body' %}
<div class="auth-page">
    <div class="auth-bg-pattern"></div>
    <div class="auth-overlay"></div>
    <div class="auth-content">
        <div class="auth-logo">IMOBI</div>
        <div class="auth-tagline">Imóveis de alto padrão</div>

        <div class="auth-form-card">
            <h3>Cadastre-se</h3>

            {% if messages %}
            <div class="auth-messages">
                {% for message in messages %}
                    <div class="alert {{message.tags}}">
                        {{message}}
                    </div>
                {% endfor %}
            </div>
            {% endif %}

            <form action="{% url 'cadastro' %}" method="POST">{% csrf_token %}
                <div class="form-field">
                    <label>Username</label>
                    <input name="username" type="text" placeholder="Seu usuário...">
                </div>
                <div class="form-field">
                    <label>Email</label>
                    <input name="email" type="text" placeholder="Email...">
                </div>
                <div class="form-field">
                    <label>Senha</label>
                    <input name="senha" type="password" placeholder="Senha...">
                </div>
                <input class="btn-gold" type="submit" value="CADASTRAR">
            </form>
            <div class="auth-link">
                Já tem conta? <a href="{% url 'logar' %}">Entrar</a>
            </div>
        </div>
    </div>
</div>
{% endblock %}
```

- [ ] **Step 2: Write logar.html**

```html
{% extends 'base.html' %}
{% load static %}

{% block 'head' %}
    <link rel="stylesheet" href="{% static 'autenticacao/css/cadastro.css' %}">
{% endblock %}

{% block 'titulo' %}Entrar{% endblock %}

{% block 'body' %}
<div class="auth-page">
    <div class="auth-bg-pattern"></div>
    <div class="auth-overlay"></div>
    <div class="auth-content">
        <div class="auth-logo">IMOBI</div>
        <div class="auth-tagline">Imóveis de alto padrão</div>

        <div class="auth-form-card">
            <h3>Entrar</h3>

            {% if messages %}
            <div class="auth-messages">
                {% for message in messages %}
                    <div class="alert {{message.tags}}">
                        {{message}}
                    </div>
                {% endfor %}
            </div>
            {% endif %}

            <form method="POST" action="{% url 'logar' %}">{% csrf_token %}
                <div class="form-field">
                    <label>Username</label>
                    <input name="username" type="text" placeholder="Seu usuário...">
                </div>
                <div class="form-field">
                    <label>Senha</label>
                    <input name="senha" type="password" placeholder="Senha...">
                </div>
                <input class="btn-gold" type="submit" value="ENTRAR">
            </form>
            <div class="auth-link">
                Não tem conta? <a href="{% url 'cadastro' %}">Cadastre-se</a>
            </div>
        </div>
    </div>
</div>
{% endblock %}
```

- [ ] **Step 3: Verify auth pages work**

```bash
python manage.py runserver
```

Visit http://127.0.0.1:8000/auth/cadastro/ — should show the glassmorphism registration form.
Visit http://127.0.0.1:8000/auth/logar/ — should show the login form.
Register a user and login to verify the flow works.

- [ ] **Step 4: Commit**

```bash
git add templates/cadastro.html templates/logar.html
git commit -m "feat: add luxury glassmorphism cadastro and login templates"
```

---

### Task 8: Plataforma Views & URLs (Complete)

**Files:**
- Modify: `plataforma/views.py`, `plataforma/urls.py`

- [ ] **Step 1: Write complete plataforma/urls.py**

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name="home"),
    path('imovel/<str:id>', views.imovel, name="imovel"),
    path('agendar_visitas', views.agendar_visitas, name="agendar_visitas"),
    path('agendamentos', views.agendamentos, name="agendamentos"),
    path('cancelar_agendamento/<str:id>', views.cancelar_agendamento, name="cancelar_agendamento"),
]
```

- [ ] **Step 2: Write complete plataforma/views.py**

```python
from django.shortcuts import render, redirect, get_object_or_404
from django.contrib.auth.decorators import login_required
from .models import Imovel, Cidade, Visitas


@login_required(login_url='/auth/logar/')
def home(request):
    preco_minimo = request.GET.get('preco_minimo')
    preco_maximo = request.GET.get('preco_maximo')
    cidade = request.GET.get('cidade')
    tipo = request.GET.getlist('tipo')
    cidades = Cidade.objects.all()

    if preco_minimo or preco_maximo or cidade or tipo:
        if not preco_minimo:
            preco_minimo = 0
        if not preco_maximo:
            preco_maximo = 999999999
        if not tipo:
            tipo = ['A', 'C']

        imoveis = Imovel.objects.filter(valor__gte=preco_minimo)\
            .filter(valor__lte=preco_maximo)\
            .filter(tipo_imovel__in=tipo).filter(cidade=cidade)
    else:
        imoveis = Imovel.objects.all()

    return render(request, 'home.html', {'imoveis': imoveis, 'cidades': cidades})


@login_required(login_url='/auth/logar/')
def imovel(request, id):
    imovel = get_object_or_404(Imovel, id=id)
    sugestoes = Imovel.objects.filter(cidade=imovel.cidade).exclude(id=id)[:2]
    return render(request, 'imovel.html', {'imovel': imovel, 'sugestoes': sugestoes, 'id': id})


@login_required(login_url='/auth/logar/')
def agendar_visitas(request):
    usuario = request.user
    dia = request.POST.get('dia')
    horario = request.POST.get('horario')
    id_imovel = request.POST.get('id_imovel')

    visita = Visitas(
        imovel_id=id_imovel,
        usuario=usuario,
        dia=dia,
        horario=horario,
    )
    visita.save()

    return redirect('/agendamentos')


@login_required(login_url='/auth/logar/')
def agendamentos(request):
    visitas = Visitas.objects.filter(usuario=request.user)
    return render(request, "agendamentos.html", {'visitas': visitas})


@login_required(login_url='/auth/logar/')
def cancelar_agendamento(request, id):
    visitas = get_object_or_404(Visitas, id=id)
    visitas.status = "C"
    visitas.save()
    return redirect('/agendamentos')
```

- [ ] **Step 3: Verify server starts**

```bash
python manage.py runserver
```

Expected: no errors. Visiting `/` redirects to login (login_required).

- [ ] **Step 4: Commit**

```bash
git add plataforma/views.py plataforma/urls.py
git commit -m "feat: add all plataforma views (home, imovel, agendar, agendamentos, cancelar)"
```

---

### Task 9: Home Template + Platform CSS

**Files:**
- Create: `templates/home.html`, `templates/static/plataforma/css/home.css`

- [ ] **Step 1: Write home.css** (all platform luxury styles)

```css
/* ============ SHARED PLATFORM STYLES ============ */

:root {
    --bg-deep: #1A1A2E;
    --bg-mid: #16213E;
    --bg-accent: #0F3460;
    --gold: #E0C097;
    --gold-dark: #B68D40;
    --text-light: #F0EDE5;
    --text-muted: #8A8A9A;
    --card-bg: #1E1E35;
    --danger: #C0392B;
    --success: #27AE60;
}

/* ============ HOME — FILTER BAR ============ */

.filter-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 35px;
}

.filter-bar h2 {
    font-size: 38px;
    font-weight: 300;
    color: var(--text-light);
}

.btn-filtrar {
    background: transparent;
    border: 1px solid var(--gold);
    color: var(--gold);
    padding: 12px 28px;
    border-radius: 8px;
    font-family: 'Inter', sans-serif;
    font-size: 14px;
    letter-spacing: 2px;
    text-transform: uppercase;
    cursor: pointer;
    transition: all 0.3s;
}

.btn-filtrar:hover {
    background: var(--gold);
    color: var(--bg-deep);
}

/* ============ HOME — PROPERTY CARDS GRID ============ */

.imovel-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 28px;
}

@media (max-width: 992px) {
    .imovel-grid { grid-template-columns: repeat(2, 1fr); }
}

@media (max-width: 576px) {
    .imovel-grid { grid-template-columns: 1fr; }
}

.card_imovel {
    background: var(--card-bg);
    border-radius: 16px;
    overflow: hidden;
    border: 1px solid rgba(224,192,151,0.08);
    transition: transform 0.3s, box-shadow 0.3s;
}

.card_imovel:hover {
    transform: translateY(-4px);
    box-shadow: 0 20px 40px rgba(0,0,0,0.4);
}

.img_capa_imovel {
    width: 100%;
    height: 220px;
    object-fit: cover;
}

.card-img-wrap {
    position: relative;
    height: 220px;
    overflow: hidden;
    background: linear-gradient(135deg, var(--bg-accent) 0%, var(--bg-deep) 100%);
}

.card-tag {
    position: absolute;
    top: 14px;
    left: 14px;
    background: rgba(26,26,46,0.8);
    backdrop-filter: blur(10px);
    padding: 6px 14px;
    border-radius: 20px;
    font-size: 12px;
    letter-spacing: 1px;
    text-transform: uppercase;
    color: var(--gold);
    border: 1px solid rgba(224,192,151,0.2);
}

.informacoes_imoveis {
    padding: 22px;
}

.valor {
    font-family: 'Playfair Display', serif;
    font-size: 26px;
    color: var(--gold);
    font-weight: bold;
    border-bottom: none;
    text-decoration: none;
}

.a_none {
    color: var(--gold);
    text-decoration: none;
}

.a_none:hover {
    text-decoration: none;
    color: var(--gold);
}

.card-address {
    font-size: 15px;
    color: var(--text-muted);
    margin-top: 8px;
    margin-bottom: 14px;
}

/* ============ FILTER MODAL ============ */

.modal-content {
    background: var(--card-bg);
    border: 1px solid rgba(224,192,151,0.15);
    border-radius: 16px;
    color: var(--text-light);
}

.modal-header {
    border-bottom: 1px solid rgba(224,192,151,0.1);
}

.modal-body {
    padding: 30px;
}

.titulo_filtrar {
    color: var(--gold);
    font-weight: bold;
    font-size: 24px;
}

.modal-body label {
    color: var(--text-muted);
    font-size: 14px;
    text-transform: uppercase;
    letter-spacing: 1px;
}

.modal-body .form-control {
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(224,192,151,0.2);
    color: var(--text-light);
    border-radius: 8px;
    padding: 12px;
    font-size: 15px;
}

.modal-body .form-control:focus {
    border-color: var(--gold);
    box-shadow: none;
    background: rgba(255,255,255,0.08);
}

.btn_filtrar_modal {
    border: none;
    color: var(--bg-deep);
    background: linear-gradient(135deg, var(--gold-dark), var(--gold));
    font-weight: bold;
    font-size: 14px;
    letter-spacing: 2px;
    text-transform: uppercase;
    padding: 12px 28px;
    border-radius: 8px;
    cursor: pointer;
    margin-top: 10px;
}

.close {
    color: var(--text-muted);
    text-shadow: none;
}

/* ============ IMOVEL DETAIL — HERO CAROUSEL ============ */

.hero-carousel .carousel-inner {
    border-radius: 16px;
    overflow: hidden;
}

.hero-carousel .carousel-item img {
    width: 100%;
    height: 400px;
    object-fit: cover;
}

.hero-carousel .carousel-control-prev,
.hero-carousel .carousel-control-next {
    width: 50px;
    height: 50px;
    top: 50%;
    transform: translateY(-50%);
    background: rgba(26,26,46,0.6);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(224,192,151,0.2);
    border-radius: 50%;
    opacity: 1;
}

.hero-carousel .carousel-control-prev { left: 18px; }
.hero-carousel .carousel-control-next { right: 18px; }

.hero-carousel .carousel-indicators li {
    width: 12px;
    height: 12px;
    border-radius: 50%;
    background: rgba(255,255,255,0.3);
    border: 1px solid rgba(255,255,255,0.5);
}

.hero-carousel .carousel-indicators .active {
    background: var(--gold);
    border-color: var(--gold);
}

/* ============ IMOVEL DETAIL — SPECS GRID ============ */

.specs-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 18px;
    margin: 35px 0;
}

@media (max-width: 768px) {
    .specs-grid { grid-template-columns: repeat(2, 1fr); }
}

.spec-card {
    background: var(--card-bg);
    border: 1px solid rgba(224,192,151,0.08);
    border-radius: 12px;
    padding: 24px;
    text-align: center;
}

.titulo_especificacao {
    font-size: 13px;
    text-transform: uppercase;
    letter-spacing: 2px;
    color: var(--text-muted);
    margin-bottom: 10px;
    font-family: 'Inter', sans-serif;
    font-weight: 500;
}

.especificacao {
    font-family: 'Playfair Display', serif;
    font-size: 26px;
    color: var(--gold);
    font-weight: bold;
}

.especificacao_endereco {
    font-size: 18px;
    color: var(--text-muted);
}

/* ============ IMOVEL DETAIL — DESCRIPTION & ACTION ============ */

.detail-section {
    display: grid;
    grid-template-columns: 2fr 1fr;
    gap: 30px;
    margin-top: 35px;
}

@media (max-width: 768px) {
    .detail-section { grid-template-columns: 1fr; }
}

.detail-desc {
    background: var(--card-bg);
    border-radius: 12px;
    padding: 35px;
    border: 1px solid rgba(224,192,151,0.08);
}

.detail-desc h3 {
    font-size: 24px;
    font-weight: 400;
    margin-bottom: 16px;
    color: var(--gold);
}

.detail-desc p {
    font-size: 16px;
    line-height: 1.8;
    color: var(--text-muted);
}

.detail-action {
    background: var(--card-bg);
    border-radius: 12px;
    padding: 35px;
    border: 1px solid rgba(224,192,151,0.15);
    text-align: center;
}

.detail-action h3 {
    font-size: 22px;
    margin-bottom: 10px;
}

.price-big {
    font-family: 'Playfair Display', serif;
    font-size: 38px;
    color: var(--gold);
    margin-bottom: 24px;
}

.btn_agendar_visita {
    width: 100%;
    background: linear-gradient(135deg, var(--gold-dark), var(--gold));
    border: none;
    border-radius: 8px;
    padding: 18px;
    color: var(--bg-deep);
    font-family: 'Inter', sans-serif;
    font-size: 15px;
    font-weight: 600;
    letter-spacing: 2px;
    text-transform: uppercase;
    cursor: pointer;
    transition: opacity 0.3s;
}

.btn_agendar_visita:hover {
    opacity: 0.9;
}

/* Schedule modal button */
.btn_agendar {
    width: 100%;
    background: linear-gradient(135deg, var(--gold-dark), var(--gold));
    border: none;
    border-radius: 8px;
    padding: 14px;
    color: var(--bg-deep);
    font-family: 'Inter', sans-serif;
    font-size: 14px;
    font-weight: 600;
    letter-spacing: 2px;
    text-transform: uppercase;
    cursor: pointer;
    margin-top: 10px;
}

/* ============ IMOVEL DETAIL — SUGGESTIONS ============ */

.sugestoes-section {
    margin-top: 50px;
}

.sugestoes-section h3 {
    font-size: 26px;
    font-weight: 300;
    margin-bottom: 22px;
    color: var(--text-light);
}

.sugestoes-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 22px;
}

@media (max-width: 768px) {
    .sugestoes-grid { grid-template-columns: 1fr; }
}

/* ============ AGENDAMENTOS — APPOINTMENT CARDS ============ */

.agenda-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 22px;
}

@media (max-width: 768px) {
    .agenda-grid { grid-template-columns: 1fr; }
}

.agenda-card {
    background: var(--card-bg);
    border-radius: 12px;
    border: 1px solid rgba(224,192,151,0.08);
    display: flex;
    overflow: hidden;
}

.agenda-card-img {
    width: 160px;
    min-height: 160px;
    object-fit: cover;
    flex-shrink: 0;
}

.agenda-card-info {
    padding: 22px;
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: center;
}

.agenda-card-info h4 {
    font-size: 20px;
    font-weight: 400;
    margin-bottom: 5px;
}

.agenda-address {
    font-size: 15px;
    color: var(--text-muted);
    margin-bottom: 10px;
}

.agenda-datetime {
    font-size: 14px;
    color: var(--text-muted);
    margin-bottom: 14px;
}

.agenda-footer {
    display: flex;
    align-items: center;
    justify-content: space-between;
}

/* Status badges */
.badge-agendado {
    display: inline-block;
    padding: 5px 14px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 500;
    letter-spacing: 1px;
    text-transform: uppercase;
    background: rgba(224,192,151,0.15);
    color: var(--gold);
    border: 1px solid rgba(224,192,151,0.3);
}

.badge-finalizado {
    display: inline-block;
    padding: 5px 14px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 500;
    letter-spacing: 1px;
    text-transform: uppercase;
    background: rgba(39,174,96,0.15);
    color: var(--success);
    border: 1px solid rgba(39,174,96,0.3);
}

.badge-cancelado {
    display: inline-block;
    padding: 5px 14px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 500;
    letter-spacing: 1px;
    text-transform: uppercase;
    background: rgba(192,57,43,0.15);
    color: var(--danger);
    border: 1px solid rgba(192,57,43,0.3);
}

.btn-cancelar {
    background: transparent;
    border: 1px solid var(--danger);
    color: var(--danger);
    padding: 8px 18px;
    border-radius: 6px;
    font-size: 13px;
    letter-spacing: 1px;
    text-transform: uppercase;
    cursor: pointer;
    text-decoration: none;
    transition: all 0.3s;
}

.btn-cancelar:hover {
    background: var(--danger);
    color: white;
    text-decoration: none;
}

.btn-disabled {
    opacity: 0.3;
    cursor: not-allowed;
    pointer-events: none;
}
```

- [ ] **Step 2: Write home.html**

```html
{% extends 'base.html' %}
{% load static %}

{% block 'head' %}
<link rel="stylesheet" href="{% static 'plataforma/css/home.css' %}">
{% endblock %}

{% block 'titulo' %}IMOBI — Imóveis{% endblock %}

{% block 'body' %}
<div class="container" style="margin-top: 40px;">

    <div class="filter-bar">
        <h2>Imóveis Disponíveis</h2>
        <button type="button" class="btn-filtrar" data-toggle="modal" data-target="#exampleModal">
            FILTRAR
        </button>
    </div>

    <div class="imovel-grid">
        {% for imovel in imoveis %}
        <div class="card_imovel">
            <div class="card-img-wrap">
                <img class="img_capa_imovel" src="{{imovel.imagens.all.0.img.url}}">
                <span class="card-tag">{% if imovel.tipo == 'V' %}Venda{% else %}Aluguel{% endif %}</span>
            </div>
            <div class="informacoes_imoveis">
                <a class="a_none" href="{% url 'imovel' imovel.id %}"><h4 class="valor">R$ {{imovel.valor}}</h4></a>
                <p class="card-address">{{imovel.rua}}, {{imovel.cidade}}</p>
            </div>
        </div>
        {% endfor %}
    </div>

</div>

<!-- Filter Modal -->
<div class="modal fade" id="exampleModal" tabindex="-1" role="dialog" aria-labelledby="exampleModalLabel" aria-hidden="true">
  <div class="modal-dialog" role="document">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title titulo_filtrar" id="exampleModalLabel">FILTRAR</h5>
        <button type="button" class="close" data-dismiss="modal" aria-label="Close">
          <span aria-hidden="true">&times;</span>
        </button>
      </div>
      <div class="modal-body">
        <form action="{% url 'home' %}" method="GET">
          <label>Preço mínimo</label>
          <br>
          <input name="preco_minimo" class="form-control" type="number" placeholder="R$ 00">
          <br>

          <label>Preço máximo</label>
          <br>
          <input name="preco_maximo" class="form-control" type="number" placeholder="R$ 200000000">
          <br>

          <label>Cidade</label>
          <br>
          <select name="cidade" class="form-control">
            {% for cidade in cidades %}
                <option value="{{cidade.id}}">{{cidade.nome}}</option>
            {% endfor %}
          </select>
          <br>

          <label>Tipo</label>
          <br>
          <input name="tipo" type="checkbox" value="A"><label>&nbsp;Apartamento</label>
          <br>
          <input name="tipo" type="checkbox" value="C"><label>&nbsp;Casa</label>
          <br>
          <br>
          <input class="btn_filtrar_modal" type="submit" value="FILTRAR">
        </form>
      </div>
    </div>
  </div>
</div>

{% endblock %}
```

- [ ] **Step 3: Verify home page**

```bash
python manage.py runserver
```

Login and visit `/` — should show "Imóveis Disponíveis" with the filter button and empty grid (no properties yet). Add some test data via admin.

- [ ] **Step 4: Commit**

```bash
git add templates/home.html templates/static/plataforma/css/home.css
git commit -m "feat: add home template with luxury grid and filter modal"
```

---

### Task 10: Imovel Detail Template

**Files:**
- Create: `templates/imovel.html`

- [ ] **Step 1: Write imovel.html**

```html
{% extends 'base.html' %}
{% load static %}

{% block 'head' %}
<link rel="stylesheet" href="{% static 'plataforma/css/home.css' %}">
{% endblock %}

{% block 'titulo' %}IMOBI — {{imovel.rua}}{% endblock %}

{% block 'body' %}
<div class="container" style="margin-top: 40px; text-align: center;">

    <!-- Hero Carousel -->
    <div id="carouselExampleControls" class="carousel slide hero-carousel" data-ride="carousel">
        <ol class="carousel-indicators">
            {% for img in imovel.imagens.all %}
                <li data-target="#carouselExampleControls" data-slide-to="{{forloop.counter0}}" {% if forloop.first %}class="active"{% endif %}></li>
            {% endfor %}
        </ol>
        <div class="carousel-inner">
            {% for img in imovel.imagens.all %}
                <div class="carousel-item {% if forloop.first %} active {% endif %}">
                    <img class="d-block w-100" src="{{img.img.url}}" alt="Foto do imóvel">
                </div>
            {% endfor %}
        </div>
        <a class="carousel-control-prev" href="#carouselExampleControls" role="button" data-slide="prev">
            <span class="carousel-control-prev-icon" aria-hidden="true"></span>
            <span class="sr-only">Previous</span>
        </a>
        <a class="carousel-control-next" href="#carouselExampleControls" role="button" data-slide="next">
            <span class="carousel-control-next-icon" aria-hidden="true"></span>
            <span class="sr-only">Next</span>
        </a>
    </div>

    <!-- Specs Grid -->
    <div class="specs-grid">
        <div class="spec-card">
            <div class="titulo_especificacao">Valor</div>
            <p class="especificacao">R$ {{imovel.valor}}</p>
        </div>
        <div class="spec-card">
            <div class="titulo_especificacao">Quartos</div>
            <p class="especificacao">{{imovel.quartos}}</p>
        </div>
        <div class="spec-card">
            <div class="titulo_especificacao">Tamanho</div>
            <p class="especificacao">{{imovel.tamanho}}m²</p>
        </div>
        <div class="spec-card">
            <div class="titulo_especificacao">Tipo</div>
            <p class="especificacao">{% if imovel.tipo_imovel == 'A' %}Apto{% else %}Casa{% endif %}</p>
        </div>
    </div>

    <!-- Description + Action -->
    <div class="detail-section">
        <div class="detail-desc" style="text-align: left;">
            <h3>Endereço</h3>
            <p style="margin-bottom: 22px;">{{imovel.rua}}, {{imovel.cidade}}</p>
            <h3>Descrição</h3>
            <p>{{imovel.descricao}}</p>
        </div>
        <div class="detail-action">
            <h3>Interessado?</h3>
            <div class="price-big">R$ {{imovel.valor}}</div>
            <button class="btn_agendar_visita" data-toggle="modal" data-target="#exampleModal">AGENDAR VISITA</button>
        </div>
    </div>

    <!-- Suggestions -->
    <div class="sugestoes-section" style="text-align: left;">
        <h3>Talvez você se interesse por</h3>
        <div class="sugestoes-grid">
            {% for sugestao in sugestoes %}
            <div class="card_imovel">
                <div class="card-img-wrap">
                    <img class="img_capa_imovel" src="{{sugestao.imagens.all.0.img.url}}">
                    <span class="card-tag">{% if sugestao.tipo == 'V' %}Venda{% else %}Aluguel{% endif %}</span>
                </div>
                <div class="informacoes_imoveis">
                    <a class="a_none" href="{% url 'imovel' sugestao.id %}"><h4 class="valor">R$ {{sugestao.valor}}</h4></a>
                    <p class="card-address">{{sugestao.rua}}, {{sugestao.cidade}}</p>
                </div>
            </div>
            {% endfor %}
        </div>
    </div>

</div>

<!-- Schedule Visit Modal -->
<div class="modal fade" id="exampleModal" tabindex="-1" role="dialog" aria-labelledby="exampleModalLabel" aria-hidden="true">
    <div class="modal-dialog" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title titulo_filtrar" id="exampleModalLabel">Agendar visita</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>
            <div class="modal-body">
                <form action="{% url 'agendar_visitas' %}" method="POST">{% csrf_token %}
                    <label>Escolha um dia</label>
                    <select name="dia" class="form-control">
                        {% for dia in imovel.dias_visita.all %}
                            <option value="{{dia}}">{{dia}}</option>
                        {% endfor %}
                    </select>
                    <br>

                    <label>Escolha um horário</label>
                    <select name="horario" class="form-control">
                        {% for horario in imovel.horarios.all %}
                            <option value="{{horario}}">{{horario}}</option>
                        {% endfor %}
                    </select>
                    <input name="id_imovel" type="hidden" value="{{id}}">
                    <br>
                    <input class="btn_agendar" type="submit" value="AGENDAR">
                </form>
            </div>
        </div>
    </div>
</div>

{% endblock %}
```

- [ ] **Step 2: Verify detail page**

Add a property with images via admin, then visit `/imovel/<id>`.
Expected: carousel, spec cards, description, suggestions, and schedule modal all render correctly.

- [ ] **Step 3: Commit**

```bash
git add templates/imovel.html
git commit -m "feat: add imovel detail template with hero carousel and schedule modal"
```

---

### Task 11: Agendamentos Template

**Files:**
- Create: `templates/agendamentos.html`

- [ ] **Step 1: Write agendamentos.html**

```html
{% extends 'base.html' %}
{% load static %}

{% block 'head' %}
<link rel="stylesheet" href="{% static 'plataforma/css/home.css' %}">
{% endblock %}

{% block 'titulo' %}IMOBI — Agendamentos{% endblock %}

{% block 'body' %}
<div class="container" style="margin-top: 40px;">

    <h2 style="font-size: 38px; font-weight: 300; margin-bottom: 35px;">Meus Agendamentos</h2>

    <div class="agenda-grid">
        {% for visita in visitas %}
        <div class="agenda-card">
            <img class="agenda-card-img" width="160" src="{{visita.imovel.imagens.all.0.img.url}}">
            <div class="agenda-card-info">
                <h4>{{visita.imovel.rua}}</h4>
                <div class="agenda-address">{{visita.imovel.cidade}}</div>
                <div class="agenda-datetime">{{visita.dia}} — {{visita.horario}}</div>
                <div class="agenda-footer">
                    {% if visita.status == "A" %}
                        <span class="badge-agendado">Agendado</span>
                    {% endif %}

                    {% if visita.status == "F" %}
                        <span class="badge-finalizado">Finalizado</span>
                    {% endif %}

                    {% if visita.status == "C" %}
                        <span class="badge-cancelado">Cancelado</span>
                    {% endif %}

                    {% if visita.status == "A" %}
                        <a href="{% url 'cancelar_agendamento' visita.id %}" class="btn-cancelar">CANCELAR</a>
                    {% else %}
                        <a href="#" class="btn-cancelar btn-disabled">CANCELAR</a>
                    {% endif %}
                </div>
            </div>
        </div>
        {% endfor %}
    </div>

</div>
{% endblock %}
```

- [ ] **Step 2: Verify agendamentos page**

Schedule a visit via a property detail page, then visit `/agendamentos`.
Expected: appointment cards showing with correct status badges and cancel button.

- [ ] **Step 3: Commit**

```bash
git add templates/agendamentos.html
git commit -m "feat: add agendamentos template with luxury status cards"
```

---

### Task 12: Final Integration & Smoke Test

**Files:**
- No new files — verification only

- [ ] **Step 1: Run full migration check**

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py check
```

Expected: no new migrations, no issues.

- [ ] **Step 2: Full flow smoke test**

1. Visit `/auth/cadastro/` — register a new user
2. Visit `/auth/logar/` — login
3. Verify navbar appears with IMOBI logo, links
4. Visit `/` — see property grid (add properties via admin first)
5. Click FILTRAR — modal opens with form
6. Click a property → detail page with carousel, specs, description
7. Click AGENDAR VISITA → modal, schedule a visit
8. Visit `/agendamentos` → see the appointment card
9. Click CANCELAR → status changes to Cancelado
10. Click Sair → logged out, redirected to login

- [ ] **Step 3: Final commit**

```bash
git add -A
git commit -m "feat: complete IMOBI platform — luxury real estate app"
```
