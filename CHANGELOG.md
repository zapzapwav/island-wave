# Changelog

## 0.1.21

- New setting, Wave Style: Smooth (default), Pixel or Big Pixel. The pixel styles draw the foam and the edge of the waves in blocky pixels to match Minecraft's textures
- Fixed waves disappearing up close on mud, soul sand and full snow layers

0.1.20 was not released. Its Wave Style setting is part of 0.1.21.

---

- 새 설정 파도 모양: 부드럽게(기본값), 픽셀, 큰 픽셀. 픽셀은 거품과 파도 가장자리를 마인크래프트 텍스처에 어울리는 네모난 픽셀로 그린다
- 진흙, 영혼 모래, 8겹 눈 위에서 가까이 가면 파도가 사라지던 문제를 고쳤다

0.1.20은 공개하지 않았다. 파도 모양 설정은 0.1.21에 들어 있다.

## 0.1.19

- Waves no longer disappear next to slabs placed in the water, or on beaches made of slabs
- Slabs that lie on top of the shore stop the waves, like full blocks do
- Coasts that are connected to the ocean but lie in a land biome now have waves too. Rivers, lakes and swamps stay still
- Fabric: fixed the mod info file, so launchers and sites can read the name, version and description

0.1.18 was not released. Its fix for the Fabric files is part of 0.1.19.

---

- 물속에 놓인 반블록 옆이나 반블록으로 만든 해변에서 파도가 사라지지 않는다
- 해변 위에 놓인 반블록은 일반 블록처럼 파도를 막는다
- 바다와 이어졌지만 육지 바이옴에 속한 해안에도 파도가 친다. 강, 호수, 늪은 그대로 잔잔하다
- 패브릭: 모드 정보 파일을 고쳐 런처와 사이트가 이름, 버전, 설명을 읽을 수 있다

0.1.18은 공개하지 않았다. 패브릭 파일을 고친 내용은 0.1.19에 들어 있다.

## 0.1.17

- Now also for Fabric 1.21.1, Forge 1.20.1 and Fabric 1.20.1
- The waves, sounds and settings are the same in every version
- NeoForge 1.21.1: same waves as 0.1.16, only the code was reorganised

---

- 패브릭 1.21.1, 포지 1.20.1, 패브릭 1.20.1에서도 쓸 수 있다
- 파도, 소리, 설정은 모든 버전에서 같다
- 네오포지 1.21.1은 0.1.16과 파도가 같고 코드만 정리했다

## 0.1.16

- Waves are now visible up to 96 blocks away. Before, they ended at about 24
- New Distance setting, from 24 to 128 blocks
- Foam lines get a little wider far away, so they do not vanish. Waves close to you look the same
- The shore is now worked out in small steps, so walking along a beach does not make the game stutter

---

- 파도가 96블록까지 보인다. 전에는 약 24블록에서 끝났다
- 설정 화면에서 보이는 거리를 24~128블록으로 고를 수 있다
- 먼 거품 선이 사라져 보이지 않도록 조금 굵어진다. 가까운 파도는 전과 같다
- 해안 모양을 조금씩 나눠 계산해서 해변을 걸을 때 끊기지 않는다

## 0.1.15

- Soft wave sounds, timed to the waves you see
- New settings screen: presets, foam, wave reach, speed, sound and wet ground
- Wet ground can be whole blocks, a round edge, or off
- Waves get quieter while AmbientSounds or Dynamic Surroundings plays its own sound of the sea
- The graphics card now works out the wave shapes, so the processor has less to do
- Fixed waves being cut off in a straight line near small puddles by the sea. Small puddles no longer make waves

---

- 눈에 보이는 파도에 맞춰 잔잔한 파도 소리가 난다
- 설정 화면이 생겼다. 프리셋, 거품, 파도 길이, 속도, 소리, 젖은 땅을 고를 수 있다
- 젖은 땅을 블록 모양, 둥글게, 없음 중에서 고를 수 있다
- AmbientSounds나 Dynamic Surroundings의 바닷가 소리가 나는 동안 파도 소리가 작아진다
- 파도 모양을 그래픽카드가 계산해서 CPU가 할 일이 줄었다
- 바닷가의 작은 웅덩이 근처에서 파도가 일직선으로 잘리던 문제를 고쳤다. 작은 웅덩이에는 파도가 생기지 않는다

## 0.1.14

First public release. / 첫 공개 버전입니다.

- Waves, foam and wet ground stay visible with shader packs on
- Waves roll in, break into foam and run up any shore: sand, gravel, grass, dirt, stone and more
- Foam splashes along cliffs and walls
- The ground gets wet where a wave touches it, then dries again
- Foam colour follows the time of day, weather and shaders
- Rivers and inland lakes stay still

---

- 셰이더를 켜도 파도, 거품, 젖은 땅이 모두 보인다
- 파도가 밀려와 거품으로 부서지고 모래, 자갈, 잔디, 흙, 돌 등 어떤 해안이든 올라온다
- 절벽과 벽에서는 벽을 따라 거품이 부딪힌다
- 파도가 닿은 땅은 젖었다가 다시 마른다
- 거품 색이 시간, 날씨, 셰이더를 따라간다
- 강과 내륙 호수는 잔잔하다
