# KraftonJungle_GameTechLab04

**고민수 (`tiresomenist`)** · 크래프톤 정글 게임테크랩 4기 (1~15주차) 프로젝트 아카이브

1주차부터 15주차까지 진행한 자체 C++ 게임 엔진 및 게임 제작 프로젝트를 한 페이지에 정리했습니다. 각 주차별로 구현한 핵심 기능을 키워드 위주로 요약하고, 해당 주차의 원본/기여 저장소로 바로 이동할 수 있도록 링크를 연결했습니다.

## 주차별 프로젝트 한눈에 보기

| 주차 | 저장소 | 공개 | 핵심 구현 키워드 |
| :---: | :--- | :---: | :--- |
| **1주차** | [tiresomenist/GameTechLabWeek1](https://github.com/tiresomenist/GameTechLabWeek1) | Public | 2D 서바이벌 게임(`Orbit`), DirectXTex, HLSL, BGM/SFX 사운드, 레벨업 카드, 로컬 리더보드 |
| **2주차** | [tiresomenist/GameTechLabWeek2](https://github.com/tiresomenist/GameTechLabWeek2) | Public | 3D 엔진 코어(`FVector`/`FMatrix`/MVP), `UObject`(RTTI)·Factory, `new/delete` 오버로딩, 레이캐스팅 피킹(Möller–Trumbore), 3D 기즈모, JSON 씬 직렬화, ImGui 콘솔(`UE_LOG`) |
| **3주차** | [tiresomenist/GameTechLabWeek3](https://github.com/tiresomenist/GameTechLabWeek3) | Public | 빌보드 문자열·UUID 렌더링, Batch Line(월드 그리드·AABB), ViewMode(Lit/Unlit/Wireframe), ShowFlag, `editor.ini`, `FName`, SubUV 스프라이트, 쿼터니언·스텐실 하이라이트 |
| **4주차** | [tiresomenist/GameTechLabWeek4](https://github.com/tiresomenist/GameTechLabWeek4) | Public | 다중 뷰포트(Splitter·Orthogonal View), OBJ/MTL 파싱·Ear Clipping 삼각화·바이너리 캐시, StaticMesh·다중 머티리얼 섹션, `TObjectIterator`, UVScroll, Overlay Stat, OBJ Viewer |
| **5주차** | [tiresomenist/GameTechLabWeek5](https://github.com/tiresomenist/GameTechLabWeek5) | Public | 5만 오브젝트 엔진 경량화·최적화, Uniform Grid & Frustum Culling, Hi-Z Occlusion Culling, 2단계 BVH(SceneBVH SAH·MeshBVH) 피킹, SortKey 기반 Radix Sort, LOD & Impostor, 타입별 컴포넌트 레지스트리·Tick Group |
| **6주차** | [HyeokJo/Week06_Team4](https://github.com/HyeokJo/Week06_Team4) | 🔒 Private | PostProcess(FXAA), 다중 뷰포트 렌더 타겟(Multi-Viewport RT), Fog Component/Actor, Hide In Game, `FJsonArchive` 직렬화/역직렬화, `FSceneBVH`·Bounds·빌보드 피킹, 컴포넌트 부착 |
| **7주차** | [Kimyoungkyun-jg/week7_team8](https://github.com/Kimyoungkyun-jg/week7_team8) | 🔒 Private | Render Graph, Tile Light Culling, Clustered Culling, Light Culling Debug Viewport, World Normal View/Shader, Light Actor 컴포넌트, Particle, Gizmo Controls |
| **8주차** | [taehun01/techlab_week8](https://github.com/taehun01/techlab_week8) | 🔒 Private | Shadow Map(Directional/Point CubeMap/Spot), Cascade Shadow Map(CSM), Shadow Atlas, Shadow Caching·Culling, PCF·PCSS 필터링, Uber Shader(`ReceiveShadow`) |
| **9주차** | [sadoe3/TechLab_Week9_Team8](https://github.com/sadoe3/TechLab_Week9_Team8) | 🔒 Private | 1인 레이싱 게임(`정글 라이더`), Lua 스크립팅 통합·바인딩, Script Hot Reload, Coroutine(`wait`), 충돌 Delegate 이벤트 |
| **10주차** | [tiresomenist/TechLab_Week10_Team2](https://github.com/tiresomenist/TechLab_Week10_Team2) / [rurain7763/WEEK10TEAM2](https://github.com/rurain7763/WEEK10TEAM2) | Public / 🔒 | Skeleton·Skinning 가중치(Bind Pose / Inverse Bind Transform), FBX SDK 임포트·좌표계 변환·바이너리 캐시(`.fbx.bin`), 화면 공간 Decal 투영(DBuffer) |
| **11주차** | [minkyole/TechLabWeek11-Team4](https://github.com/minkyole/TechLabWeek11-Team4) | 🔒 Private | SkeletalMesh 애니메이션, GPU Skinning, BoneWeightHeatmap, AnimGraph, Lua State Machine, BlendSpace, Anim Notify, 리플렉션·UHT, PIE(Play In Editor) |
| **12주차** | [ppika-chu/week12_team7](https://github.com/ppika-chu/week12_team7) | 🔒 Private | 파티클 시스템·에디터(Sprite·Mesh·Beam·Ribbon Emitter), 거리 기반 LOD, 파티클 BVH·충돌(Collision), 가속도/회전 모듈, 커브 에디터, Particle Thumbnail, 시퀀서·사운드 연출, 심볼 서버·크래시 덤프 디버깅 |
| **13주차** | [Seokwon-Park/Techlab4_Week13_Team8](https://github.com/Seokwon-Park/Techlab4_Week13_Team8) | 🔒 Private | PhysX(스태틱/스켈레탈 물리·래그돌·CCD), NvCloth, CUDA, Physics Asset 에디터, 차량 Pawn(4륜 서스펜션·레이싱 데모), 데이터/컴포넌트 블루프린트, Enhanced Input, 레벨 에디터 편의 기능(Undo/Redo·다중 선택·World Settings·GameMode), DOF |
| **14주차** | [Y0ngjun/GTL4WEEK14TEAM1](https://github.com/Y0ngjun/GTL4WEEK14TEAM1) | 🔒 Private | 16비트 높이맵 지형 렌더링, PhysX HeightField 지형 물리 충돌·경사 보행, 화면 우클릭 이동(레이캐스팅) |
| **15주차** | [tiresomenist/GTLWeek15Team3](https://github.com/tiresomenist/GTLWeek15Team3) / [wewe231223/Macaw](https://github.com/wewe231223/Macaw) | Public / 🔒 | 자체 C++ 3D 게임 엔진(PhysX, GAS, VFX, 천 시뮬레이션), 보스전·액션 게임(`GTLWeek15Team3Game`, 락온·공격 VFX·보스 BGM 등) |

## 기술 영역별 요약

* **엔진 코어 · 에디터**: [2주차](https://github.com/tiresomenist/GameTechLabWeek2)(UObject·RTTI·Factory·기즈모·직렬화), [3주차](https://github.com/tiresomenist/GameTechLabWeek3)(FName·ShowFlag·Batch Line), [4주차](https://github.com/tiresomenist/GameTechLabWeek4)(다중 뷰포트·OBJ Viewer·TObjectIterator), [11주차](https://github.com/minkyole/TechLabWeek11-Team4)(리플렉션·UHT·PIE), [13주차](https://github.com/Seokwon-Park/Techlab4_Week13_Team8)(블루프린트·Enhanced Input·Undo/Redo·World Settings)
* **렌더링 · 최적화**: [4주차](https://github.com/tiresomenist/GameTechLabWeek4)(OBJ/MTL·StaticMesh), [5주차](https://github.com/tiresomenist/GameTechLabWeek5)(Frustum/Hi-Z Culling·2단계 BVH·Radix Sort·LOD/Impostor), [6주차](https://github.com/HyeokJo/Week06_Team4)(FXAA·다중 뷰포트 RT·Fog), [7주차](https://github.com/Kimyoungkyun-jg/week7_team8)(Render Graph·Tile/Clustered Light Culling), [8주차](https://github.com/taehun01/techlab_week8)(Shadow Map·CSM·Shadow Atlas·PCF/PCSS), [10주차](https://github.com/tiresomenist/TechLab_Week10_Team2)(DBuffer Decal)
* **애니메이션 · 파티클 · 스크립팅**: [9주차](https://github.com/sadoe3/TechLab_Week9_Team8)(Lua 바인딩·Hot Reload·Coroutine·Delegate), [10주차](https://github.com/tiresomenist/TechLab_Week10_Team2)(Skeleton·Skinning·FBX SDK), [11주차](https://github.com/minkyole/TechLabWeek11-Team4)(GPU Skinning·AnimGraph·BlendSpace·Lua State Machine), [12주차](https://github.com/ppika-chu/week12_team7)(파티클 시스템/에디터·커브 에디터·파티클 BVH/충돌)
* **물리 · 지형 · 게임 제작**: [1주차](https://github.com/tiresomenist/GameTechLabWeek1)(Orbit 2D 서바이벌), [9주차](https://github.com/sadoe3/TechLab_Week9_Team8)(정글 라이더 레이싱), [13주차](https://github.com/Seokwon-Park/Techlab4_Week13_Team8)(PhysX·NvCloth·래그돌·차량 Pawn), [14주차](https://github.com/Y0ngjun/GTL4WEEK14TEAM1)(높이맵·PhysX HeightField·우클릭 이동), [15주차](https://github.com/tiresomenist/GTLWeek15Team3)(자체 3D 엔진 보스전 액션 게임·GAS·VFX)
