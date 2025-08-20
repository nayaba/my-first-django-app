<h1>
  <span class="prefix">Django Basics</span>
  <span class="headline">Pages, Templates & Nav (No Database)</span>
</h1>

## About

In this lesson, we make a very simple Django site with multiple pages—**Home**, **About**, and **FAQ**—using **templates**, **URL routes**, and a **shared navbar**. We will **not** use models or the database. This is perfect as a first step and a foundation for a future “Smart FAQ” module.

## Content

| Lesson                                                              | Skills                                                  |
| ------------------------------------------------------------------- | ------------------------------------------------------- |
| [Setup](./setup/README.md)                                          | Create project, app, virtual environment                |
| [Concepts](./concepts/README.md)                                    | URLs ↔ views ↔ templates; template blocks; static files |
| [Microlesson 01 — Base Layout & Navbar](./microlesson-01/README.md) | `base.html`, `{% block %}`, `{% static %}`, navbar      |
| [Microlesson 02 — Pages & Passing Data](./microlesson-02/README.md) | Home, About, FAQ; loop data into template               |
| **Total content**                                                   |                                                         |

## Internal

### Prerequisites

* Terminal basics (cd, mkdir)
* Python + Pipenv installed
* Very basic HTML/CSS

### Resources

✏️ [Instructor Guide](./internal-resources/instructor-guide.md)
🎥 [Video Hub](./internal-resources/video-hub.md)
🏗️ [Release Notes](./internal-resources/release-notes.md)

---

# setup/README.md

<h1>
  <span class="headline">Pages, Templates & Nav</span>
  <span class="subhead">Setup</span>
</h1>

> We follow the same conventions as **Cat Collector**: `pipenv`, `main_app`, `templates`, `static`, and named routes.

## 1) Create project folder

Open Terminal and go to your lectures folder:

```bash
cd ~/code/ga/lectures
```

Create and clone a new GitHub repo (name suggestion): `django-first-pages`:

```bash
git clone https://github.com/<your-username>/django-first-pages.git
cd django-first-pages
```

## 2) Virtual environment + Django

```bash
pipenv install django
pipenv shell
```

## 3) Start the Django project

```bash
django-admin startproject pages_project .
```

Open in VS Code:

```bash
code .
```

## 4) Create the main app and register it

```bash
python3 manage.py startapp main_app
```

Edit `pages_project/settings.py` → add `'main_app'` in `INSTALLED_APPS` (above contrib apps is fine):

```python
INSTALLED_APPS = [
    'main_app',
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]
```

## 5) Wire the app URLs

Create `main_app/urls.py`:

```bash
touch main_app/urls.py
```

In `pages_project/urls.py`, include the app routes:

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('main_app.urls')),  # mount main_app at root
]
```

Create a starter in `main_app/urls.py`:

```python
from django.urls import path
from . import views

urlpatterns = [
    # routes soon
]
```

## 6) Run the server (test)

```bash
python3 manage.py runserver
```

You should see the Django welcome page at `http://127.0.0.1:8000/`.

Stop the server with `CTRL + C` when needed.

---

# concepts/README.md

<h1>
  <span class="headline">Pages, Templates & Nav</span>
  <span class="subhead">Concepts</span>
</h1>

**Learning objective:** By the end, we connect **URLs → Views → Templates**, use **template inheritance**, and serve **static CSS**.

* **URL route**: Matches a path like `/faq/`.
* **View function**: Python function that receives the request and returns a response.
* **Template**: HTML file with Django Template Language (DTL) to inject data.

> 💡 Like Express: *route → controller → view*. In Django, we call the controller a **view**.

**Key DTL features we use:**

* `{% extends 'base.html' %}`, `{% block content %}{% endblock %}`
* `{% load static %}` for CSS/images
* `{{ variable }}` to print values
* `{% for item in list %}...{% endfor %}` loops
* `{% if %}...{% endif %}` conditionals
* `{% url 'route-name' %}` to build links (safer than hardcoding `/faq/`)

---

# microlesson-01/README.md

