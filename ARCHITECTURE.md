# ARCHITECTURE

## 시스템 구성
- **Web**: Next.js (App Router)
- **Data**: Supabase (Auth, Postgres, Storage)
- **Hosting**: Vercel (Edge/Serverless)
- **CDN**: Supabase Storage CDN (또는 Cloudflare로 확장)

## 폴더 구조(요약)
```
src/
  app/(public)/
    page.tsx
    upload/page.tsx
    post/[postId]/page.tsx
    product/[productId]/page.tsx
    user/[userId]/page.tsx
    admin/page.tsx
  app/api/...
  components/...
  lib/...
  store/...
  types/dto.ts
supabase/
  migrations/0001_init.sql
  policies.md
```

## 렌더링 전략
- 피드/상세: SSG+ISR or SSR 혼합
- 업로드/관리: CSR
- API: Next.js Route Handlers -> Supabase

## 상태 관리
- 서버 데이터: React Query
- UI/세션: Zustand
