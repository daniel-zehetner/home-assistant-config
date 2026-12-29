# Home Assistant Configuration

YAML for a Home Assistant instance. Use the `home-assistant` MCP server for live state (entities, automations, scripts, traces, logs, KNX); this file only covers what that and the code don't tell you.

## The repo is not what HA runs

- Only automations and dashboards have a push path. Editing `scripts/`, `helpers/`, `knx/` or `templates.yaml` changes nothing on the instance by itself.
- Helpers and scripts live in HA's `.storage/`. `helpers/` and `scripts/` are documentation mirrors, so `input_boolean/reload` or `script/reload` won't create anything from them.
- `scripts/` uses the dump format of `fetch_scripts.py` (`<id>: {config: {...}}`), not HA's script YAML.
- `helpers/` has stale kreis-numbered IDs (`bewaesserung_kreis_N_*`). Live entities are zone-named (`bewasserung_<zone>_aktiv` / `_dauer`, scripts `bewaesserung_<zone>_manuell`), and the master switch is `input_boolean.bewasserung_aktiv_master`. Use the zone names for new zones.

## Deploying

```bash
python3 -m deployment.skill push-automations   # push automations/ via REST, then reload
python3 -m deployment.skill validate           # checks the config on the HA server, not your local files
python3 push_dashboard.py dashboards/haussteuerung.yaml haus-steuerung "Haussteuerung" [--check]
```

- `python3 -m deployment.skill deploy` runs `git add -A`, commits and **pushes to `origin main`** before syncing automations. Run it only when a push is wanted, or pass `--skip-git`.
- `--check` catches YAML errors and shows the diff to live, not card schema errors (those only show in the browser).
- `buttons` footer rows in entities cards need an `entity` on every button, even with only `tap_action`.
- API URL and token are in `.env` (`HOME_ASSISTANT_URL`, `HOME_ASSISTANT_API_KEY`). Never print or commit them; other secrets go in `secrets.yaml` with `!secret`.

## Creating helpers and scripts

- Helpers: WebSocket `input_boolean/create` / `input_number/create` (see `push_dashboard.py` for the connection). The ID is derived from the name (`ä`→`a`, spaces→`_`, lowercase).
- Scripts: `POST $HOME_ASSISTANT_URL/config/script/config/<script_id>`. The WebSocket `script/config` command is read-only.
- A new irrigation zone also needs its mirrors in `helpers/` and `scripts/bewaesserung.yaml`, and a card in `dashboards/haussteuerung.yaml`.

## Irrigation

Scripts drive valves with `knx.send` (`type: "1.001"`, payload 1/0, address `4/1/N`), not `switch.turn_on`. `script.bewaesserung_programm` calls the per-zone `_manuell` scripts in turn; only the two garage zones run in parallel.

## KNX

- Group addresses: `0/0` cover step, `0/1` cover move, `0/2` cover groups, `0/3` cover position status, `0/4` cover position set, `1/2` Glastaster text banners, `1/3` temperatures, `2/0`, `2/1`, `2/3` light commands, `2/2` light status, `3/*` gate, `4/*` irrigation.
- Don't set `position_state_address` on group covers: their status addresses never send, so HA would show "unknown" instead of the assumed state.
- Open TODOs: cover travel times are unmeasured placeholders; climate setpoint addresses are missing from the ETS export.

## Pool (Aseko ASIN AQUA Salt NET)

- Integration is the fork `daniel-zehetner/home-assistant-aseko-local`, installed as a HACS custom repository.
- It reads the controller's local TCP stream: the USR-K6 bridge (`192.168.178.81`) has its Remote Server set to the HA host, port `47524`.
- The controller speaks the v8 text protocol, not the ≤7.x binary one. The field indices in `aseko_decoder_v8.py` are confirmed against real behaviour.
