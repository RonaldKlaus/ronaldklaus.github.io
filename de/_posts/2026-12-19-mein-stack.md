---
layout: merged-post
title: Mein Stack für Merged und warum ich ihn gewählt habe
description: 'Rails 8, Hotwire, Postgres und fly.io in Frankfurt, ganz ohne Node: mit diesem Stack baue ich Merged, und das sind meine Gründe.'
excerpt: 'Rails 8, Hotwire, Postgres und fly.io in Frankfurt, ganz ohne Node: mit diesem Stack baue ich Merged, und das sind meine Gründe.'
excerpt_separator: ''
date: 2026-12-19 22:20:56 +0100
author: ronald-klaus
ai_assisted: true
reviewed_by: Ronald Klaus
image: "/assets/blog/mein-stack/gemini-generated-image-8hg50l8hg50l8hg5.webp"
image_ai_generated: true
lang: de
permalink: "/de/blog/mein-stack/"
faq:
- question: Reicht eine einzige Maschine für eine Web-App?
  answer: Für den Anfang ja. Eine kleine Maschine trägt App, Jobs und Cache, solange die Last überschaubar ist. Wächst sie, kann ich Jobs auf eine eigene Maschine verlegen.
- question: Ist Rails ohne Node noch zeitgemäß?
  answer: Seit Rails 7 ist importmap der Standard für neue Apps. Für Oberflächen, die vor allem vom Server kommen, reicht das völlig.
- question: Warum nicht einfach ein Hoster mit allem inklusive?
  answer: Ich wollte die Region selbst wählen und die Datenbank-Rollen für Row-Level-Security selbst festlegen. Das geht bei fly.io, ohne dass ich einen eigenen Server betreue.
---

{% raw %}
Merged läuft auf Ruby on Rails 8 mit Hotwire, PostgreSQL und einer einzigen Maschine bei fly.io in Frankfurt. Node, npm und eine separate JavaScript-App gibt es nicht. Mein Leitgedanke dabei: so wenig bewegliche Teile wie möglich, damit ich als Einzelner neben meinen anderen Apps den Überblick behalte. Hier erkläre ich, was ich gewählt habe und warum.

![Techstack zu Merged: Rails, PostgreSQL, fly.io](/assets/blog/mein-stack/gemini-generated-image-8hg50l8hg50l8hg5.webp "ai-generated")

## Warum Rails 8 mit Hotwire?

Ich liebe Ruby, und ich liebe Rails. Vor der KI war es wichtig, sich in einer Sprache wohlzufühlen und sie gut lesen und schreiben zu können. Vielleicht bin ich nostalgisch, aber das möchte ich nicht missen, auch wenn es mit dem richtigen KI-Setup immer unwichtiger wird.

Außerdem bringt Rails fast alles mit, was eine Web-App braucht: Datenbank, Mails, Hintergrundjobs, Caching. Mit Rails 8 laufen Jobs, Cache und Websockets über Solid Queue, Solid Cache und Solid Cable direkt in der Datenbank. Ich brauche also weder Redis noch einen zweiten Server.

Für die Oberfläche nutze ich Hotwire, also Turbo und Stimulus. Die Seiten werden auf dem Server gebaut, kleine Stimulus-Controller übernehmen das Interaktive. Eine eigene Frontend-App mit React wäre für Merged mehr Aufwand als Nutzen.

## Warum kein Node?

JavaScript-Pakete lade ich über [importmap-rails](https://github.com/rails/importmap-rails) direkt in den Browser. Es gibt kein `package.json`, keinen Build-Schritt und keine Abhängigkeitsbäume mit Hunderten Paketen. Selbst der Editor von Merged, der auf TipTap aufbaut, läuft so.

Ganz ohne Stolpersteine ging das nicht. Bei TipTap musste ich alle Pakete auf dieselbe Version festlegen, und eine Datei musste ich von Hand ergänzen. Ein Test passt seitdem darauf auf. Trotzdem ist mir das lieber als eine zweite Werkzeugkette, die ich pflegen muss.

## Warum PostgreSQL mit Row-Level-Security?

In Merged arbeiten mehrere Menschen in eigenen Arbeitsbereichen. Ihre Artikel dürfen nie bei jemand anderem auftauchen. Deshalb sichere ich das doppelt ab: in Rails mit `acts_as_tenant` und zusätzlich in der Datenbank mit Row-Level-Security. Selbst wenn im Code einmal ein Filter fehlt, gibt PostgreSQL keine fremden Daten heraus. Ein Test prüft genau das.

## Warum fly.io in Frankfurt?

Merged läuft auf einer Maschine in Frankfurt, mit Fly Managed Postgres und einem Volume für Bilder. Die Hintergrundjobs laufen im selben Prozess wie die App. Das ist günstig, einfach zu überblicken, und die Daten bleiben in der EU. Einen eigenen Server mit Updates und Backups wollte ich nicht betreuen.

## Wie entwickle ich?

Ich entwickle auf meinem Mac, mit Claude Code als Partner. Jedes Feature beginnt mit einer Beschreibung, danach kläre ich offene Fragen, bevor Code entsteht. Dann folgen Tests, Umsetzung und ein eigenes Review. Erst wenn alle Prüfungen lokal grün sind, geht eine Änderung auf `main` und wird automatisch ausgeliefert.

Ein paar kleine Entscheidungen zeigen, wie ich denke:

- **Schrift selbst gehostet:** Inter liegt auf meinem Server, nicht bei Google Fonts. So fließen keine Daten an Dritte.
- **Keine Passwörter:** Anmelden geht per Link in der E-Mail oder mit GitHub.
- **Texte zweisprachig:** Jeder Text der Oberfläche steht auf Deutsch und Englisch in eigenen Dateien, ein Werkzeug prüft, dass keiner fehlt.

## Was würde ich heute anders machen?

Bisher nicht viel. Am meisten Zeit hat mich gekostet, Row-Level-Security sauber mit Hintergrundjobs und Callbacks zusammenzubringen. Wer eine kleine App ohne mehrere Kund:innen baut, braucht das nicht. Für Merged war es mir die Mühe wert.

Warum ich Merged überhaupt gebaut habe, steht in [Warum ich Merged gebaut habe](/de/blog/warum-ich-merged-gebaut-habe/).

## Häufige Fragen

<!-- faq -->

### Reicht eine einzige Maschine für eine Web-App?

Für den Anfang ja. Eine kleine Maschine trägt App, Jobs und Cache, solange die Last überschaubar ist. Wächst sie, kann ich Jobs auf eine eigene Maschine verlegen.

### Ist Rails ohne Node noch zeitgemäß?

Seit Rails 7 ist importmap der Standard für neue Apps. Für Oberflächen, die vor allem vom Server kommen, reicht das völlig.

### Warum nicht einfach ein Hoster mit allem inklusive?

Ich wollte die Region selbst wählen und die Datenbank-Rollen für Row-Level-Security selbst festlegen. Das geht bei fly.io, ohne dass ich einen eigenen Server betreue.

<!-- /faq -->
{% endraw %}
