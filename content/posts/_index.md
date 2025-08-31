---
title: "Posts"
type: posts
---

# Publications

Découvrez nos analyses approfondies des grands enjeux de société.

## Nos sections

### 📁 Dossiers
Analyses thématiques approfondies sur les sujets d'actualité.
[Voir tous les dossiers →](/publications/dossiers/)

### 📄 Analyses  
Réflexions détaillées et décryptages d'experts.
[Voir toutes les analyses →](/publications/analyses/)

### ⚡ Brèves
Actualités et points de vue sur les événements récents.
[Voir toutes les brèves →](/publications/breves/)

---

## Dernières publications

<!-- Hugo listera automatiquement les contenus ici si la configuration est correcte -->

<!--more-->

{{ define "main" }}
  <main class="container">
    <h1>{{ .Title }}</h1>

    {{/* 1) Affiche le contenu de _index.md */}}
    {{ with .Content }}
      <article class="prose">{{ . }}</article>
    {{ end }}

    {{/* 2) Récupère TOUTES les pages de la section et de ses sous-sections */}}
    {{ $all := .RegularPagesRecursive }}

    {{ if gt (len $all) 0 }}
      <h2>Dernières publications</h2>

      {{/* Variante A : profiter du rendu « résumé » du thème si dispo */}}
      {{ if templates.Exists "_default/summary.html" }}
        {{ range $all.ByDate.Reverse }}
          {{ .Render "summary" }}
        {{ end }}
      {{ else }}
      {{/* Variante B : rendu autonome, plus verbeux */}}
        {{ range $all.ByDate.Reverse }}
          <div class="post-item">
            <h3><a href="{{ .RelPermalink }}">{{ .Title }}</a></h3>
            <small>
              📅 {{ .Date | time.Format "2006-01-02" }}
              · ⏱️ {{ .ReadingTime }} min
              · {{ .WordCount }} mots
            </small>
            <p>{{ with .Description }}{{ . }}{{ else }}{{ .Summary }}{{ end }}</p>
          </div>
        {{ end }}
      {{ end }}
    {{ else }}
      <p>Aucune publication trouvée.</p>
    {{ end }}
  </main>
{{ end }}