<h1>
  <span class="headline">Pages, Templates & Nav</span>
  <span class="subhead">Microlesson 01 — Base Layout & Navbar</span>
</h1>

**Learning objective:** Build a shared **base layout**, add a **navbar**, and serve **static CSS** (no DB).

## 1) Templates folder + base.html

```bash
mkdir -p main_app/templates
touch main_app/templates/base.html
```

`base.html`:

```html
{% load static %}
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
    <link rel="shortcut icon" type="image/png" href="{% static 'images/splash.svg' %}"/>
    <title>First Django Pages</title>
    <link rel="stylesheet" href="{% static 'css/base.css' %}">
    {% block head %}{% endblock %}
  </head>
  <body>
    <header>
      <div class="header-logo-container">
        <a href="{% url 'home' %}">
          <img src="{% static 'images/logotype.svg' %}" alt="Site Logo"/>
        </a>
      </div>
      <nav>
        <ul>
          <li><a href="{% url 'home' %}">Home</a></li>
          <li><a href="{% url 'about' %}">About</a></li>
          <li><a href="{% url 'faq' %}">FAQ</a></li>
        </ul>
      </nav>
    </header>
    <main>
      {% block content %}{% endblock %}
    </main>
  </body>
</html>
```

## 2) Static folders + basic CSS + placeholder images

```bash
mkdir -p main_app/static/css main_app/static/images
touch main_app/static/css/base.css
```

`base.css` (keep it light and readable):

```css
:root { font-size: 62.5%; }

body {
  margin: 0;
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif;
  color: #111;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  --nav-bg: rgba(104, 197, 248, 0.9);
  --borders: #2474f8 solid 2px;
  --font-xl: 2.4rem;
  --font-reg: 1.6rem;
}

header {
  width: 100%;
  background: var(--nav-bg);
  border-bottom: var(--borders);
  display: flex;
  align-items: center;
  padding: 8px 12px;
  gap: 12px;
}

.header-logo-container img { height: 32px; }

nav ul { list-style: none; display: flex; gap: 12px; margin: 0; padding: 0; }
nav a { text-decoration: none; color: #111; font-weight: 600; }
nav a:hover { text-decoration: underline; }

main { width: 100%; max-width: 900px; margin: 24px auto; padding: 0 12px; }
.page-header h1 { font-size: var(--font-xl); margin: 0 0 8px; }
.page-content { font-size: var(--font-reg); }
```

> You can place any simple SVGs in `main_app/static/images/` (e.g., `logotype.svg`, `splash.svg`). If missing, remove the `<img>` tags for now.

## 3) Named routes and starter views

`main_app/urls.py`:

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),        # /
    path('about/', views.about, name='about'),# /about/
    path('faq/', views.faq, name='faq'),      # /faq/
]
```

`main_app/views.py`:

```python
from django.shortcuts import render

def home(request):
    return render(request, 'home.html')  # template next

def about(request):
    return render(request, 'about.html')

def faq(request):
    # will pass data later in Microlesson 02
    return render(request, 'faq.html')
```

## 4) Create page templates

```bash
touch main_app/templates/home.html
touch main_app/templates/about.html
touch main_app/templates/faq.html
```

`home.html`:

```html
{% extends 'base.html' %}
{% block content %}
<section class="page-header">
  <h1>Welcome</h1>
</section>
<p class="page-content">
  This simple site shows how Django connects URLs, views, and templates.
  In the next lesson, we will pass real data to the FAQ page.
</p>
{% endblock %}
```

`about.html`:

```html
{% extends 'base.html' %}
{% block content %}
<section class="page-header">
  <h1>About</h1>
</section>
<p class="page-content">
  This demo is for beginner engineers in Bahrain. We use simple language and business-friendly examples (e.g., bank, clinic, and corporate support pages).
</p>
{% endblock %}
```

`faq.html` (static for now):

```html
{% extends 'base.html' %}
{% block content %}
<section class="page-header">
  <h1>FAQ</h1>
