## Debian, Ubuntu a jiné linuxy s APT

Vytvořte soubor `/etc/apt/sources.list.d/fks.list` s obsahem

    deb http://download.opensuse.org/repositories/home:/mkoutny:/fykos/<distro>/ ./

kde `<distro>` je kód vaší distribuce dle následující tabulky (pokud
není v tabulce, vyberte ideově nejbližší, je to ale zatím celkem jedno)

| Distribuce              | Kód            |
|-------------------------|----------------|
| Debian 8.0              | Debian\_8.0    |
| Debian 9.0              | Debian\_9.0    |
| Ubuntu 16.04 a deriváty | xUbuntu\_16.04 |
| Ubuntu 16.10 a deriváty | xUbuntu\_16.10 |
| Ubuntu 17.04 a deriváty | xUbuntu\_17.04 |

Tedy např.

    deb http://download.opensuse.org/repositories/home:/mkoutny:/fykos/Debian_9.0/ ./

a mezi důvěryhodné klíče přidejte [GPG klíč projektu
repozitáře](https://build.opensuse.org/projects/home:mkoutny:fykos/public_key)

    sudo apt-key add <soubor-klíče>

A nakonec obnovte APT cache

    sudo apt-get update

### BFU

Stačí vám jen TeXová makra

    sudo apt-get install fks-tex-base

### TeXař, poweruser

Abyste mohli překládat pomocí `make`

    sudo apt-get install fks-buildtools

### Vývojář maker

Popsáno na [stránce o vývoji a nasazování](/spolecne/texani/deployment).

## Linux bez APT

### BFU

1.  stáhněte si makra ([download](makra2/download))
2.  adresář `texmf` uložte do `~/texmf` (pokud tam už něco máte, jste
    jistě dostatečně zdatní, abyste nová makra přidali)
3.  spusťte `mktexlsr ~/texmf`

### TeXař, poweruser

Makra si instalujte stejně jako BFU, ale k tomu jsou třeba ještě některé
nástroje:

-   FKS skripty: <https://github.com/fykosak/fks-scripts.git>
    -   **Poznámka:** Patrně bude třeba si přenastavit \~spousty cest,
        jelikož skripty předpokládájí cesty po instalaci Deb balíčku.
-   Šablony pro FKS skripty:
    <https://github.com/fykosak/fks-templates.git>
-   utility: metapost, make, Gnuplot.
-   tranzitivní uzávěr této množiny LaTeXových balíků:
    -   amsmath, amssymb, booktabs, caption, changepage, dcolumn,
        etoolbox, fancyhdr, fontspec, graphicx, hypcap, hyperref,
        ifthen, multirow, optional, paralist, polyglossia, rotating,
        tabularx, upgreek, wrapfig, xltxtra.

### Vývojář maker

Popsáno na [stránce o vývoji a nasazování](/spolecne/texani/deployment).

## Windows s MiKTeXem

Popis instalace pro MiKTeX na Windows:

1.  pokud máte MiKTeX 2.9, [aktualizujte
    jej](#miktex_29_neni_mozny_preklad_ani_testovaciho_souboru) (2.8 je
    v pořádku) FIXME Tahle informace je již zastaralá.

<!-- -->

        * V kombinaci Windows 10 + MikTeX 2.9 je update potřeba.  --- //[[mirekhanzelka@gmail.com|Miroslav Hanzelka]] 2015/09/22 15:09//
    - z [[https://github.com/fykosak/fks-texmf|GitHubu]] si stáhněte složku ''texmf''
    - uložte ji na dobře známé místo (''%home%\texmf'', pro budoucí aktualizace)
    - spusťte Start->MiKTeX->Maintenance (Admin)->Settings
    - jděte na záložku 'Roots' a přidejte tam cestu k ''%home%\texmf''
    - MiKTeX už zbytek zajistí sám

# Test správného nainstalování

V oblíbeném editoru (anebo ve Texworks apod.) vytvořte následující
soubor (v utf-8) a přeložte jej pomocí XeLaTeXu.

``` latex
\documentclass[fykos]{fksbatch}

\setcounter{year}{25}
\setcounter{batch}{1}

\begin{document}
\maketitle
\problemsheading
Ahoj světe! $\pi = 3$
\end{document}
```

Správně se zobrazí torzo série, nadpis zadání úloh s obrázky a nezadaným
datem uzávěrky. Matematické pí je vysázeno svisle.

FIXME Aktuálně se zobrazí chyba, že nelze načíst soubor
`../signatures.tex`. Upravit tento example.

1.  stačí stisknout enter a vysází se to--- *[Erik
    Hendrych](erik.hendrych@seznam.cz) 2014/10/18 23:20*

## Troubleshooting

V případě problémů pište na [tex@fykos.cz](tex@fykos.cz).