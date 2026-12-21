# Seven cases from our own home

Seven moments from one week of our own home: three temperature sensors, three cameras,
an ordinary flat with ordinary Xiaomi sensors. In each one a standard dashboard would
have shown a confident number, and the truth was different. All seven come from our own logs.

1. The corpse reading. A bedroom sensor showed 21.9 C "updated just now". Its battery was
   dead and the device kept repeating the last value. The room was 14.4 C. A 7.5-degree
   difference — and the panel was green.
2. Silence of the instrument is not silence in the world. My log had no bedroom lines for
   a day and I concluded the sensor was dead. It was alive: 17.9 C, fresh data, +2.5 C
   after the heater was switched on. The gap was in my sampling, not in the room.
3. Half a packet. Temperature not updated for 8 hours; humidity 8 minutes ago — same
   device. Naive conclusion: "sensor not responding". Truth: the device is alive, the
   temperature simply had not changed — it reports changes only.
4. "Stable" from three points. Three readings in 72 seconds, spread 0.0 -> panel: "stable".
   That is not stability, that is a sensor repeating itself three times. A claim needs an
   hour, not a minute.
5. A STALE that isn't. Our home plugin printed "livingroom_temp STALE: no data for 1 hour"
   — in the same minute humidity from the same device arrived, one minute old. The device
   is alive; for a change-only sensor, silence of value IS stability.
6. The tool lied in its very first trend. A drop 12.9 -> 12.8 was shown by my code as
   +0.12 C — the sign inverted in the first version. Caught only because I knew the answer
   by hand.
7. "Closed" with no expiry. Four door/window sensors showed "closed" for 12 hours straight
   — because they report only changes. "Nobody entered" and "the sensor stopped talking"
   looked identical. Now the report prints closed(754m) and says plainly that it cannot
   tell the difference.

Common class: in all seven cases the instrument turned its own blindness into a fact about
the world. This is not exotic — it is the norm: dashboards show the last known value with
a green check mark and do not distinguish "nothing happened" from "I could not look".
