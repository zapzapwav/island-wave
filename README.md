<p align="center"><img src="docs/media/title.gif" width="834" alt="Island Wave"></p>

<p align="center"><img src="https://img.shields.io/badge/Minecraft-1.20.1%20%7C%201.21.1-62B47A?style=for-the-badge" alt="Minecraft 1.20.1 and 1.21.1"> <a href="https://neoforged.net"><img src="https://img.shields.io/badge/NeoForge-1.21.1-F16436?style=for-the-badge" alt="NeoForge 1.21.1"></a> <a href="https://fabricmc.net"><img src="https://img.shields.io/badge/Fabric-1.20.1%20%7C%201.21.1-8C7A5E?style=for-the-badge" alt="Fabric 1.20.1 and 1.21.1"></a> <a href="https://files.minecraftforge.net"><img src="https://img.shields.io/badge/Forge-1.20.1-3B4F6B?style=for-the-badge" alt="Forge 1.20.1"></a> <img src="https://img.shields.io/badge/Client%20side-only-5B7FA6?style=for-the-badge" alt="Client side only"> <img src="https://img.shields.io/badge/Shaders-supported-2BA9D6?style=for-the-badge" alt="Shaders supported"> <img src="https://img.shields.io/badge/Modpacks-allowed-2F7D5B?style=for-the-badge" alt="Modpacks allowed"></p>

<p align="center"><em>Cozy, natural-looking beach waves that work with shaders.</em></p>

<p align="center">I love playing with shaders, and I wanted waves that roll in naturally alongside them.<br><strong>So I made Island Wave, with foam that follows the shoreline in one joined line and blends into the light and colours of your shader pack.</strong></p>

<p align="center">The look is inspired by the cozy shores of <em>Animal Crossing: New Horizons</em>.</p>

<p align="center"><strong>No other mods</strong> needed, only Fabric API on Fabric &nbsp;&middot;&nbsp; <strong>Your world</strong> is not changed &nbsp;&middot;&nbsp; <strong>Remove it</strong> at any time</p>

<p align="center"><img src="docs/media/beach.gif" width="720" alt="Waves washing onto a sandy beach with palm trees"></p>
<p align="center"><em>Recorded with Island Photon.</em></p>

<p>&nbsp;</p>

<p align="center"><img src="docs/media/divider.png" width="834" alt=""></p>

<h3 align="center"><img src="docs/media/head_shaders.png" width="290" alt="Shaders"></h3>
<p align="center"><img src="docs/media/vanilla.jpg" width="355" alt="A beach without shaders"> <img src="docs/media/shaders.jpg" width="355" alt="The same beach with shaders"></p>
<p align="center"><em>Without shaders, and with Island Photon. See the gallery for other shader packs.</em></p>
<p align="center">The waves are drawn after the shader pack has finished the picture, so the pack does not cover them.<br>The foam takes its colours from the water and the shore on your screen, so it blends in at noon, at sunset and at night.</p>
<p align="center"><strong>Tested on NeoForge 1.21.1 through Iris with</strong><br>Bliss &nbsp;&middot;&nbsp; BSL &nbsp;&middot;&nbsp; BSL Classic &nbsp;&middot;&nbsp; Complementary Unbound and Reimagined &nbsp;&middot;&nbsp; Euphoria Patches<br>Photon &nbsp;&middot;&nbsp; Rethinking Voxels &nbsp;&middot;&nbsp; Spooklementary &nbsp;&middot;&nbsp; Sundial Lite &nbsp;&middot;&nbsp; VanillaPlus &nbsp;&middot;&nbsp; Visual Vibrance</p>
<p align="center"><strong>Tested on Fabric through Iris, and on Forge through Oculus, with</strong><br>Bliss &nbsp;&middot;&nbsp; BSL &nbsp;&middot;&nbsp; Complementary Reimagined &nbsp;&middot;&nbsp; Photon</p>

<p>&nbsp;</p>
<p>&nbsp;</p>

