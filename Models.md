# Models

All types are in the `gsi` namespace and are available through `#include <cs2-gsi>`. An empty optional means a value was unavailable. Zero and false can both be valid readings. For categorical fields, `UNKNOWN` represents an unrecognized value. See [Callbacks](Callbacks) for when each event is delivered.

## Reading a snapshot

### `Snapshot`

One decoded GSI update. Check each optional section before accessing it. In a normal player feed, observer sections such as the roster or grenade collection can be absent.

```cpp
struct Snapshot {
    std::optional<Provider> provider;
    std::optional<Map> map;
    std::optional<CurrentRound> round;
    std::optional<Player> player;
    std::optional<Roster> all_players;
    std::optional<Bomb> bomb;
    std::optional<PhaseCountdown> phase_countdown;
    std::optional<Grenades> grenades;
};
```

### `Provider`

Identifies the local game client. Its Steam ID identifies the sender even when the client spectates another player.

```cpp
struct Provider {
    std::optional<std::string> name;
    std::optional<int> app_id;
    std::optional<int> version;
    std::optional<SteamId> steam_id;
    std::optional<UnixTime> timestamp;
};
```

### `SteamId`

SteamID64 stored as text. Supports equality and ordering for lookups in the roster.

```cpp
struct SteamId {
    std::string value;
};
```

### `UnixTime`

Provider timestamp with one-second resolution.

```cpp
using UnixTime = std::chrono::time_point<std::chrono::system_clock, std::chrono::seconds>;
```

### `Seconds`

Fractional seconds. Use .count() for the numeric value.

```cpp
using Seconds = std::chrono::duration<double>;
```

## Maps and rounds

### `Map`

Map name, mode, phase, team totals, and completed rounds. The live counter starts at zero. Round-history keys start at one.

```cpp
struct Map {
    std::optional<std::string> name;
    std::optional<GameMode> mode;
    std::optional<MapPhase> phase;
    std::optional<int> current_round;
    std::optional<int> num_matches_to_win_series;
    std::map<Team, TeamScore> teams;
    std::map<int, Round> round_wins;
};
```

### `TeamScore`

Score and series information for one side. Look it up in the map by team.

```cpp
struct TeamScore {
    std::optional<int> score;
    std::optional<int> consecutive_round_losses;
    std::optional<int> timeouts_remaining;
    std::optional<int> matches_won_this_series;
    std::optional<std::string> name;
};
```

### `CurrentRound`

Live round phase, winning side, and bomb status when supplied.

```cpp
struct CurrentRound {
    std::optional<RoundPhase> phase;
    std::optional<Team> winning_team;
    std::optional<RoundBombStatus> bomb;
};
```

### `Round`

Historical result for one completed round. For example, ct_win_time yields Team::CT and WinMethod::TIMEOUT.

```cpp
struct Round {
    int number{};
    std::optional<Team> winning_team;
    std::optional<WinMethod> win_method;
};
```

## Players and weapons

### `Player`

The observed player. While spectating, this can be a teammate. Compare its Steam ID with the provider ID to identify the local player.

```cpp
struct Player {
    std::optional<SteamId> steam_id;
    std::optional<std::string> name, clan;
    std::optional<Team> team;
    std::optional<Activity> activity;
    std::optional<int> observer_slot;
    std::optional<PlayerState> state;
    std::optional<MatchStats> match_stats;
    std::optional<Inventory> weapons;
    std::optional<Position> position;
    std::optional<Direction> forward;
};
```

### `PlayerState`

Current health, protection, economy, effects, and round counters. health_c4_preview carries the optional integer reported by CS2. Equipment flags can be absent.

```cpp
struct PlayerState {
    std::optional<int> health, armor;
    std::optional<bool> helmet, defuse_kit;
    std::optional<int> money, equipment_value;
    std::optional<int> flashed, smoked, burning;
    std::optional<int> round_kills, round_headshot_kills;
    std::optional<int> health_c4_preview;
};
```

