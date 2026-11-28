```
offnode                                           source: locked
----------------------------------------------------------------
node      offnode
id        263887632
since     2026-02-25
period    2026
repos     11
public    5
private   6
commits   42
contrib   65
lang      6
          py  js  ts  html  css  sh
----------------------------------------------------------------
code  name            ver     state
N-01  north           v0.8.2  sealed
      personal os layer. jobs, agents, voice, devices.

N-02  runtime         v0.7.1  classified
      local-first agent runtime. tools, memory, exec.

N-03  voice-os        v0.6.4  running
      on-device voice layer. listen, remember, act.
      no cloud in the loop.

N-04  coordinator     v0.9.4  running
      execution fabric. leased jobs, approval gates,
      encrypted restore. python stdlib, sqlite,
      macos pull worker.

N-05  control-plane   v0.5.3  classified
      home-lab / automation. services, sensors,
      robots. approval-gated changes.

N-06  mesh            v0.4.8  sealed
      edge automation mesh. perimeter workers,
      core coordinator. jobs survive reconnects.

N-07  anchor          v0.6.0  sealed
      backup / restore. encrypted snapshots,
      lease-aware verification.

N-08  fieldkit        v0.3.2  classified
      hardware, iot, robotics. sensors and
      actuators into the plane.

N-09  cf-ext-starter  v1.0.0  public
----------------------------------------------------------------
the rest isn't.
```

[cloudflare-extension-starter](https://github.com/offnode/cloudflare-extension-starter)
