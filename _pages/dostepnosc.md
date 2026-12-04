---
layout: page
title: "Deklaracja dostępności"
description: "Deklaracja dostępności strony My School of English: status zgodności z WCAG 2.2 AA, znane ograniczenia i kontakt w sprawie barier."
keywords: deklaracja dostępności, WCAG, dostępność strony, My School of English, Bytom
permalink: /dostepnosc.html
redirect_from: /dostepnosc
type: WebPage
date: "2026-12-02 12:00:00"
breadcrumbs:
  - url: /
    title: "My School Of English"
    type: AboutPage
  - url: page.url
    title: page.title
    type: WebPage
---

{%- assign facebook_url = site.organization.same_as | where_exp: "url", "url contains 'facebook.com'" | first -%}
{%- assign instagram_url = site.organization.same_as | where_exp: "url", "url contains 'instagram.com'" | first -%}

<section class="ms-section ms-section--subtle" markdown="1">
<div class="ms-container" markdown="1">
<div class="ms-statement" markdown="1">

Niniejsza deklaracja dotyczy strony internetowej myschoolofenglish.pl, prowadzonej przez <span lang="en">My School of English</span> Małgorzata Bachanek. Chcemy, aby nasza strona była dostępna i przyjazna dla każdego użytkownika.

## Podejmowane działania

Aby zapewnić dostępność strony, <span lang="en">My School of English</span> Małgorzata Bachanek:

- określiła cele i odpowiedzialność w zakresie dostępności,
- stosuje formalne metody kontroli jakości dostępności.

## Status zgodności

Wytyczne <span lang="en">[Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/)</span> (dokument w języku angielskim) określają wymagania, których spełnienie poprawia dostępność treści dla osób z niepełnosprawnościami. Wyróżniają trzy poziomy zgodności: A, AA i AAA.

Strona <span lang="en">My School of English</span> jest częściowo zgodna z WCAG 2.2 na poziomie AA. Częściowa zgodność oznacza, że niektóre elementy treści nie spełniają w pełni tego standardu.

## Kontakt w sprawie dostępności

Zachęcamy do zgłaszania uwag dotyczących dostępności strony. Jeśli napotkasz barierę, daj nam znać:

- telefon: [505 099 321](tel:+48505099321)
- e-mail: [mbachanek.myschool@gmail.com](mailto:mbachanek.myschool@gmail.com)
- adres: ul. Moniuszki 20, 41-902 Bytom
- [Facebook]({{ facebook_url }})
- [Instagram]({{ instagram_url }})

Staramy się odpowiedzieć na zgłoszenie w ciągu 5–7 dni roboczych.

## Specyfikacja techniczna

Dostępność strony opiera się na poniższych technologiach, które muszą działać razem z przeglądarką oraz technologiami asystującymi i wtyczkami zainstalowanymi na urządzeniu użytkownika:

- HTML,
- WAI-ARIA,
- CSS,
- JavaScript.

Na tych technologiach opiera się zgodność strony z przyjętym standardem.

## Znane ograniczenia

Mimo starań mogą występować ograniczenia dostępności. Poniżej opisujemy te, które znamy. Jeśli zauważysz inny problem, skontaktuj się z nami.

1. **Dokumenty PDF na stronie [Standardy ochrony](/standardy-ochrony.html)** (pełna wersja, wersja skrócona i załączniki): mogą nie być w pełni dostępne. Przygotował je zewnętrzny dostawca, a ich dostępność nie została sprawdzona.
2. **Mapa Google na stronie [Kontakt](/kontakt.html)**: to treść zewnętrzna. Adres, telefon i e-mail podajemy także tekstem obok mapy.

## Sposób oceny

Dostępność strony została oceniona w ramach samooceny.

## Zatwierdzenie i data

Deklarację zatwierdziła Małgorzata Bachanek, założycielka i lektorka <span lang="en">My School of English</span>.

Deklaracja została sporządzona 2 grudnia 2026 r. za pomocą narzędzia <span lang="en">[W3C Accessibility Statement Generator Tool](https://www.w3.org/WAI/planning/statements/)</span>.

</div>
</div>
</section>
