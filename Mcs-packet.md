Data exchanged between mcs server and game client.

| Name | Packet Like | Sample | Detail |
| --- | --- | --- | --- |
| ConnectionIdMsg | 82021031.... |  | First message |
| StartMsg | 044p0000 | 04410000 | Ping check done. Reset seq no. |
| IntroMsg| 041p0000 | 04110000  | --- |
| IntroMsgReturn| 041p0100 | 04110100 | After ConnectionIdMsg msg |
| KeyMsg | ??2p... | 122000009531000000000000953100000100 | --- |
| PingMsg | ?43p00xx... | 1430000004120100041201000036363839313232 | --- |
| PongMsg | 063p01xxyy00 | 063001000200 | --- |
| LoadStartMsg | 045p0000 | 04510000 | BRIEFING Scene |
| LoadEndMsg | 045p0100 | 04510100 | --- |
| Lag_control_test | 049p0000 | | --- |
