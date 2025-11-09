# ADR-0002: AuthN/AuthZ

## Decision
- Supabase Auth + RLS 정책
- 관리자 권한: custom JWT claim

## Consequences
- 서버/클라이언트 키 분리 필요
- 정책 누락 시 데이터 노출 위험