</section>
<p class="page-content">Frequently asked questions will appear here.</p>
{% endblock %}
```

Run the server and click the navbar links:

```bash
python3 manage.py runserver
```

> If CSS doesn’t show after adding new static files, hard refresh: `Cmd+Shift+R` (macOS) or `Ctrl+Shift+R` (Windows/Linux).

---

# microlesson-02/README.md

<h1>
  <span class="headline">Pages, Templates & Nav</span>
  <span class="subhead">Microlesson 02 — Pages & Passing Data</span>
</h1>

**Learning objective:** Render dynamic data in a template **without** a database. We simulate FAQ items (like a future Smart FAQ).

## 1) Add data in the view

Open `main_app/views.py` and update `faq`:

```python
from django.shortcuts import render

def home(request):
    context = {"page_title": "Home"}
    return render(request, 'home.html', context)

def about(request):
    context = {"page_title": "About"}
    return render(request, 'about.html', context)

def faq(request):
    faqs = [
        {
            "q": "What are your support hours?",
            "a": "Sunday–Thursday, 9:00–17:00 Bahrain time."
        },
        {
            "q": "How can I reset my password?",
            "a": "Click “Forgot Password” on the sign-in page. We will send a secure link to your email."
        },
        {
            "q": "Where is your main office?",
            "a": "Manama, Bahrain. For visits, please book an appointment."
        },
    ]
    context = {
        "page_title": "FAQ",
        "faqs": faqs
    }
    return render(request, 'faq.html', context)
```

> This simulates a future database query. For now, it’s a simple Python list.

## 2) Loop through data in the template

Replace `faq.html`:

```html
{% extends 'base.html' %}
{% block content %}
<section class="page-header">
  <h1>{{ page_title }}</h1>
</section>

<section class="page-content">
  {% if faqs %}
    <ul>
      {% for item in faqs %}
        <li>
          <strong>{{ item.q }}</strong><br/>
          <span>{{ item.a }}</span>
        </li>
      {% endfor %}
    </ul>
  {% else %}
    <p>No questions yet.</p>
  {% endif %}
</section>
{% endblock %}
```

> We used `{{ page_title }}` to show how to pass simple values too.

## 3) Optional: Page-specific CSS

Create:

```bash
mkdir -p main_app/static/css/pages
touch main_app/static/css/pages/faq.css
```

Add:

```css
/* static/css/pages/faq.css */
.page-content ul { padding-left: 18px; }
.page-content li { margin: 10px 0; }
.page-content strong { display: inline-block; margin-bottom: 2px; }
```

In `faq.html` head block:

```html
{% extends 'base.html' %}
{% load static %}
{% block head %}
<link rel="stylesheet" href="{% static 'css/pages/faq.css' %}">
{% endblock %}
{% block content %}
<!-- same content as above -->
{% endblock %}
```

Refresh `/faq/` and confirm the list renders correctly.

---

## 🎓 You Do: Add a “Contact” page (no forms yet)

* Route: `contact/` (name it `'contact'`)
* View: pass `page_title = "Contact"`
* Template: extend `base.html`, show a short paragraph with a placeholder email like `support@example.com`

---

# internal-resources/instructor-guide.md

* Keep language simple for ESL learners.
* Use local examples (Bahrain timing, Manama location).
* Avoid culture-sensitive pitfalls (no alcohol, no dogs; cats are OK).
* Emphasize **named routes** and `{% url %}` usage.
* If students get a “TemplateDoesNotExist” error: check template path `main_app/templates/...` and spelling.
* If static files don’t update: hard refresh or restart server.

---

# internal-resources/video-hub.md

* Short clips:

  1. URL → View → Template (3–5 min)
  2. Template inheritance (3–5 min)
  3. Passing context (3–5 min)

---

# internal-resources/release-notes.md

* v1.0: Initial “first pages” module (no DB).

---

## Next Steps

In the next lesson, we can **convert the FAQ into a Smart FAQ**:

* Keep the same routes and templates.
* Replace the hardcoded list with data from a model or an API.
* (Optional) Add a small admin page to manage FAQs later.
