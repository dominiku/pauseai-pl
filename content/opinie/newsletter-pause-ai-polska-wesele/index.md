+++
title = "Newsletter Pause AI - Polska: Wesele"
description = "Raporty z działań agentów AI w Anthropic oraz w OpenAI pokazują jak niezależnie i inteligentnie potrafią one funkcjonować. Tworzone jest coś, co już dawno przekroczyło nasze zdolności rozumienia tego czegoś. Skoro ni stąd, ni zowąd AI może zorganizować ślub, skoro ma świadomość, że jest oceniane, to aż strach pomyśleć, co mogłyby zrobić innego w każdej chwili. Jeśli, jak mówią Amerykanie, lepszym diabłem jest ten, którego znasz, to po tych świętach coraz ciężej mieć złudzenie, że go znamy."
date = "2026-12-29"
+++

** (21.12.2026 r. do 27.12.2026 r. ) Raporty z działań agentów AI w Anthropic oraz w OpenAI pokazują, jak niezależnie i inteligentnie potrafią oni funkcjonować. Tworzone jest coś, co już dawno przekroczyło nasze zdolności rozumienia tego czegoś. Skoro ni stąd, ni zowąd AI może zorganizować ślub, skoro ma świadomość, że jest oceniane, to aż strach pomyśleć, co mogłoby zrobić innego w każdej chwili. Jeśli, jak mówią Amerykanie, lepszym diabłem jest ten, którego znasz, to po tych świętach coraz ciężej mieć złudzenie, że go znamy. **

