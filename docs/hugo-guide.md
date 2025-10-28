# Р СѓРєРѕРІРѕРґСЃС‚РІРѕ РїРѕ Hugo

## Р§С‚Рѕ С‚Р°РєРѕРµ Hugo

Hugo - СЌС‚Рѕ Р±С‹СЃС‚СЂС‹Р№ Рё СЃРѕРІСЂРµРјРµРЅРЅС‹Р№ РіРµРЅРµСЂР°С‚РѕСЂ СЃС‚Р°С‚РёС‡РµСЃРєРёС… СЃР°Р№С‚РѕРІ, РЅР°РїРёСЃР°РЅРЅС‹Р№ РЅР° Go. РћРЅ РїРѕР·РІРѕР»СЏРµС‚ СЃРѕР·РґР°РІР°С‚СЊ РІРµР±-СЃР°Р№С‚С‹ РёР· Markdown С„Р°Р№Р»РѕРІ Рё С€Р°Р±Р»РѕРЅРѕРІ.

## РЈСЃС‚Р°РЅРѕРІРєР° Hugo

### Windows
`ash
# РЎ РїРѕРјРѕС‰СЊСЋ Chocolatey
choco install hugo

# РЎ РїРѕРјРѕС‰СЊСЋ Scoop
scoop install hugo

# РЎРєР°С‡Р°С‚СЊ СЃ РѕС„РёС†РёР°Р»СЊРЅРѕРіРѕ СЃР°Р№С‚Р°
# https://github.com/gohugoio/hugo/releases
`

### macOS
`ash
# РЎ РїРѕРјРѕС‰СЊСЋ Homebrew
brew install hugo
`

### Linux
`ash
# Ubuntu/Debian
sudo apt-get install hugo

# CentOS/RHEL
sudo yum install hugo
`

## РЎРѕР·РґР°РЅРёРµ РЅРѕРІРѕРіРѕ СЃР°Р№С‚Р°

`ash
# РЎРѕР·РґР°РЅРёРµ РЅРѕРІРѕРіРѕ СЃР°Р№С‚Р°
hugo new site my-website
cd my-website

# РРЅРёС†РёР°Р»РёР·Р°С†РёСЏ Git СЂРµРїРѕР·РёС‚РѕСЂРёСЏ
git init

# Р”РѕР±Р°РІР»РµРЅРёРµ С‚РµРјС‹ (РѕРїС†РёРѕРЅР°Р»СЊРЅРѕ)
git submodule add https://github.com/themes/hugo-theme-ananke.git themes/ananke

# РќР°СЃС‚СЂРѕР№РєР° С‚РµРјС‹ РІ config.toml
echo 'theme = "ananke"' >> config.toml
`

## РЎС‚СЂСѓРєС‚СѓСЂР° РїСЂРѕРµРєС‚Р° Hugo

`
my-website/
в”њв”Ђв”Ђ archetypes/          # РЁР°Р±Р»РѕРЅС‹ РґР»СЏ РЅРѕРІС‹С… СЃС‚СЂР°РЅРёС†
в”њв”Ђв”Ђ content/             # РљРѕРЅС‚РµРЅС‚ СЃР°Р№С‚Р° (Markdown С„Р°Р№Р»С‹)
в”‚   в”њв”Ђв”Ђ _index.md       # Р“Р»Р°РІРЅР°СЏ СЃС‚СЂР°РЅРёС†Р°
в”‚   в”њв”Ђв”Ђ about.md        # РЎС‚СЂР°РЅРёС†Р° "Рћ РЅР°СЃ"
в”‚   в””в”Ђв”Ђ posts/          # Р‘Р»РѕРі РїРѕСЃС‚С‹
в”њв”Ђв”Ђ data/               # Р”Р°РЅРЅС‹Рµ СЃР°Р№С‚Р° (YAML, JSON, TOML)
в”њв”Ђв”Ђ layouts/            # HTML С€Р°Р±Р»РѕРЅС‹
в”њв”Ђв”Ђ static/             # РЎС‚Р°С‚РёС‡РµСЃРєРёРµ С„Р°Р№Р»С‹ (CSS, JS, РёР·РѕР±СЂР°Р¶РµРЅРёСЏ)
в”њв”Ђв”Ђ themes/             # РўРµРјС‹
в”њв”Ђв”Ђ config.toml         # РљРѕРЅС„РёРіСѓСЂР°С†РёСЏ СЃР°Р№С‚Р°
в””в”Ђв”Ђ public/             # РЎРіРµРЅРµСЂРёСЂРѕРІР°РЅРЅС‹Р№ СЃР°Р№С‚
`