<h3 align="center"><img src="docs/media/head_rolling_waves.png" width="488" alt="Rolling waves"></h3>
<p align="center"><img src="docs/media/beach_wide.gif" width="640" alt="Waves rolling in along a wide palm beach"></p>
<p align="center"><em>Foam at the waterline is one joined line that bends with the shore.</em></p>
<p align="center">The mod works out the shape of each wave as it moves, so the foam at the waterline carries on from block to block.<br>A new wave comes in about every 2.75 seconds, and each one reaches a different distance.</p>
<p align="center"><img src="docs/media/shores.gif" width="640" alt="Waves on gravel, grass and stone shores and along a dirt cliff"></p>
<p align="center"><em>Any shore works: gravel, grass, stone, or blocks you placed yourself. Against a cliff, the foam breaks along the wall.</em></p>

<p>&nbsp;</p>
<p>&nbsp;</p>

<h3 align="center"><img src="docs/media/head_wet_sand.png" width="323" alt="Wet sand"></h3>
<p align="center"><img src="docs/media/wet_sand.gif" width="640" alt="A wave draining off the beach and leaving dark, wet sand behind"></p>
<p align="center"><em>The ground turns dark where a wave touches it, then dries in about two seconds.<br>Gravel, grass and stone get wet in their own colours.</em></p>

<p>&nbsp;</p>
<p>&nbsp;</p>

<h3 align="center"><img src="docs/media/head_sunset.png" width="257" alt="Sunset"></h3>
<p align="center"><img src="docs/media/beach_sunset.gif" width="640" alt="Waves on a palm beach at sunset"></p>
<p align="center"><em>Foam takes on the colours of the water and the shore on your screen, day and night.</em></p>

<p>&nbsp;</p>
<p>&nbsp;</p>

<h3 align="center"><img src="docs/media/head_performance.png" width="465" alt="Performance"></h3>
<p align="center"><strong>With a shader pack</strong>: about 0.05 ms more per frame<br>
<strong>Without shaders</strong>: no measurable change. A frame at 60 fps lasts 16.7 ms</p>
<p align="center">The shore is worked out in small steps on a thread of its own, so walking along a beach does not make the game stutter.<br>The graphics card works out the wave shapes, which leaves little work for the processor.<br>There are no particles or entities, and nothing runs on the server.</p>
<p align="center"><sub>Measured with 0.1.16 for NeoForge 1.21.1 on one PC: RTX 4080, 1920x1080, render distance 8, waves up to 96 blocks, one beach. The shader test used a Photon-based pack. Results on other PCs will differ.</sub></p>

<p>&nbsp;</p>
<p>&nbsp;</p>

<h3 align="center"><img src="docs/media/head_features.png" width="329" alt="Features"></h3>
<p align="center"><b>Works with shaders</b>: Waves, foam and wet ground all stay visible<br>
<b>Any shore</b>: Sand, gravel, grass, stone and every other full block<br>
<b>Blends in</b>: Foam follows sunset, night, rain and shaders<br>
<b>Rolls</b>: Lines of foam drift in from the sea<br>
<b>Breaks</b>: Waves turn to foam at the waterline, run up flat shores and splash along cliffs<br>
<b>Soaks</b>: The ground gets wet, then dries again<br>
<b>Follows the coast</b>: Waves curve around bays, corners and sandbars<br>
<b>Reaches far</b>: Surf is visible along the shore up to 96 blocks away, or 128 if you choose<br>
<b>Sounds soft</b>: Quiet wave sounds, timed to the waves you see<br>
<b>Smooth or pixel</b>: Keep the soft foam, or switch to blocky pixels that match Minecraft's textures<br>
<b>Your choice</b>: A settings screen with presets, wave style, foam, wave reach, speed, distance, sound and wet ground</p>

<p>&nbsp;</p>
<p>&nbsp;</p>

