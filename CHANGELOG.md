# Changelog

## [0.8.0](https://github.com/boatngin/wirelight/compare/v0.7.0...v0.8.0) (2026-12-30)


### Features

* add optional kill switch that blocks non-tunnel traffic when the tunnel drops ([#17](https://github.com/boatngin/wirelight/issues/17)) ([499f07d](https://github.com/boatngin/wirelight/commit/499f07d91dbcaa1b8bbe70d50a70b775a3269d82))
* AmneziaWG engine and shared tunnels ([#44](https://github.com/boatngin/wirelight/issues/44)) ([2276816](https://github.com/boatngin/wirelight/commit/2276816c42a0ffc4592b47ff824f22aa90a5014b))
* **app:** add tunnel search ([#65](https://github.com/boatngin/wirelight/issues/65)) ([2a70b3f](https://github.com/boatngin/wirelight/commit/2a70b3f95d274b211223c6238c543168a73d1f19))
* **app:** main window with sidebar, tunnel cards, detail, traffic charts and log ([10ca2f1](https://github.com/boatngin/wirelight/commit/10ca2f1df6b600e453d64336a1cee7ab915f5123))
* **app:** on-demand connect/disconnect based on Wi-Fi SSID ([#16](https://github.com/boatngin/wirelight/issues/16)) ([9ffec17](https://github.com/boatngin/wirelight/commit/9ffec1760631eb5f452d609b133efb7de0aed724))
* **app:** redesign the dashboard around an Overview page ([#88](https://github.com/boatngin/wirelight/issues/88)) ([6bed079](https://github.com/boatngin/wirelight/commit/6bed0796416315c9d0dc14a1a30f898983be6964))
* **cli:** add wgbarctl help and --version ([#78](https://github.com/boatngin/wirelight/issues/78)) ([08d1a08](https://github.com/boatngin/wirelight/commit/08d1a08ee5b1a678c1c7cecbff9fb4c07f66ba61))
* **cli:** add wgbarctl lint command ([#64](https://github.com/boatngin/wirelight/issues/64)) ([c94589c](https://github.com/boatngin/wirelight/commit/c94589cc96cc83b3bdf73a8b9d45ce9ba95db393))
* connection health, recovery and IPv6 leak protection ([#38](https://github.com/boatngin/wirelight/issues/38)) ([75f2efe](https://github.com/boatngin/wirelight/commit/75f2efee0ef0ad57b877e42392488cdbc7c6ebb4))
* global hotkey to toggle the tunnel ([#25](https://github.com/boatngin/wirelight/issues/25)) ([4ba03e2](https://github.com/boatngin/wirelight/commit/4ba03e2c728ce4436b980232824c992eab151e96))
* **icon:** refine menu bar and app icon ([1324977](https://github.com/boatngin/wirelight/commit/1324977a2ac30f0134cb0b91f23be4f4cb84329a))
* import configs inside the dashboard instead of a separate window ([bf3c971](https://github.com/boatngin/wirelight/commit/bf3c971396b706f6ae53cc0b21e0721111c44ff6))
* import tunnels from QR code images and copy the interface public key ([#33](https://github.com/boatngin/wirelight/issues/33)) ([61e2eb5](https://github.com/boatngin/wirelight/commit/61e2eb594487d494d2108cb8d23954998b05053c))
* learned routes and a routing-loop guard ([#46](https://github.com/boatngin/wirelight/issues/46)) ([9a4f91d](https://github.com/boatngin/wirelight/commit/9a4f91d321a5a8ef3a26d05b16e2a295e5fbf34a))
* learned routes, routing-loop guard, and release-please ([#50](https://github.com/boatngin/wirelight/issues/50)) ([74b98ae](https://github.com/boatngin/wirelight/commit/74b98ae74c7ac3784ee6d95ce0059705ac6ea73b))
* link quality, speed test, heads-up page, log tools and notch pill ([#40](https://github.com/boatngin/wirelight/issues/40)) ([37737a1](https://github.com/boatngin/wirelight/commit/37737a17d197e7d34e2c944ce73f75ff104293cb))
* **menu:** dashboard-style dropdown with live stats, traffic chart and quick actions ([0ac5750](https://github.com/boatngin/wirelight/commit/0ac5750115cc2a7b0d09e4e105f2b9db5873c315))
* **menu:** edit split DNS and bypass rules from the dropdown ([8bf83b3](https://github.com/boatngin/wirelight/commit/8bf83b3b44c9e3b4fb860b6ef8a59376e7df4388))
* multi-hop chains ([#42](https://github.com/boatngin/wirelight/issues/42)) ([9298f62](https://github.com/boatngin/wirelight/commit/9298f62c63b5fb442eb9d195e9e8e3e96e1353b0))
* network rules by Wi-Fi or Ethernet subnet, and Shortcuts actions ([#39](https://github.com/boatngin/wirelight/issues/39)) ([3979adb](https://github.com/boatngin/wirelight/commit/3979adbe7d8a37123dad7a69a2627139eb8d5674))
* **phase2:** scaffold SwiftPM package and repo layout ([82b0b03](https://github.com/boatngin/wirelight/commit/82b0b030053c9e92eae25231b2a3fbd95feafa97))
* **phase3:** WGCore config parser, validation and IPC framing ([d0fd7bd](https://github.com/boatngin/wirelight/commit/d0fd7bd1ac90e4779394a2baf2b6169f3216ff99))
* **phase4:** helper daemon, socket IPC and wgbarctl CLI ([91738c5](https://github.com/boatngin/wirelight/commit/91738c5710ae4f6bb2c0a0eb5eed57c4139e2432))
* **phase5:** LaunchDaemon plist and install/uninstall scripts ([10db20b](https://github.com/boatngin/wirelight/commit/10db20ba673a861b995131388c5e511923bdee9a))
* **phase6:** SwiftUI menu bar app with Keychain storage and helper client ([4b7df7d](https://github.com/boatngin/wirelight/commit/4b7df7d890721f1ca3c17f6fabd3159270c43369))
* **phase7:** refresh on wake/network change, DNS for new services, wgbarctl doctor ([fe7b02e](https://github.com/boatngin/wirelight/commit/fe7b02eb7d78cf42aa51648128332ffb2fbd368f))
* **phase8:** menu bar icon with states, app icon, packaging and Thai README ([fbcbf45](https://github.com/boatngin/wirelight/commit/fbcbf45cbbfaa5176ced9e6ea640ef607c340bc4))
* Places and Network Doctor ([#41](https://github.com/boatngin/wirelight/issues/41)) ([abe6c3a](https://github.com/boatngin/wirelight/commit/abe6c3a80fff53b5526f4eefd22350da8f52103d))
* rename a tunnel from Settings ([#18](https://github.com/boatngin/wirelight/issues/18)) ([0c4bb01](https://github.com/boatngin/wirelight/commit/0c4bb01a9b47297fa0186f740db098180c6eacf6))
* run several tunnels at once ([#36](https://github.com/boatngin/wirelight/issues/36)) ([b9e8679](https://github.com/boatngin/wirelight/commit/b9e86797d1439876a08418bde22e79e1404855a7))
* Settings opens inside the dashboard window instead of a separate window ([14eb41b](https://github.com/boatngin/wirelight/commit/14eb41b01f274cc5fa309d17a1d0b3adeab8f3eb))
* **site:** always-dark theme with a scrolling Wirelight background ([#49](https://github.com/boatngin/wirelight/issues/49)) ([7e93781](https://github.com/boatngin/wirelight/commit/7e93781e180e5624860acbefb7328e034205bbe0))
* **site:** follow the system light and dark theme ([#86](https://github.com/boatngin/wirelight/issues/86)) ([fb84f84](https://github.com/boatngin/wirelight/commit/fb84f846a97be84b72638375e0d33c40660df4f6)), refs [#72](https://github.com/boatngin/wirelight/issues/72)
* split DNS, split tunnel exclusions, test connection, export and connect on launch ([6332834](https://github.com/boatngin/wirelight/commit/63328341021c44a97204048fe12fc9cb5a46b6d9))
* Toolbox — mesh VPN control, SSH forwards, Wake-on-LAN ([#45](https://github.com/boatngin/wirelight/issues/45)) ([2533f98](https://github.com/boatngin/wirelight/commit/2533f98dbb93d05eed2001fbce41f401972034d0))
* tunnel builder with templates, key generation and config checks ([#37](https://github.com/boatngin/wirelight/issues/37)) ([e5fe4bb](https://github.com/boatngin/wirelight/commit/e5fe4bb547df4e31f6dee1d027f2d5d7bd62bf06))
* **ui:** duplicate a tunnel ([#15](https://github.com/boatngin/wirelight/issues/15)) ([e09b315](https://github.com/boatngin/wirelight/commit/e09b3153684cf0ad50a91b30c9f678801b4e2b8e))
* verify helper callers, ship WireGuard tools, Sparkle updates ([#43](https://github.com/boatngin/wirelight/issues/43)) ([c75cf15](https://github.com/boatngin/wirelight/commit/c75cf15cf0b99ff60857b05d27468200a6771667))


### Bug Fixes

* **ci:** install Go for releases, fix Welcome inputs ([#48](https://github.com/boatngin/wirelight/issues/48)) ([d12665b](https://github.com/boatngin/wirelight/commit/d12665ba9adc7203b788731b5d9f8c0e2bf30f29))
* helper fd leak ("cannot identify the calling process") and menu window not shrinking ([#85](https://github.com/boatngin/wirelight/issues/85)) ([247dbd2](https://github.com/boatngin/wirelight/commit/247dbd22f1619523f9f242d3c4b2accd94725e8e))
* **helper:** learned-routes permission case and partial-failure save ([#53](https://github.com/boatngin/wirelight/issues/53)) ([03546b4](https://github.com/boatngin/wirelight/commit/03546b4910110546bdf3b9643dc73d1551df5805))
* **installer:** make wgbarctl work on Intel Macs ([#89](https://github.com/boatngin/wirelight/issues/89)) ([7336480](https://github.com/boatngin/wirelight/commit/7336480ab8ff75aa6907224ec1a92457117ec026))
* **installer:** remove the zsh completion on uninstall ([#77](https://github.com/boatngin/wirelight/issues/77)) ([dcd155a](https://github.com/boatngin/wirelight/commit/dcd155a7614aa064fbde5655b5acfac1d095521b))
* **installer:** start the helper reliably and let ad-hoc builds load Sparkle ([#62](https://github.com/boatngin/wirelight/issues/62)) ([2488bbd](https://github.com/boatngin/wirelight/commit/2488bbd65729d02aa91ca569e5370a9e94257d90)), refs [#61](https://github.com/boatngin/wirelight/issues/61)
* **installer:** stop grep -q from racing pipefail in uninstall ([#73](https://github.com/boatngin/wirelight/issues/73)) ([706f10e](https://github.com/boatngin/wirelight/commit/706f10ec638c0e2aa1ccb58716287d13049f8f73))
* validate complete inputs and expand boundary tests ([#35](https://github.com/boatngin/wirelight/issues/35)) ([dd9906f](https://github.com/boatngin/wirelight/commit/dd9906f4b93d256ee75654ef7123ac467bfd234b))

## [0.7.0](https://github.com/boatngin/wirelight/compare/v0.6.0...v0.7.0) (2026-12-30)


### Features

* **app:** redesign the dashboard around an Overview page ([#88](https://github.com/boatngin/wirelight/issues/88)) ([6bed079](https://github.com/boatngin/wirelight/commit/6bed0796416315c9d0dc14a1a30f898983be6964))


### Bug Fixes

* **installer:** make wgbarctl work on Intel Macs ([#89](https://github.com/boatngin/wirelight/issues/89)) ([7336480](https://github.com/boatngin/wirelight/commit/7336480ab8ff75aa6907224ec1a92457117ec026))

## [0.6.0](https://github.com/boatngin/wirelight/compare/v0.5.0...v0.6.0) (2026-12-26)


### Features

* **cli:** add wgbarctl help and --version ([#78](https://github.com/boatngin/wirelight/issues/78)) ([08d1a08](https://github.com/boatngin/wirelight/commit/08d1a08ee5b1a678c1c7cecbff9fb4c07f66ba61))
* **site:** follow the system light and dark theme ([#86](https://github.com/boatngin/wirelight/issues/86)) ([fb84f84](https://github.com/boatngin/wirelight/commit/fb84f846a97be84b72638375e0d33c40660df4f6)), refs [#72](https://github.com/boatngin/wirelight/issues/72)


### Bug Fixes

* helper fd leak ("cannot identify the calling process") and menu window not shrinking ([#85](https://github.com/boatngin/wirelight/issues/85)) ([247dbd2](https://github.com/boatngin/wirelight/commit/247dbd22f1619523f9f242d3c4b2accd94725e8e))
* **installer:** remove the zsh completion on uninstall ([#77](https://github.com/boatngin/wirelight/issues/77)) ([dcd155a](https://github.com/boatngin/wirelight/commit/dcd155a7614aa064fbde5655b5acfac1d095521b))

## [0.5.0](https://github.com/boatngin/wirelight/compare/v0.4.2...v0.5.0) (2026-12-12)


### Features

* **app:** add tunnel search ([#65](https://github.com/boatngin/wirelight/issues/65)) ([2a70b3f](https://github.com/boatngin/wirelight/commit/2a70b3f95d274b211223c6238c543168a73d1f19))
* **cli:** add wgbarctl lint command ([#64](https://github.com/boatngin/wirelight/issues/64)) ([c94589c](https://github.com/boatngin/wirelight/commit/c94589cc96cc83b3bdf73a8b9d45ce9ba95db393))


### Bug Fixes

* **installer:** stop grep -q from racing pipefail in uninstall ([#73](https://github.com/boatngin/wirelight/issues/73)) ([706f10e](https://github.com/boatngin/wirelight/commit/706f10ec638c0e2aa1ccb58716287d13049f8f73))

## [0.4.2](https://github.com/boatngin/wirelight/compare/v0.4.1...v0.4.2) (2026-12-05)


### Bug Fixes

* **installer:** start the helper reliably and let ad-hoc builds load Sparkle ([#62](https://github.com/boatngin/wirelight/issues/62)) ([2488bbd](https://github.com/boatngin/wirelight/commit/2488bbd65729d02aa91ca569e5370a9e94257d90)), closes [#61](https://github.com/boatngin/wirelight/issues/61)

## [0.4.1](https://github.com/boatngin/wirelight/compare/v0.4.0...v0.4.1) (2026-11-27)


### Bug Fixes

* **helper:** learned-routes permission case and partial-failure save ([#53](https://github.com/boatngin/wirelight/issues/53)) ([03546b4](https://github.com/boatngin/wirelight/commit/03546b4910110546bdf3b9643dc73d1551df5805))

## [0.4.0](https://github.com/boatngin/wirelight/compare/v0.3.0...v0.4.0) (2026-11-22)


### Features

* learned routes, routing-loop guard, and release-please ([#50](https://github.com/boatngin/wirelight/issues/50)) ([74b98ae](https://github.com/boatngin/wirelight/commit/74b98ae74c7ac3784ee6d95ce0059705ac6ea73b))
* **site:** always-dark theme with a scrolling Wirelight background ([#49](https://github.com/boatngin/wirelight/issues/49)) ([7e93781](https://github.com/boatngin/wirelight/commit/7e93781e180e5624860acbefb7328e034205bbe0))


### Bug Fixes

* **ci:** install Go for releases, fix Welcome inputs ([#48](https://github.com/boatngin/wirelight/issues/48)) ([d12665b](https://github.com/boatngin/wirelight/commit/d12665ba9adc7203b788731b5d9f8c0e2bf30f29))