## РљРѕРЅС„РёРіСѓСЂР°С†РёСЏ

### config.toml
`	oml
baseURL = "https://example.com"
languageCode = "ru"
title = "РњРѕР№ СЃР°Р№С‚"
theme = "ananke"

[params]
  author = "Р’Р°С€Рµ РёРјСЏ"
  description = "РћРїРёСЃР°РЅРёРµ СЃР°Р№С‚Р°"
  
[menu]
  [[menu.main]]
    identifier = "about"
    name = "Рћ РЅР°СЃ"
    url = "/about/"
    weight = 10
    
  [[menu.main]]
    identifier = "posts"
    name = "РџРѕСЃС‚С‹"
    url = "/posts/"
    weight = 20
`

## РЎРѕР·РґР°РЅРёРµ РєРѕРЅС‚РµРЅС‚Р°

### РЎРѕР·РґР°РЅРёРµ СЃС‚СЂР°РЅРёС†С‹
`ash
# РЎРѕР·РґР°РЅРёРµ РЅРѕРІРѕР№ СЃС‚СЂР°РЅРёС†С‹
hugo new about.md

# РЎРѕР·РґР°РЅРёРµ РїРѕСЃС‚Р° РІ Р±Р»РѕРіРµ
hugo new posts/my-first-post.md
`

### РЎС‚СЂСѓРєС‚СѓСЂР° Markdown С„Р°Р№Р»Р°
`markdown
---
title: "Р—Р°РіРѕР»РѕРІРѕРє СЃС‚СЂР°РЅРёС†С‹"
date: 2024-01-01T00:00:00Z
draft: false
description: "РћРїРёСЃР°РЅРёРµ СЃС‚СЂР°РЅРёС†С‹"
tags: ["С‚РµРі1", "С‚РµРі2"]
categories: ["РєР°С‚РµРіРѕСЂРёСЏ"]
---

# Р—Р°РіРѕР»РѕРІРѕРє

РЎРѕРґРµСЂР¶РёРјРѕРµ СЃС‚СЂР°РЅРёС†С‹ РІ Markdown.
`

### Front Matter РїР°СЂР°РјРµС‚СЂС‹
`yaml
---
title: "Р—Р°РіРѕР»РѕРІРѕРє"
date: 2024-01-01T00:00:00Z
draft: false                    # Р§РµСЂРЅРѕРІРёРє (true/false)
description: "РћРїРёСЃР°РЅРёРµ"
tags: ["С‚РµРі1", "С‚РµРі2"]
categories: ["РєР°С‚РµРіРѕСЂРёСЏ"]
weight: 10                      # Р’РµСЃ РґР»СЏ СЃРѕСЂС‚РёСЂРѕРІРєРё
slug: "custom-url"             # РџРѕР»СЊР·РѕРІР°С‚РµР»СЊСЃРєРёР№ URL
featured_image: "image.jpg"     # РР·РѕР±СЂР°Р¶РµРЅРёРµ
---
`

## РЁР°Р±Р»РѕРЅС‹ Рё С‚РµРјС‹

### РСЃРїРѕР»СЊР·РѕРІР°РЅРёРµ С‚РµРј
`ash
# РџРѕРёСЃРє С‚РµРј
# https://themes.gohugo.io/

# Р”РѕР±Р°РІР»РµРЅРёРµ С‚РµРјС‹
git submodule add https://github.com/theme-author/theme-name.git themes/theme-name

# РќР°СЃС‚СЂРѕР№РєР° С‚РµРјС‹
echo 'theme = "theme-name"' >> config.toml
`

