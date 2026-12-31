# SaveLoad

The original ship save/load script.  Based on Admiral MS's script released [here](https://www.hard-light.net/forums/index.php?topic=74716.0), subsequently upgraded by Goober5000 [here](https://www.hard-light.net/forums/index.php?topic=96939.0).

This script can be used to persist data for checkpoints in a mission, or even between missions.  In contrast to SaveLoadX, this script does not attempt to save the entire mission state; instead it only saves what you explicitly tell it to.  Also in contrast to SaveLoadX, this script can save not only ship data, but variable data as well.  By explicitly specifying a file name, SaveLoad can load data from a previous mission, providing an alternative to FSO's red-alert system.

## Mission stats and kill credit

These features need an engine whose Lua API has the per-mission scoring stats and ship damage records.  On an older engine they do nothing, `fs2_open.log` says so at mission start, and everything else works as before.

- `lua-save-player-stats` and `lua-load-player-stats` save and restore the player's stats for the current mission: score, kills (in total and by ship class), assists, accuracy, deaths, and any medal or promotion granted in the mission.  They are loaded only for the same pilot in the same mission, because the game adds them to the pilot's totals at debriefing.  A medal or promotion is loaded only in a campaign.
- Load type 4 restores everything type 3 does, plus the record of who damaged the ship, which decides who gets credit for a kill.  It applies only in the mission where the ship was saved.  Damage is restored only from ships that are present once all the ships in the call are loaded, so load the attackers in the same call or an earlier one.  Damage from any other ship is skipped, and the log says so.  `lua-copy-ship` never copies damage records.
- If you load player stats, also save and load every ship that could have been killed before the save.  Otherwise a killed ship can come back, and killing it again counts a second time.
- `lua-load-ship` skips a ship that is not present, so load the ships in a wing's later waves after their wave arrives.