<h3 align="center"><img src="docs/media/head_where_to_find.png" width="475" alt="Where to find"></h3>
<p align="center"><strong>Any solid block</strong> next to the sea: sand, gravel, grass, dirt, stone, planks and more<br>
<strong>Beaches and sea shores</strong> of the Overworld. Rivers, inland lakes and small puddles stay still<br>
<strong>Normal sea level</strong>, with the water surface at Y 62<br>
<strong>Within 96 blocks</strong> of you by default, fading out at the edge. Never beyond your render distance</p>
<p align="center">Seas and beaches from biome mods work too, if the biome has the <code>#minecraft:is_beach</code> or <code>#minecraft:is_ocean</code> tag.</p>

<p>&nbsp;</p>

<p align="center"><img src="docs/media/divider.png" width="834" alt=""></p>

<h3 align="center"><img src="docs/media/head_getting_started.png" width="565" alt="Getting started"></h3>
<p align="center"><strong>Pick the file for your game</strong><br>
Minecraft 1.21.1: NeoForge 21.1.1 or newer, or Fabric<br>
Minecraft 1.20.1: Forge 47 or newer, or Fabric<br>
On Fabric, also install <a href="https://modrinth.com/mod/fabric-api">Fabric API</a>.</p>
<p align="center">Put the mod into the mods folder of the client and walk to a beach.<br>The server does not need it.</p>
<p align="center"><strong>Settings</strong>: open the Mods list, choose Island Wave and press Config. On Fabric, this needs Mod Menu.<br>With AmbientSounds or Dynamic Surroundings installed, the waves get quieter while that mod plays its own sound of the sea.<br>Wave sounds from other mods can overlap. Set Sound to 0% to turn ours off.</p>

<p align="center"><strong>Found a bug?</strong> Report it on the <a href="https://github.com/zapzapwav/island-wave/issues">issue page</a> with your mod list, your shader pack and <code>logs/latest.log</code>.</p>

<p>&nbsp;</p>
<p>&nbsp;</p>

<h3 align="center"><img src="docs/media/head_credits.png" width="271" alt="Credits"></h3>
<p align="center"><sub>Pictures on this page taken with Island Photon, a modified version of <a href="https://modrinth.com/shader/photon-shader">Photon Shaders</a> by SixthSurge, and the Mizuno's 16 Craft resource pack.<br>The shaders and the resource pack are not included or needed. Not affiliated with the authors above or with Nintendo.<br>All Rights Reserved. You may include the unmodified mod file in any modpack without asking.</sub></p>

<p>&nbsp;</p>

