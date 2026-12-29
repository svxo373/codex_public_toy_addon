# 애드온 다운로드

- [최신: 블록 메시 v15.15 거리 유지 관성 드래그](https://github.com/svxo373/codex_public_toy_addon/raw/refs/heads/main/toy_block_mesh_v15.15_inertial_drag.mcaddon) · [사용법과 검증](block_mesh_v15.15_guide.md)

- [이전: 블록 메시 v15.14 잡은 본체 중력 해제](https://github.com/svxo373/codex_public_toy_addon/raw/refs/heads/main/toy_block_mesh_v15.14_held_gravity.mcaddon) · [사용법과 검증](block_mesh_v15.14_guide.md)

- [이전: 블록 메시 v15.13 모바일 이동 손잡이](https://github.com/svxo373/codex_public_toy_addon/raw/refs/heads/main/toy_block_mesh_v15.13_mobile_move.mcaddon) · [사용법과 검증](block_mesh_v15.13_guide.md)

- [이전: 블록 메시 v15.12 관절·중력 시험판](https://github.com/svxo373/codex_public_toy_addon/raw/refs/heads/main/toy_block_mesh_v15.12_joints.mcaddon) · [사용법과 검증 범위](block_mesh_v15.12_guide.md)

- [이전: 블록 메시 v15.11 경량판](https://github.com/svxo373/codex_public_toy_addon/raw/refs/heads/main/toy_block_mesh_v15.11_lightweight.mcaddon) · [변경 사항과 사용법](block_mesh_v15.11_guide.md)

- [이전: 블록 메시 + 도시 + 직접 탑승 v15.10](https://github.com/svxo373/codex_public_toy_addon/raw/refs/heads/main/toy_block_mesh_v15.10_direct_seats.mcaddon) · [사용법](block_mesh_v15.10_guide.md)

- [이전: 블록 메시 + 도시 + 조건부 회전 v15.9](https://github.com/svxo373/codex_public_toy_addon/raw/refs/heads/main/toy_block_mesh_v15.9_conditional_rotation.mcaddon) · [사용법](block_mesh_v15.9_guide.md)

- [이전: 블록 메시 + 도시 생성 v15.8](https://github.com/svxo373/codex_public_toy_addon/raw/refs/heads/main/toy_block_mesh_v15.8_city.mcaddon)
- [이전 제작본: Toy + 도시 생성 v15.1](https://github.com/svxo373/codex_public_toy_addon/raw/refs/heads/main/toy_v15.1_city_generation.mcaddon)
- [병합 전 원본: 블록 메시 v15.7](https://github.com/svxo373/codex_public_toy_addon/raw/refs/heads/main/toy_block_mesh_v15.7.mcaddon)

v15.8은 블록 메시 v15.7에 토이솔져의 도시 생성 코드·구조물·전용 창·마커를 이식한 버전입니다. `/function city_start`로 도시 생성을 시작합니다. 기존 메시 도구는 바닐라 블록만 변환합니다.

v15.1은 이전 Toy/VHS 애드온에 도시 생성 부분을 합쳤던 제작본입니다. 도시 전용 단독 팩은 아닙니다.

BDS 1.26.71.1: v15.8은 메시 변환·이동·잘못된 선택 거부 및 도시 배치/건물 마커 검사를 통과했습니다. v15.1은 서버 재시작과 팩 로딩을 확인했고 애드온 시작 오류가 관찰되지 않았습니다. 클라이언트 렌더링과 UI는 별도 검사가 필요합니다. 두 파일은 이전 제작본 그대로 게시했습니다.

향후 모든 수정은 크기와 관계없이 BDS 오류 검사 후 전달하고, BP/RP 헤더와 모든 모듈 UUID를 새로 발급하며 UUID 의존성을 함께 갱신합니다.
