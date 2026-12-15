# Noium plugins for Claude

[English](#english) · [Lietuviškai](#lietuviškai)

## English

This repository is a Claude plugin marketplace with one plugin, **Noium**. It
connects Claude to [Noium](https://noium.com) so accountants can ask about their
clients, messages, missing documents, invoices and payables, and run ready-made
routines. See [the plugin's README](plugins/noium/README.md) for what it does.

### Install in Claude desktop

1. Open **Customize → Plugins** and choose to add a marketplace.
2. Enter `noium/claude-plugin`.
3. Find **Noium** in the list and install it.

The menus are renamed from time to time; if you do not see *Plugins*, look in the
same place for *Browse plugins* or *Marketplaces*. On a Team or Enterprise plan,
the workspace owner can add it once for everyone.

If you added Noium earlier as a custom connector, remove that custom connector
after installing the plugin, so Claude does not see Noium twice.

### Install in Claude Code

```
/plugin install noium --marketplace noium/claude-plugin
```

On Claude Code older than 2.1.275, use two steps:
`/plugin marketplace add noium/claude-plugin`, then `/plugin install noium@noium`.
To get a newer version later, run in a terminal
`claude plugin marketplace update noium`, then `claude plugin update noium@noium`,
and restart Claude Code.

### For maintainers

- The marketplace is `.claude-plugin/marketplace.json`; the plugin lives in
  `plugins/noium/`.
- Raise `version` in `plugins/noium/.claude-plugin/plugin.json` with every change,
  so installed copies update.
- Check before merging:
  `claude plugin validate . --strict` and
  `claude plugin validate plugins/noium --profile directory`.

## Lietuviškai

Ši saugykla yra Claude papildinių katalogas su vienu papildiniu – **Noium**. Jis
sujungia Claude su [Noium](https://noium.com), kad buhalteriai galėtų klausti apie
savo klientus, žinutes, trūkstamus dokumentus, sąskaitas ir mokėjimus bei naudotis
paruoštomis užduotimis. Ką jis daro, rasite [papildinio README](plugins/noium/README.md).

### Įdiegimas Claude darbalaukio programoje

1. Atidarykite **Customize → Plugins** ir pasirinkite pridėti katalogą (marketplace).
2. Įveskite `noium/claude-plugin`.
3. Sąraše raskite **Noium** ir įdiekite.

Meniu kartais pervadinami – jei nematote *Plugins*, toje pačioje vietoje
ieškokite *Browse plugins* arba *Marketplaces*. Jei turite Team arba Enterprise
planą, darbo srities savininkas gali jį pridėti vieną kartą visiems.

Jei anksčiau pridėjote Noium kaip individualią jungtį (custom connector), įdiegę
papildinį tą jungtį pašalinkite, kad Claude nematytų Noium du kartus.

### Įdiegimas į Claude Code

```
/plugin install noium --marketplace noium/claude-plugin
```

Claude Code versijose, senesnėse nei 2.1.275, – dviem žingsniais:
`/plugin marketplace add noium/claude-plugin`, tada `/plugin install noium@noium`.
Norėdami vėliau atnaujinti, terminale paleiskite
`claude plugin marketplace update noium`, tada `claude plugin update noium@noium`,
ir iš naujo paleiskite Claude Code.

### Prižiūrėtojams

- Katalogas yra `.claude-plugin/marketplace.json`, papildinys – aplanke
  `plugins/noium/`.
- Po kiekvieno pakeitimo padidinkite `version` faile
  `plugins/noium/.claude-plugin/plugin.json`, kad įdiegtos kopijos atsinaujintų.
- Prieš sujungdami patikrinkite:
  `claude plugin validate . --strict` ir
  `claude plugin validate plugins/noium --profile directory`.
