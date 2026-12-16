# Callbacks

Derive from `gsi::Listener`, override the protected virtual functions you need, and call `run()`. Callbacks run serially. Copy any data you need after the callback returns. The signatures below omit the `gsi::` namespace for readability. See [Models](Models) for payload members and enum values.

```cpp
#include <cs2-gsi>
#include <iostream>

class Economy : public gsi::Listener {
    void on_money_change(const gsi::MoneyChange& event) override {
        std::cout << event.player.name.value_or("Unknown player")
                  << " now has $" << event.money.current << '\n';
    }
};

int main() {
    Economy listener;
    listener.run();
}
```

## Snapshots and sections

on_update runs first. Section callbacks compare the incoming JSON block with the preceding block. They fire on first appearance, change, or removal and carry the full decoded section. An unchanged heartbeat fires only on_update.

| Override | When it fires |
|---|---|
| `void on_update(const Snapshot& event)` | Every accepted snapshot, including the first and unchanged heartbeats. This advanced hook is intended for consumers that need the whole snapshot. |
| `void on_provider_update(const ProviderUpdate& event)` | Provider metadata changed, including timestamp changes. |
| `void on_map_update(const MapUpdate& event)` | Map data changed, including scores, phase, or round history. Useful for populating a scoreboard when joining mid-match. |
| `void on_round_update(const CurrentRoundUpdate& event)` | Current round data changed. |
| `void on_player_update(const PlayerUpdate& event)` | The observed player block changed, including switching spectator targets. |
| `void on_roster_update(const RosterUpdate& event)` | The observer roster changed. |
| `void on_bomb_update(const BombUpdate& event)` | The top-level observer bomb block changed. |
| `void on_phase_countdown_update(const PhaseCountdownUpdate& event)` | Observer countdown data changed. |
| `void on_grenades_update(const GrenadesUpdate& event)` | The observer grenade collection changed. |

## Player events

The two observed players must have matching Steam IDs. A spectator switch establishes a new player baseline. Kill, death, and assist callbacks fire once per counter increase, even if the delta exceeds one. The scoreboard supplies only the participant whose counter changed.

| Override | When it fires |
|---|---|
| `void on_health_change(const HealthChange& event)` | Both health readings are present, differ, and fall within 0 to 100. |
| `void on_armor_change(const ArmorChange& event)` | Both armor readings are present and differ. |
| `void on_money_change(const MoneyChange& event)` | Both cash balances are present and differ. |
| `void on_kill(const KillInfo& event)` | The observed player's kill counter increased. Read killer and match_kills. |
| `void on_death(const DeathInfo& event)` | The observed player's death counter increased. Read victim and match_deaths. |
| `void on_assist(const AssistInfo& event)` | The observed player's assist counter increased. Read assister and match_assists. |
| `void on_weapon_fire(const WeaponFire& event)` | A weapon with the same name in the same inventory slot has a smaller, nonnegative clip reading. One callback covers the whole clip decrease. |

## Map and round events

These events require the same named map in both snapshots. Round transitions require both round blocks. A decreasing map round counter starts a fresh history and skips round events for that update.

| Override | When it fires |
|---|---|
| `void on_round_start(const RoundStart& event)` | A recognized non-live phase became LIVE. Joining a round already in progress establishes a baseline. |
| `void on_round_phase_change(const RoundPhaseChange& event)` | The round phase changed between two present readings. |
| `void on_map_phase_change(const MapPhaseChange& event)` | The map phase changed between two present readings on the same named map. |
| `void on_round_result(const RoundResult& event)` | A new round number appeared in the map's win history. One callback is emitted for each new entry. Read completed_round for the winning side and win method. |

## Bomb events

The round feed reports completed plants and outcomes. The top-level observer bomb feed can also report actions in progress. The general change callback runs before the corresponding action callback.

| Override | When it fires |
|---|---|
| `void on_round_bomb_change(const RoundBombChange& event)` | The optional round bomb status appeared, changed, or cleared. Both snapshots must have a round block. Clearing the field alone gives no outcome. |
| `void on_bomb_state_change(const BombStateChange& event)` | The optional observer bomb state appeared, changed, or cleared. |
| `void on_bomb_planting(const BombPlanting& event)` | Observer bomb state entered PLANTING. The payload can include the planter ID. |
| `void on_bomb_defusing(const BombDefusing& event)` | Observer bomb state entered DEFUSING. The payload can include the defuser ID. |
| `void on_bomb_planted(const BombPlanted& event)` | Round bomb status entered PLANTED. |
| `void on_bomb_defused(const BombDefused& event)` | Round bomb status entered DEFUSED. |
| `void on_bomb_exploded(const BombExploded& event)` | Round bomb status entered EXPLODED. |

## Errors

Startup failures such as a port bind error can throw from run().

| Override | When it fires |
|---|---|
| `void on_error(const ListenerError& event)` | Configuration discovery or creation failed, or an event callback threw. Inspect kind and message. The default handler writes the message to standard error. Exceptions thrown by an error handler are swallowed. |

Gameplay comparisons start after the first snapshot. A change between two known provider Steam IDs resets the baseline. When two map blocks have different names, only snapshot and section callbacks run for that update.
