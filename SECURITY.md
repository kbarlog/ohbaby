# SECURITY

- Supabase 서비스 키는 서버 전용
- RLS 필수, 최소 권한 원칙
- 외부 링크 리디렉션은 서버에서 기록 후 이동
- 비정상 클릭 트래픽 탐지 시 차단(레이트리밋/캡차)
- 취약점 제보: security@todaybaby.example