### `MatchStats`

Cumulative scoreboard totals for one player. Multiple kills can accumulate between snapshots.

```cpp
struct MatchStats {
    std::optional<int> kills, deaths, assists, mvps, score;
};
```

### `Weapon`

One inventory entry. Ammo fields can be absent, for example on a knife.

```cpp
struct Weapon {
    std::optional<std::string> name, paintkit;
    std::optional<WeaponType> type;
    std::optional<WeaponState> state;
    std::optional<int> ammo_clip, ammo_clip_max, ammo_reserve;
};
```

### `Inventory`

Indexes weapons by the numeric suffix of weapon_N. The weapon occupying a slot can change.

```cpp
using Inventory = std::map<int, Weapon>;
```

### `Roster`

Observer roster indexed by player Steam ID.

```cpp
using Roster = std::map<SteamId, Player>;
```

## Observer data

### `Bomb`

Observer bomb state, associated player ID, position, and countdown when available.

```cpp
struct Bomb {
    std::optional<BombState> state;
    std::optional<SteamId> player;
    std::optional<Position> position;
    std::optional<Seconds> countdown;
};
```

### `PhaseCountdown`

Observer phase and time remaining in that phase.

```cpp
struct PhaseCountdown {
    std::optional<CountdownPhase> phase;
    std::optional<Seconds> remaining;
};
```

### `Grenade`

One observed grenade entity. Flame entries give named positions when supplied.

```cpp
struct Grenade {
    std::optional<GrenadeType> type;
    std::optional<SteamId> owner;
    std::optional<Position> position;
    std::optional<Velocity> velocity;
    std::optional<Seconds> lifetime, effect_time;
    std::map<std::string, Position> flames;
};
```

### `Grenades`

Collection indexed by the entity identifier sent by CS2.

```cpp
using Grenades = std::map<std::string, Grenade>;
```

### `Position`

World coordinates.

```cpp
struct Position {
    double x{}, y{}, z{};
};
```

### `Direction`

Facing vector.

```cpp
struct Direction {
    double x{}, y{}, z{};
};
```

### `Velocity`

Motion vector.

```cpp
struct Velocity {
    double x{}, y{}, z{};
};
```

## Listener configuration and errors

### `ListenerOptions`

Pass to the Listener constructor. The default port is 3000, authentication is disabled with an empty token, and config discovery is enabled. Set game_directory to supply a path explicitly.

```cpp
struct ListenerOptions {
    int port = 3000;
    std::string auth_token;
    bool auto_create_config = true;
    std::optional<std::filesystem::path> game_directory;
};
```

### `ListenerError`

Delivered to on_error with an error category and diagnostic text.

```cpp
struct ListenerError {
    ErrorKind kind; std::string message;
};
```

## Enumerations

Use scoped names such as `gsi::MapPhase::LIVE`. Premier reported `COMPETITIVE` in the recorded match. Both `wingman` and `scrimcomp2v2` decode to `WINGMAN`.

