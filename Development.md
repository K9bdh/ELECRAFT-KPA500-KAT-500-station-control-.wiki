# Development

Station Web uses the **Python standard library only** (3.11+). Please include tests with changes.

## Layout

| Path | Contents |
|---|---|
| `station_web/` | The web server, sign-in, control hub, configuration, setup, Kasa power and static page files |
| `station_web/flex/` | FLEX-6000 bridges, transmit interlock, meters and the read-only probe |
| `kpa500_remote/` | KPA500 Remote protocol, client, alarms, view model and simulator |
| `kat500_remote/` | KAT500 Remote protocol, client, tune logic, view model and simulator |
| `tests/` | Unit and simulated-integration tests, including Kasa and FLEX simulators |
| `*.bat`, `*.command` | Windows and Mac launchers |

## Run the tests

```sh
python3 -m unittest discover -s tests -t .
```

## Run against simulators

```sh
python3 -m kpa500_remote.simulator --port 14626 --demo-meters
python3 -m kat500_remote.simulator --port 14627
python3 -m station_web serve --config my-test.json   # point my-test.json at the simulators
```

A simulator proves only that the program agrees with our model of the device. Behaviour on real hardware must be checked on real hardware and reported as such.

## Ground rules

- **Clean-room.** Use public documentation, observed network traffic and your own design. Never decompile, disassemble or paraphrase vendor programs.
- **The device is the truth.** The page shows what the station reports; a user action is only a request.
- **No transmit, Operate or tune without operator intent.** Nothing keys, operates or tunes from a timer, reconnect, status update or retry. These actions need confirmation enforced in server code.
- **Validate input at the boundary.** Malformed data from any server, plug or browser must never crash, hang or be acted on.
- **A bug fix comes with a regression test.**

## Version

The version lives in `station_web/__init__.py` (`__version__`) and is shown by `python3 -m station_web --help`.

## Licence

MIT. See [LICENSE](https://github.com/K9bdh/ELECRAFT-KPA500-KAT-500-station-control-/blob/main/LICENSE).