<details><summary align="center"><b>한국어 설명</b></summary>
<br>
<p align="center"><b>셰이더와 함께 쓸 수 있는, 자연스럽고 포근한 해변 파도입니다.</b></p>
<p align="center">셰이더를 켠 바닷가에서도 자연스럽게 밀려오는 파도를 보고 싶어서 만들었습니다.<br>
물가의 거품이 끊기지 않고 해안선을 따라 이어지고, 셰이더의 빛과 색에 어우러지도록 하는 데 가장 공을 들였습니다.<br>
모여봐요 동물의 숲의 포근한 바닷가에서 영감을 받았습니다.</p>
<p align="center">이미지를 붙이지 않고 파도 모양을 계속 계산해서 그립니다. 그래서 물가의 거품이 블록마다 끊기지 않고 해안선을 따라 이어집니다.</p>
<p align="center">파도를 셰이더가 화면을 다 그린 뒤에 그려서 셰이더에 가려지지 않습니다. 거품 색은 화면에 보이는 물과 땅에 맞춰서, 노을이나 밤에도 파도만 따로 떠 보이지 않게 했습니다.<br>
Bliss, BSL, Complementary, Photon 등으로 확인했고, 셰이더가 없어도 됩니다. 셰이더는 Iris로, 포지에서는 Oculus로 켭니다.</p>
<p align="center"><b>밀려옵니다</b>: 거품 띠가 바다에서 다가옵니다<br>
<b>부서집니다</b>: 물가에서 거품이 되어 평평한 땅으로 올라오고, 절벽에는 벽을 따라 부딪힙니다<br>
<b>어디든 생깁니다</b>: 모래, 자갈, 잔디, 흙, 돌 등 블록 종류를 가리지 않습니다<br>
<b>젖습니다</b>: 파도가 닿은 땅은 색이 짙어졌다가 2초쯤 뒤에 마릅니다<br>
<b>어울립니다</b>: 거품 색이 노을, 밤, 비, 셰이더를 따라갑니다<br>
<b>해안선을 따라갑니다</b>: 만, 모서리, 모래톱에서 파도가 휘어집니다<br>
<b>들립니다</b>: 눈에 보이는 파도에 맞춰 잔잔한 소리가 납니다<br>
<b>멀리까지 이어집니다</b>: 해안선을 따라 96블록까지 파도가 보이고, 128블록까지 늘릴 수 있습니다<br>
<b>픽셀로도 그립니다</b>: 부드러운 거품 그대로 쓰거나, 마인크래프트 블록 그림에 어울리는 네모난 픽셀로 바꿀 수 있습니다<br>
<b>고를 수 있습니다</b>: 설정 화면에서 프리셋, 파도 모양, 거품, 파도 길이, 속도, 보이는 거리, 소리, 젖은 땅을 바꿀 수 있습니다</p>
<p align="center"><b>성능</b>: 셰이더를 켰을 때는 프레임당 약 0.05ms 늘었고, 셰이더 없이는 차이를 잴 수 없을 만큼 작았습니다. 60fps의 한 프레임은 16.7ms입니다.<br>
해안 모양은 조금씩 나눠 계산해서 해변을 걸어도 끊기지 않고, 화면 밖은 건너뜁니다. 파도 모양은 그래픽카드가 계산해서 CPU가 할 일이 적습니다. 입자나 엔티티는 쓰지 않습니다.<br>
RTX 4080, 1920x1080, 렌더 거리 8, 파도 거리 96블록의 한 해변에서 네오포지 1.21.1용 0.1.16으로 잰 값이라 PC마다 다를 수 있습니다.</p>
<p align="center">파도는 바다와 맞닿은 해안이면 블록 종류와 상관없이 생깁니다. 오버월드의 기본 해수면 높이(Y 62)에서 기본으로 플레이어 주변 96블록까지 보이고, 렌더 거리보다 멀리는 보이지 않습니다.<br>
강, 내륙 호수, 작은 웅덩이에는 생기지 않습니다.</p>
<p align="center"><b>지원 버전</b><br>
마인크래프트 1.21.1: NeoForge 21.1.1 이상, Fabric<br>
마인크래프트 1.20.1: Forge 47 이상, Fabric</p>
<p align="center">내 화면에만 적용되는 모드라서 서버에는 필요 없고, 월드도 바뀌지 않습니다. 언제든 빼도 됩니다.<br>
다른 모드는 필요 없고, 패브릭에서만 Fabric API를 함께 넣습니다. 설정은 모드 목록에서 Island Wave를 고르고 설정을 누르면 열립니다. 패브릭에서 설정을 열려면 Mod Menu가 필요합니다.<br>
AmbientSounds나 Dynamic Surroundings의 바닷가 소리가 나는 동안에는 파도 소리가 작아집니다. 다른 모드의 파도 소리와는 겹칠 수 있고, 파도 소리를 0%로 하면 꺼집니다.<br>
버그는 <a href="https://github.com/zapzapwav/island-wave/issues">이슈 페이지</a>에 모드 목록, 사용한 셰이더, <code>logs/latest.log</code>를 함께 올려 알려 주세요.<br>
수정하지 않은 모드 파일은 허락을 구하지 않고 모드팩에 넣어도 됩니다.<br>
이미지는 Island Photon(SixthSurge의 Photon Shaders 수정본)과 Mizuno's 16 Craft 리소스팩으로 찍었습니다. 두 제작자, 닌텐도와는 관계가 없습니다.</p>
</details>
