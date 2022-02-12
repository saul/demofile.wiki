A _game event_ is a network message that is broadcast to all players. Game events are defined across several resource files (mainly [`resource/modevents.res`](https://github.com/SteamDatabase/GameTracking-CSGO/blob/master/csgo/pak01_dir/resource/modevents.res)). Each event has a number of _keys_ of a specific type that are always set. For example, see the definition for the [`round_end` event](https://github.com/SteamDatabase/GameTracking-CSGO/blob/61b4f2910ad2e2df22eeef9729994cbb7568a76c/csgo/pak01_dir/resource/modevents.res#L412-L420) below:

```
"round_end"
{
  "winner"	"byte"
  "reason"	"byte"
  "message"	"string"
  "legacy"	"byte"
  "player_count"	"short"
  "nomusic"	"byte"
}
```

In the demofile library, game events are emitted on [`DemoFile#gameEvents`](https://demofile.dev/classes/_demo_.demofile.html#gameevents). Game events are buffered until the end of the tick and then fired together. You can listen to this event like:

```typescript
demoFile.gameEvents.on("round_end", e => {
  console.log(`winner = ${e.winner}`);
  console.log(`player_count = ${e.player_count}`);
});
```

API documentation for the event can be found at [`IEventRoundEnd`](https://saul.github.io/demofile/interfaces/_eventtypes_.ieventroundend.html). A complete list of game events can be found in [eventtypes.ts](https://github.com/saul/demofile/blob/master/src/generators/eventtypes.ts#L8-L97). This is actually a subset of the events that are emitted during gameplay - lots of events are not recorded in demos.

You can listen to all game events by listening on `"event"`. Note that the output will be very noisy!

```typescript
demoFile.gameEvents.on("event", e => {
  console.log(`${e.name}: ${JSON.stringify(e.event)}`);
});
```