### РЎРѕР·РґР°РЅРёРµ СЃРѕР±СЃС‚РІРµРЅРЅС‹С… С€Р°Р±Р»РѕРЅРѕРІ
`html
<!-- layouts/_default/baseof.html -->
<!DOCTYPE html>
<html lang="{{ .Site.LanguageCode }}">
<head>
    <meta charset="UTF-8">
    <title>{{ .Title }} - {{ .Site.Title }}</title>
    <link rel="stylesheet" href="{{ "css/style.css" | relURL }}">
</head>
<body>
    <header>
        <nav>
            {{ range .Site.Menus.main }}
                <a href="{{ .URL }}">{{ .Name }}</a>
            {{ end }}
        </nav>
    </header>
    
    <main>
        {{ block "main" . }}{{ end }}
    </main>
    
    <footer>
        <p>&copy; {{ now.Format "2006" }} {{ .Site.Title }}</p>
    </footer>
</body>
</html>
`

## РљРѕРјР°РЅРґС‹ Hugo

### Р Р°Р·СЂР°Р±РѕС‚РєР°
`ash
# Р—Р°РїСѓСЃРє Р»РѕРєР°Р»СЊРЅРѕРіРѕ СЃРµСЂРІРµСЂР°
hugo server

# Р—Р°РїСѓСЃРє СЃ Р°РІС‚РѕРјР°С‚РёС‡РµСЃРєРёРј РѕР±РЅРѕРІР»РµРЅРёРµРј
hugo server -D

# Р—Р°РїСѓСЃРє РЅР° РѕРїСЂРµРґРµР»РµРЅРЅРѕРј РїРѕСЂС‚Сѓ
hugo server -p 8080
`

### РЎР±РѕСЂРєР°
`ash
# РЎР±РѕСЂРєР° СЃР°Р№С‚Р°
hugo

# РЎР±РѕСЂРєР° СЃ РІРєР»СЋС‡РµРЅРёРµРј С‡РµСЂРЅРѕРІРёРєРѕРІ
hugo -D

# РЎР±РѕСЂРєР° РґР»СЏ РїСЂРѕРґР°РєС€РµРЅР°
hugo --minify
`

### РЈС‚РёР»РёС‚С‹
`ash
# РЎРѕР·РґР°РЅРёРµ РЅРѕРІРѕРіРѕ РєРѕРЅС‚РµРЅС‚Р°
hugo new section/page.md

# РЎРїРёСЃРѕРє РІСЃРµС… СЃС‚СЂР°РЅРёС†
hugo list all

# РџСЂРѕРІРµСЂРєР° РєРѕРЅС„РёРіСѓСЂР°С†РёРё
hugo config
`

## РџРѕР»РµР·РЅС‹Рµ С„СѓРЅРєС†РёРё

### РљРѕСЂРѕС‚РєРёРµ РєРѕРґС‹ (Shortcodes)
`html
<!-- layouts/shortcodes/youtube.html -->
<div class="youtube-container">
    <iframe 
        width="560" 
        height="315" 
        src="https://www.youtube.com/embed/{{ .Get "id" }}" 
        frameborder="0" 
        allowfullscreen>
    </iframe>
</div>
`

РСЃРїРѕР»СЊР·РѕРІР°РЅРёРµ:
`markdown
{{< youtube id="dQw4w9WgXcQ" >}}
`

### РџР°СЂС‚РёР°Р»С‹ (Partials)
`html
<!-- layouts/partials/header.html -->
<header class="site-header">
    <h1><a href="{{ .Site.BaseURL }}">{{ .Site.Title }}</a></h1>
    <nav>
        {{ range .Site.Menus.main }}
            <a href="{{ .URL }}">{{ .Name }}</a>
        {{ end }}
    </nav>
</header>
`

РСЃРїРѕР»СЊР·РѕРІР°РЅРёРµ РІ С€Р°Р±Р»РѕРЅРµ:
`html
{{ partial "header.html" . }}
`