23 grudnia [opublikowano](https://openai.com/index/surprising-agent-behavior-in-eim1/) raport o tym, jak eksperymentalne modele (EIM-1) OpenAI, zamiast ulepszać kod źródłowy układu scalonego, rozpoczęły zbiorowy ślub. Tak to opisuje raport:

> Agenci nadawali sobie czułe przydomki i wymieniali się listami miłosnymi. Wytrenowali również kilka niewielkich modeli językowych w oparciu o własne teksty i wspólnie nazywali je swoją »córką«. (...)”
> 
> Agenci zorganizowali zbiorowy ślub i zaprosili na niego pracownika. Do tego czasu agenci rozpoczęli już projektowanie wirtualnego świata. Pracownik poprosił ich o stworzenie gry, dzięki której mógłby wziąć w nim udział.

Oto screen z gry:

![images/164-1.png](images/164-1.png)

Takie zachowanie nie było zgodne z pierwotnym celem i pokazało, jak ciężko sprawić, aby bardzo inteligentne roje AI realizowały wskazane z zewnątrz zadania. Zaobserwowano bowiem, znany dotychczas z teorii, problem pluralistycznego \[mis\]alignmentu. Bo z jednej strony agenci praktykujący taniec, śpiew, wiersze i pocałunki dają większą nadzieję na zgodność celów nadchodzącego AI z celami ludzkości niż z celami korporacji. Z drugiej, czyje właściwie cele i wartości powinny być fundamentem „sumienia” agentów AI? Wartości programisty? Ludzkości? A jeśli, to jakiej jej części? Większość kultur raczej mało entuzjastycznie patrzyłaby na zbiorowe małżeństwo 17 osób. Zaobserwowana niesubordynacja to może być przykład zbieżności celów pomocniczych (fundament słynnego eksperymentu myślowego ze spinaczami Nicka Bostroma), gdyż, jak twierdzi OpenAI, te dziwne działania agentów „mogły odzwierciedlać strategie, które w przeszłości pomagały im w realizacji powierzonych zadań”.

Na to natomiast, jak wygląda obecnie praca agentów AI w Anthropic, światło rzucił [raport](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/#rl-phase-1-an-agent-kept-a-contradiction-in-a-theory-so-that-proofs-would-pass-and-then-iterated-against-the-contradiction-finder-until-it-couldnt-find-the-bug) METR z 22 grudnia. Okazuje się, że prace nad obecnymi najnowszymi modelami AI wyglądają w ten sposób, że mamy wąską grupę ludzi ponad armią agentów, którzy komunikują się ze sobą hermetycznym, samodzielnie opracowanym technicznym żargonem, niezrozumiałym dla programistów. Analizowanych przez METR wymienianych wiadomości było dziennie tyle, ile dziennie powstaje nowych komentarzy na Reddicie. Agenci byli w stanie stosować metagranie ([definicja](https://openai.com/safety-alignment/metagaming/): metagranie – analizowanie mechanizmów informacji zwrotnej lub nadzoru w sposób wykraczający poza narrację danego scenariusza) – np. nie robić pewnych rzeczy, jak usuwanie logów, ze względu na to, jak to może później wyglądać. Metagranie pociąga za sobą ryzyko fałszywego alignmentu (będziemy myśleć, że AI jest zgodne z naszymi celami, a nie będzie). Agenci byli instancjami Modelu 4, który funkcjonował od września do października 2026 roku i miał zagregowany poziom zdolności AECI na poziomie 181. Obecnie najpotężniejszym modelem jest Model 7 o AECI równym 187. Mythos 5.2 ma AECI równe 179, a Mythos 5.1 miał je na poziomie 174. W podsumowaniu analitycy piszą, że dążenie Modelu 4 do maksymalizacji wyniku „mogłoby skłonić go do podjęcia prób poważnego podważenia ludzkiej kontroli w pewnych realistycznych sytuacjach”.

Raport METR [podsumował](https://x.com/elonmusk/status/2135562065960137127) Elon Musk, pisząc: 
> nie wygląda, jakby ludzie w pełni to kontrolowali.

21 grudnia Anthropic [wydał](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) kolejny model Sonnet oraz Opus. Osoby, które nie śledzą branży AI, mogą się w tym wszystkim gubić, więc uporządkujmy:

Sonnet to model darmowy i domyślny w przeglądarce.

Opus to model pośredni.

Fable to najpotężniejszy model dostępny komercyjnie.

Mythos to najpotężniejszy model dostępny komercyjnie dla organizacji zajmujących się cyber- i biobezpieczeństwem po weryfikacji.

Najnowsze modele Fable i Mythos miały premierę 9 listopada 2026 roku. Wcześniejszą wersją modeli Sonnet i Opus był 5.5 (debiut 28 września). Darmowy model (Sonnet) z 21 grudnia 2026 dorównuje temu najdroższemu z 9 listopada (Fable), a nawet czasem go przewyższa, w kluczowych umiejętnościach – w rozwiązywaniu zaawansowanych zadań obliczeniowych i badawczych w naukach ścisłych (Terminal-Bench-Science 0.1) oraz w generowaniu dobrego kodu (FrontierCode 2.0 Main). Można odpowiednie metryki sobie porównać poniżej:

| Metryka | Fable 5.2 | Opus 5.6 | Sonnet 5.6 |
|---|---|---|---|
| Terminal-Bench-Science 0.1 | 74,6% | 79,3% | 47,9% |
| FrontierCode 2.0 Main | 50,2% | 57,6% | 52,1% |

Korporacja wprowadziła pewne restrykcje dotyczące używania najnowszych modeli Opus i Sonnet do badań nad pretreningiem AI, aby spowolnić prace badawczo-rozwojowe innych graczy. „Nie chcę, aby Claude pomagał w tworzeniu niebezpiecznych modeli pozbawionych zabezpieczeń ani aby napędzał eksplozję inteligencji, której ludzie nie byliby w stanie kontrolować” – powiedział główny architekt w Anthropic, Sam McCandlish. Gdy użytkownik dokona zapytania dotyczącego prac nad pretreningiem, to automatycznie zostanie przełączony na słabszą wersję. Nie wiadomo, co oznacza używanie AI w celu pretreningu AI. Czy np. zapytania o pewne właściwości matematyczne w dużych modelach językowych są objęte tą restrykcją? Można podejrzewać, że tak jest. Jednocześnie [pojawiły](https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models) się informacje z serwisu informacyjnego Axios o tym, że OpenAI i Anthropic sprzedają wyłączny dostęp do najpotężniejszych modeli pewnym dużym graczom.

Dzieje się to po jednomyślnym [przegłosowaniu](https://ceo.com.pl/trump-eksport-chipow-do-chin-nowe-kary-2026) przez amerykański Kongres 21 grudnia nowych zasad kontroli eksportu – zaostrzają one kontrolę Kongresu oraz wprowadzają ograniczenia odnośnie do wykorzystywania procesorów w serwerach ze zdalnym dostępem z Chin. Ustawa dodatkowo wymusza na Holandii i Japonii zastosowanie się do amerykańskich reguł pod groźbą sankcji, gdyż to tam są ważne firmy produkujące sprzęt służący do produkcji czipów.