| Enum | Values |
|---|---|
| `MapPhase` | `WARMUP`, `LIVE`, `INTERMISSION`, `GAMEOVER`, `UNKNOWN` |
| `RoundPhase` | `FREEZETIME`, `LIVE`, `OVER`, `UNKNOWN` |
| `Team` | `CT`, `T`, `UNKNOWN` |
| `WinMethod` | `ELIMINATION`, `DEFUSE`, `BOMB`, `TIMEOUT`, `UNKNOWN` |
| `Activity` | `MENU`, `PLAYING`, `TEXTINPUT`, `UNKNOWN` |
| `GameMode` | `COMPETITIVE`, `CASUAL`, `DEATHMATCH`, `WINGMAN`, `GUNGAMEPROGRESSIVE`, `CUSTOM`, `UNKNOWN` |
| `WeaponState` | `ACTIVE`, `HOLSTERED`, `RELOADING`, `UNKNOWN` |
| `WeaponType` | `PISTOL`, `SUBMACHINE_GUN`, `SHOTGUN`, `RIFLE`, `SNIPER_RIFLE`, `MACHINE_GUN`, `KNIFE`, `GRENADE`, `C4`, `EQUIPMENT`, `UNKNOWN` |
| `RoundBombStatus` | `PLANTED`, `DEFUSED`, `EXPLODED`, `UNKNOWN` |
| `BombState` | `CARRIED`, `DROPPED`, `PLANTING`, `PLANTED`, `DEFUSING`, `DEFUSED`, `EXPLODED`, `UNKNOWN` |
| `CountdownPhase` | `WARMUP`, `FREEZETIME`, `LIVE`, `OVER`, `BOMB`, `DEFUSE`, `PAUSED`, `TIMEOUT_CT`, `TIMEOUT_T`, `INTERMISSION`, `GAMEOVER`, `UNKNOWN` |
| `GrenadeType` | `SMOKE`, `FLASHBANG`, `HE`, `DECOY`, `MOLOTOV`, `INCENDIARY`, `UNKNOWN` |
| `ErrorKind` | `CONFIGURATION`, `CALLBACK_EXCEPTION` |

## Event payloads

Each declaration lists the members available inside the matching [callback](Callbacks). Player and map members hold data from the incoming snapshot. `Change<T>` pairs the baseline reading with the incoming reading. For kill, death, and assist events, the listener fills the participant identified by the scoreboard counter and leaves the other participants and weapon empty.

### Player events

```cpp
template<class T>
struct Change {
    T previous; T current;
};

struct HealthChange {
    Player player; Change<int> health;
};

struct ArmorChange {
    Player player; Change<int> armor;
};

struct MoneyChange {
    Player player; Change<int> money;
};

struct KillInfo {
    Player killer; std::optional<Player> victim; std::optional<Weapon> weapon; Change<int> match_kills;
};

struct DeathInfo {
    Player victim; std::optional<Player> killer; std::optional<Weapon> weapon; Change<int> match_deaths;
};

struct AssistInfo {
    Change<int> match_assists;
    Player assister;
    std::optional<Player> killer, victim;
    std::optional<Weapon> weapon;
};

struct WeaponFire {
    Player shooter; Weapon weapon; Change<int> clip;
};
```

### Round and bomb events

```cpp
struct RoundStart {
    Map map; CurrentRound round;
};

struct RoundPhaseChange {
    Map map; Change<RoundPhase> phase;
};

struct MapPhaseChange {
    Map map; Change<MapPhase> phase;
};

struct RoundBombChange {
    Change<std::optional<RoundBombStatus>> status;
};

struct BombStateChange {
    Change<std::optional<BombState>> state;
};

struct BombPlanting {
    Bomb bomb;
};

struct BombDefusing {
    Bomb bomb;
};

struct BombPlanted {
    Map map; CurrentRound round;
};

struct BombDefused {
    Map map; CurrentRound round;
};

struct BombExploded {
    Map map; CurrentRound round;
};

struct RoundResult {
    Map map; Round completed_round;
};
```

### Section updates

Each payload holds the entire decoded section. Its optional is empty when the section disappears or cannot be decoded.

```cpp
struct ProviderUpdate {
    std::optional<Provider> provider;
};

struct MapUpdate {
    std::optional<Map> map;
};

struct CurrentRoundUpdate {
    std::optional<CurrentRound> round;
};

struct PlayerUpdate {
    std::optional<Player> player;
};

struct RosterUpdate {
    std::optional<Roster> all_players;
};

struct BombUpdate {
    std::optional<Bomb> bomb;
};

struct PhaseCountdownUpdate {
    std::optional<PhaseCountdown> phase_countdown;
};

struct GrenadesUpdate {
    std::optional<Grenades> grenades;
};
```