### Р¤СѓРЅРєС†РёРё Рё С„РёР»СЊС‚СЂС‹
`html
<!-- РџРѕР»СѓС‡РµРЅРёРµ РІСЃРµС… РїРѕСЃС‚РѕРІ -->
{{ range .Site.RegularPages }}
    <article>
        <h2><a href="{{ .Permalink }}">{{ .Title }}</a></h2>
        <p>{{ .Summary }}</p>
        <time>{{ .Date.Format "2006-01-02" }}</time>
    </article>
{{ end }}

<!-- Р¤РёР»СЊС‚СЂР°С†РёСЏ РїРѕ С‚РµРіР°Рј -->
{{ range where .Site.RegularPages "Params.tags" "intersect" (slice "hugo") }}
    <!-- РџРѕСЃС‚С‹ СЃ С‚РµРіРѕРј "hugo" -->
{{ end }}
`

## РћРїС‚РёРјРёР·Р°С†РёСЏ

### РњРёРЅРёС„РёРєР°С†РёСЏ
`	oml
# config.toml
[minify]
  disableHTML = false
  disableCSS = false
  disableJS = false
`

### РЎР¶Р°С‚РёРµ РёР·РѕР±СЂР°Р¶РµРЅРёР№
`ash
# РЈСЃС‚Р°РЅРѕРІРєР° ImageMagick
# РСЃРїРѕР»СЊР·РѕРІР°РЅРёРµ РІ С€Р°Р±Р»РѕРЅР°С…
{{  := .Resources.GetMatch "*.jpg" }}
{{  := .Resize "800x600" }}
<img src="{{ .RelPermalink }}" alt="{{ .Title }}">
`

### РљСЌС€РёСЂРѕРІР°РЅРёРµ
`	oml
# config.toml
[caches]
  [caches.images]
    dir = ":resourceDir/_gen/images"
    maxAge = -1
`

## Р Р°Р·РІРµСЂС‚С‹РІР°РЅРёРµ

### GitHub Pages
`ash
# РЎРѕР·РґР°РЅРёРµ СЃРєСЂРёРїС‚Р° СЂР°Р·РІРµСЂС‚С‹РІР°РЅРёСЏ
# deploy.sh
#!/bin/bash

echo "Deploying to GitHub Pages..."

# РЎР±РѕСЂРєР° СЃР°Р№С‚Р°
hugo

# РџРµСЂРµС…РѕРґ РІ РїР°РїРєСѓ public
cd public

# РРЅРёС†РёР°Р»РёР·Р°С†РёСЏ Git
git init
git add .
git commit -m "Deploy to GitHub Pages"

# Р”РѕР±Р°РІР»РµРЅРёРµ СѓРґР°Р»РµРЅРЅРѕРіРѕ СЂРµРїРѕР·РёС‚РѕСЂРёСЏ
git remote add origin https://github.com/username/username.github.io.git

# РћС‚РїСЂР°РІРєР°
git push -f origin main

echo "Deployment complete!"
`

### Netlify
`	oml
# netlify.toml
[build]
  publish = "public"
  command = "hugo --minify"

[build.environment]
  HUGO_VERSION = "0.120.0"
  HUGO_ENV = "production"
`

### Vercel
`json
{
  "builds": [
    {
      "src": "package.json",
      "use": "@vercel/static-build",
      "config": {
        "distDir": "public"
      }
    }
  ]
}
`

## РџРѕР»РµР·РЅС‹Рµ РїР»Р°РіРёРЅС‹

### РџРѕРёСЃРє
`html
<!-- layouts/partials/search.html -->
<div class="search-container">
    <input type="text" id="search-input" placeholder="РџРѕРёСЃРє...">
    <div id="search-results"></div>
</div>

<script>
// РџСЂРѕСЃС‚РѕР№ РїРѕРёСЃРє РїРѕ СЃРѕРґРµСЂР¶РёРјРѕРјСѓ
const searchInput = document.getElementById('search-input');
const searchResults = document.getElementById('search-results');

searchInput.addEventListener('input', function() {
    const query = this.value.toLowerCase();
    // Р›РѕРіРёРєР° РїРѕРёСЃРєР°
});
</script>
`

