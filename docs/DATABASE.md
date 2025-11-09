# DATABASE

엔터티: profiles, posts, post_images, products, product_links, post_tags, likes, comments, reports, affiliate_clicks

## 핵심 제약
- `likes` unique(post_id, user_id)
- `post_tags` 좌표 x,y는 0..1 정규화
- `affiliate_clicks`는 admin만 조회

## 스키마
자세한 SQL은 `supabase/migrations/0001_init.sql` 참고.
