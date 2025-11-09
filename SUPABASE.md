# SUPABASE 설정

1) 프로젝트 생성 → URL/Anon 키 발급
2) Storage 버킷 `post-images` 생성
3) SQL 에디터에서 `supabase/migrations/0001_init.sql` 실행
4) RLS 활성화 후 `supabase/policies.md` 정책 적용
5) `.env.local`에 키 설정

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
NEXT_PUBLIC_APP_URL=http://localhost:3000
```