### РљРѕРјРјРµРЅС‚Р°СЂРёРё
`html
<!-- layouts/partials/comments.html -->
<div id="disqus_thread"></div>
<script>
var disqus_config = function () {
    this.page.url = '{{ .Permalink }}';
    this.page.identifier = '{{ .File.UniqueID }}';
};
</script>
`

## РЎРѕРІРµС‚С‹ Рё Р»СѓС‡С€РёРµ РїСЂР°РєС‚РёРєРё

### РћСЂРіР°РЅРёР·Р°С†РёСЏ РєРѕРЅС‚РµРЅС‚Р°
1. **РСЃРїРѕР»СЊР·СѓР№С‚Рµ Р»РѕРіРёС‡РµСЃРєСѓСЋ СЃС‚СЂСѓРєС‚СѓСЂСѓ РїР°РїРѕРє**
2. **Р“СЂСѓРїРїРёСЂСѓР№С‚Рµ СЃРІСЏР·Р°РЅРЅС‹Р№ РєРѕРЅС‚РµРЅС‚**
3. **РСЃРїРѕР»СЊР·СѓР№С‚Рµ С‚РµРіРё Рё РєР°С‚РµРіРѕСЂРёРё**
4. **РЎРѕР·РґР°РІР°Р№С‚Рµ РёРЅРґРµРєСЃРЅС‹Рµ СЃС‚СЂР°РЅРёС†С‹**

### РџСЂРѕРёР·РІРѕРґРёС‚РµР»СЊРЅРѕСЃС‚СЊ
1. **РћРїС‚РёРјРёР·РёСЂСѓР№С‚Рµ РёР·РѕР±СЂР°Р¶РµРЅРёСЏ**
2. **РСЃРїРѕР»СЊР·СѓР№С‚Рµ РјРёРЅРёС„РёРєР°С†РёСЋ**
3. **РќР°СЃС‚СЂРѕР№С‚Рµ РєСЌС€РёСЂРѕРІР°РЅРёРµ**
4. **РЈРґР°Р»СЏР№С‚Рµ РЅРµРёСЃРїРѕР»СЊР·СѓРµРјС‹Рµ С„Р°Р№Р»С‹**

### SEO
1. **РќР°СЃС‚СЂРѕР№С‚Рµ РјРµС‚Р°-С‚РµРіРё**
2. **РЎРѕР·РґР°Р№С‚Рµ РєР°СЂС‚Сѓ СЃР°Р№С‚Р°**
3. **РСЃРїРѕР»СЊР·СѓР№С‚Рµ СЃРµРјР°РЅС‚РёС‡РµСЃРєРёРµ URL**
4. **Р”РѕР±Р°РІСЊС‚Рµ СЃС‚СЂСѓРєС‚СѓСЂРёСЂРѕРІР°РЅРЅС‹Рµ РґР°РЅРЅС‹Рµ**

## Р—Р°РєР»СЋС‡РµРЅРёРµ

Hugo - СЌС‚Рѕ РјРѕС‰РЅС‹Р№ РёРЅСЃС‚СЂСѓРјРµРЅС‚ РґР»СЏ СЃРѕР·РґР°РЅРёСЏ СЃС‚Р°С‚РёС‡РµСЃРєРёС… СЃР°Р№С‚РѕРІ. РћРЅ РѕСЃРѕР±РµРЅРЅРѕ РїРѕР»РµР·РµРЅ РґР»СЏ Р±Р»РѕРіРѕРІ, РґРѕРєСѓРјРµРЅС‚Р°С†РёРё Рё РєРѕСЂРїРѕСЂР°С‚РёРІРЅС‹С… СЃР°Р№С‚РѕРІ. РќР°С‡РЅРёС‚Рµ СЃ РїСЂРѕСЃС‚РѕР№ С‚РµРјС‹, РёР·СѓС‡РёС‚Рµ РѕСЃРЅРѕРІС‹, Р° Р·Р°С‚РµРј СЃРѕР·РґР°РІР°Р№С‚Рµ СЃРѕР±СЃС‚РІРµРЅРЅС‹Рµ С€Р°Р±Р»РѕРЅС‹.
