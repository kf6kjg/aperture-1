# The C++ Aperture is retired; Aperture is now written in C# in the Halcyon repository

Aperture, the server that sends textures and meshes to viewers, is now `InWorldz/Halcyon.Aperture` in the Halcyon
repository (GitHub `HalcyonGrid/halcyon`), decided in Halcyon's ADR 0027. It is a C# executable named `aperture` on
.NET 11, and it replaces this C++ server. **None of this repository's code was imported**: the new server is
f-stop (`kf6kjg/f-stop`, the C# re-implementation of this one, imported with its own history), ported and extended.
This repository stays as the behaviour reference, and should be archived. Do not develop it here any more.

**Why.** It builds with Conan 1 from the Bintray remotes, which shut down in 2021, against Boost 1.66, protobuf 3.5 and
curl 7.56; the last commit (`fa9c7b1`, 2018-11-08) was a workaround for the broken Ubuntu build; it has no releases or
tags, so the only binary anyone has is the Windows `bin/aperture.exe` that Halcyon carried (now deleted there). Halcyon
already contains everything Aperture reimplemented in C++: Chattel, the WHIP client and the disk cache.

**What stayed the same.** The wire protocol: the asset route `/CAPS/HTT/{cap}/?texture_id=` or `?mesh_id=`, the five
control routes `ADDCAP`, `REMCAP`, `PAUSE`, `RESUME` and `LIMIT` with their token, port 8000, the content types, Range and
`Content-Range`, the 50-request pause queue, and the token-bucket bandwidth limit with its rule that the viewer slider's
maximum (319,000) is raised to at least 625,000 bytes a second. Halcyon's simulator works with it unmodified.
`docs/aperture/api.md` in Halcyon is the protocol and lists the few differences, with reasons.

**Configuration.** For one release the new server reads this server's `aperture.cfg` if it has no `aperture.ini`
(`http_listen_port`, `caps_token`, `whip_url`, `cache_size`, `debug`); then move to `aperture.ini`
(`docs/aperture/README.md` has the table). Cloud Files (`enable_cloudfiles`, `cf_*`) is gone: assets must be on WHIP.

**Where things went.**

| Here | In Halcyon |
| --- | --- |
| `aperture/request_handler.cpp`, `connection.cpp` | `InWorldz/Halcyon.Aperture/ApertureEndpoints.cs`, `AssetReply.cs`, `Capability.cs`, `CapAdministration.cs` |
| `aperture/TokenBucket.cpp` | `InWorldz/Halcyon.Aperture/TokenBucket.cs`, `ThrottledBody.cs` |
| `aperture/Settings.cpp`, `aperture.sample.cfg` | `InWorldz/Halcyon.Aperture/ApertureSettings.cs`, `BoostConfigFile.cs` (the old file), `bin/aperture.sample.ini` |
| the WHIP client, `CloudFilesAsset` | Chattel and `Halcyon.Whip.Client`; Cloud Files was not carried over |

**Not carried over:** the in-memory LRU asset cache (`cache_size`), which Chattel's disk cache replaces, and the branches
`pr4-linux` and `pr4_linux` (Linux build fixes) and the stashes in the local clone, which are moot once the C++ is retired.
