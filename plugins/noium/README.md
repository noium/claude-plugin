# Noium for Claude

[English](#english) · [Lietuviškai](#lietuviškai)

## English

Connect Claude to Noium, the accounting automation software for firms. Ask in your
own words about your clients, their messages, missing documents, invoices,
documents and payables. Claude answers from your Noium data and sees only what
your Noium account can see.

### What it adds

- **The Noium connection** (`https://mcp.noium.com/mcp`), with your usual Noium sign-in.
- **Ready-made routines:**
  - **Morning check** — `/noium:morning-check [since]`: new client messages, and
    which clients are waiting for a reply.
  - **Missing documents** — `/noium:missing-documents [client] [month]`: what
    clients still owe, with an offer to send reminders.
  - **Client overview** — `/noium:client-overview <client>`: one client's
    messages, invoices, documents, missing documents and payables on one page.
- **Guidance** so Claude names clients rather than codes, answers in your
  language, and never sends anything without your yes.

You do not need the commands: asking "anything new from clients this morning?"
works too.

### Getting started

1. Install the plugin. In Claude Code:
   `/plugin install noium --marketplace noium/claude-plugin`
   For Claude desktop, see the [repository README](../../README.md).
2. The first time Claude uses Noium, a Noium sign-in window opens. Sign in as
   usual. If you belong to more than one organization, pick the one to work with.
3. Ask something you can check: "Which clients do I have in Noium?"

One connection works with one organization at a time. To switch, disconnect
Noium and connect it again, choosing the other organization.

**Connected Noium by hand before?** If you added Noium as a custom connector
(and a "Noium" project with pasted instructions), remove that custom connector
after installing the plugin, so Claude does not see Noium twice. The project
instructions are no longer needed.

### Safety and privacy

- Nothing is sent or created without your clear yes. Before every message,
  invoice or reminder, Claude shows exactly what will happen and who it goes to.
- The plugin itself holds no data and no passwords. It only connects Claude to
  the Noium server, and Noium's usual access rules decide what you can see.

## Lietuviškai

Prijunkite Claude prie Noium – apskaitos automatizavimo programos buhalterinės
apskaitos įmonėms. Savais žodžiais klauskite apie savo klientus, jų žinutes, trūkstamus
dokumentus, sąskaitas faktūras, dokumentus ir mokėjimus. Claude atsako pagal jūsų
Noium duomenis ir mato tik tai, ką gali matyti jūsų Noium paskyra.

### Ką jis prideda

- **Noium jungtį** (`https://mcp.noium.com/mcp`) su įprastu Noium prisijungimu.
- **Paruoštas užduotis:**
  - **Rytinė apžvalga** – `/noium:morning-check [nuo kada]`: naujos klientų
    žinutės ir kurie klientai laukia atsakymo.
  - **Trūkstami dokumentai** – `/noium:missing-documents [klientas] [mėnuo]`: ko
    klientai dar nepateikė, su pasiūlymu išsiųsti priminimus.
  - **Kliento apžvalga** – `/noium:client-overview <klientas>`: vieno kliento
    žinutės, sąskaitos, dokumentai, trūkstami dokumentai ir mokėjimai viename puslapyje.
- **Nurodymus**, kad Claude vadintų klientus pavadinimais, o ne kodais, atsakytų jūsų
  kalba ir niekada nieko nesiųstų be jūsų sutikimo.

Komandų žinoti nebūtina: paklausus „Ar šįryt yra kas naujo iš klientų?“ irgi veiks.

### Pradžia

1. Įdiekite papildinį. Claude Code:
   `/plugin install noium --marketplace noium/claude-plugin`
   Claude darbalaukio programai žr. [saugyklos README](../../README.md).
2. Kai Claude pirmą kartą kreipsis į Noium, atsidarys Noium prisijungimo langas.
   Prisijunkite kaip visada. Jei priklausote daugiau nei vienai organizacijai,
   pasirinkite tą, su kuria dirbsite.
3. Paklauskite to, ką galite patikrinti: „Kokius klientus turiu Noium sistemoje?“

Viena jungtis veikia su viena organizacija vienu metu. Norėdami pakeisti,
atjunkite Noium ir prijunkite iš naujo, pasirinkę kitą organizaciją.

**Anksčiau prijungėte Noium rankiniu būdu?** Jei pridėjote Noium kaip individualią
jungtį (custom connector) ir „Noium“ projektą su įklijuotais nurodymais, įdiegę
papildinį tą jungtį pašalinkite, kad Claude nematytų Noium du kartus. Projekto
nurodymų nebereikia.

### Saugumas ir privatumas

- Be jūsų aiškaus „taip“ nieko nesiunčiama ir nesukuriama. Prieš kiekvieną
  žinutę, sąskaitą ar priminimą Claude parodo, kas tiksliai įvyks ir kam tai bus išsiųsta.
- Pats papildinys nesaugo jokių duomenų ir slaptažodžių. Jis tik sujungia Claude
  su Noium serveriu, o ką galite matyti, lemia įprastos Noium prieigos taisyklės.
